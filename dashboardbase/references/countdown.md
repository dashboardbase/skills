# Countdown widget

> **Load this file when:** building a countdown / days-until / time-remaining tile.

## Purpose

Count down to (or up from) a target timestamp — ideal for launches, deadlines, quarter-end, or a 'days since last incident' streak. The endpoint returns the target instant; the ticking is client-side, so no polling is needed to stay live.

In a setup file, this widget's `type` is `countdown` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/countdown.json` for use with a JSON Schema validator:

```json
{
  "required": ["target"],
  "type": "object",
  "properties": { "target": { "type": "string", "format": "date-time" }, "label": { "type": ["string", "null"] } },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Launch day",
  "actions": [{ "title": "View Roadmap", "type": "link", "url": "https://example.com/roadmap" }],
  "data": { "target": "2026-12-31T23:59:59+00:00", "label": "until launch" }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/countdown'
```







## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Days since last incident

A streak that counts up from a past moment — days since the last incident/outage.

```json
{ "title": "Reliability", "data": { "target": "2026-01-01T00:00:00+00:00", "label": "since last incident" } }
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `countdown-gradient` — **Countdown on a gradient card.** The date the whole room is working toward, on a gradient card.
- `countdown-contrast` — **Countdown on a contrast card.** A deadline lifted out of a row on a contrast card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending `target` as a local date without an offset — use an ISO-8601 instant (e.g. `2026-01-01T00:00:00Z`) so every viewer counts down to the same moment.
- Trying to send the remaining days/hours as the value — return the `target` timestamp and let the client tick.
- Omitting `target` — it is required.
