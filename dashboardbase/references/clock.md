# Clock widget

> **Load this file when:** building a clock / current-time / timezone tile.

## Purpose

Show the current time and date for a given timezone — a kiosk/TV-wall staple. The endpoint only states the timezone and formatting; the ticking clock is rendered client-side, so no polling is needed. Set the optional `mode` to `Digital` for a seven-segment display or `Analog` for a rendered clock face; omit it or send `Text` for the plain typographic time.

In a setup file, this widget's `type` is `clock` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/clock.json` for use with a JSON Schema validator:

```json
{
  "type": "object",
  "properties": {
    "timeZone": { "type": ["string", "null"] },
    "hourCycle": { "type": ["integer", "null"], "format": "int32" },
    "showDate": { "title": "Show date", "type": ["boolean", "null"], "default": false },
    "label": { "type": ["string", "null"] },
    "mode": { "enum": ["Text", "Digital", "Analog", null], "type": ["string", "null"], "title": "Clock face" }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Copenhagen",
  "data": { "timeZone": "Europe/Copenhagen", "hourCycle": 24, "showDate": true, "label": "CET" }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/clock'
```







## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Remote-team clock (12h)

Showing a second timezone for a distributed team, in 12-hour format.

```json
{ "title": "New York", "data": { "timeZone": "America/New_York", "hourCycle": 12, "showDate": false, "label": "ET" } }
```

### Digital clock

A seven-segment digital display for a control room or NOC wall.

```json
{
  "title": "London",
  "data": { "timeZone": "Europe/London", "hourCycle": 24, "showDate": true, "label": "GMT", "mode": "Digital" }
}
```

### Analog clock

A rendered clock face for a lobby or reception display.

```json
{
  "title": "Tokyo",
  "data": { "timeZone": "Asia/Tokyo", "hourCycle": 12, "showDate": false, "label": "JST", "mode": "Analog" }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `clock-gradient` — **Clock on a gradient card.** A headquarters clock that anchors a wall board, on a gradient card.
- `clock-contrast` — **Clock on a contrast card.** A second office's time lifted out of a row on a contrast card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending a Windows/abbreviated zone (e.g. `PST`) — use an IANA timezone id such as `Europe/Copenhagen` or `America/New_York`.
- Sending `hourCycle` other than `12` or `24`.
- Returning a formatted time string — return the timezone/format and let the client keep it ticking.
- Sending a `mode` outside `Text` / `Digital` / `Analog` — it is nullable, so omit it for the default (text) rendering.
