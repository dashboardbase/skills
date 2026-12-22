# ActivityFeed widget

> **Load this file when:** building an activity feed / event log / live stream of what just happened (signups, orders, deploys, payments).

## Purpose

Render what just happened as a list, newest first — an emoji, a sentence and how long ago, with an optional detail line. The endpoint returns the recent history; every event sent to the workspace's webhook then slides in at the top live, between refreshes, with a pulsing dot beside the title. Answers "what just happened", where a Table answers "what is the state".

In a setup file, this widget's `type` is `feed` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/activity-feed.json` for use with a JSON Schema validator:

```json
{
  "required": ["items"],
  "type": "object",
  "properties": {
    "header": {
      "type": ["object", "null"],
      "properties": {
        "title": { "type": ["string", "null"] },
        "subtitle": { "type": ["string", "null"] },
        "align": { "enum": ["Left", "Center", "Right", null], "type": ["string", "null"] },
        "badge": {
          "required": ["text"],
          "type": ["object", "null"],
          "properties": {
            "text": { "minLength": 1, "type": "string" },
            "icon": { "enum": ["ArrowUp", "ArrowDown", "Star", null], "type": ["string", "null"] },
            "color": {
              "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
              "type": ["string", "null"]
            },
            "fill": { "enum": ["Solid", "Clear", "Outline", "Dot", null], "type": ["string", "null"] }
          },
          "additionalProperties": false
        },
        "color": {
          "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
          "type": ["string", "null"]
        },
        "size": { "enum": ["S", "M", "L", "XL", null], "type": ["string", "null"] },
        "unit": { "maxLength": 24, "type": ["string", "null"] },
        "label": { "maxLength": 40, "type": ["string", "null"] }
      },
      "additionalProperties": false
    },
    "items": {
      "maxItems": 50,
      "type": "array",
      "items": {
        "required": ["text"],
        "type": "object",
        "properties": {
          "text": { "maxLength": 140, "minLength": 1, "type": "string" },
          "emoji": { "maxLength": 16, "type": ["string", "null"] },
          "time": { "type": ["string", "null"], "format": "date-time" },
          "subtitle": { "maxLength": 60, "type": ["string", "null"] }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "headers": {
      "maxItems": 6,
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "properties": {
          "title": { "type": ["string", "null"] },
          "subtitle": { "type": ["string", "null"] },
          "align": { "enum": ["Left", "Center", "Right", null], "type": ["string", "null"] },
          "badge": {
            "required": ["text"],
            "type": ["object", "null"],
            "properties": {
              "text": { "minLength": 1, "type": "string" },
              "icon": { "enum": ["ArrowUp", "ArrowDown", "Star", null], "type": ["string", "null"] },
              "color": {
                "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                "type": ["string", "null"]
              },
              "fill": { "enum": ["Solid", "Clear", "Outline", "Dot", null], "type": ["string", "null"] }
            },
            "additionalProperties": false
          },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          },
          "size": { "enum": ["S", "M", "L", "XL", null], "type": ["string", "null"] },
          "unit": { "maxLength": 24, "type": ["string", "null"] },
          "label": { "maxLength": 40, "type": ["string", "null"] }
        },
        "additionalProperties": false
      }
    },
    "live": { "title": "Live events", "type": ["boolean", "null"], "default": true },
    "emptyText": { "maxLength": 80, "type": ["string", "null"] }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Live activity",
  "actions": [{ "title": "Open events", "type": "link", "url": "https://example.com/events" }],
  "data": {
    "header": { "title": "27", "subtitle": "Events today" },
    "items": [
      {
        "text": "Larkspur Orthodontics took a booking online",
        "emoji": "\uD83D\uDCC5",
        "time": "2026-11-28T12:00:00+00:00",
        "subtitle": "Practice"
      },
      {
        "text": "Lumen Dental Clinic turned on SMS reminders",
        "emoji": "\uD83D\uDCAC",
        "time": "2026-11-28T11:59:00+00:00",
        "subtitle": "Practice"
      },
      {
        "text": "Oakridge Oral Health paid their invoice",
        "emoji": "\uD83D\uDCB3",
        "time": "2026-11-28T11:59:00+00:00",
        "subtitle": "Solo · $83"
      },
      {
        "text": "Bayside Dental Clinic invited new teammates",
        "emoji": "\uD83D\uDC4B",
        "time": "2026-11-28T11:52:00+00:00",
        "subtitle": "Practice"
      },
      {
        "text": "Summit Dental booked their first patient online",
        "emoji": "\uD83C\uDF89",
        "time": "2026-11-28T11:32:00+00:00",
        "subtitle": "Practice"
      },
      { "text": "Silverbirch Orthodontics cancelled", "time": "2026-11-28T11:06:00+00:00", "subtitle": "Group · $389" }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/activity-feed'
```

## Header — headline, subtitle, and colored badge

The `header` block is **optional**, and this widget reads fine without one — several of the bundled examples omit it. Include it when there is a headline worth showing above the widget. Use the three parts together:

- `title` — the headline number or aggregate of the series (e.g. `"1,010"` total).
- `subtitle` — the plain-text context line. Best use: state the time window (`"Last 7 days"`), and when your endpoint handles `?dateRange=`, echo the selected range here so users can see the filter is applied.
- `badge` — the colored element: `{ "text": "+8%", "icon": "ArrowUp", "color": "Success" }`. Color and icon render **only** on the badge — a trend placed in `subtitle` shows as plain text.

```json
{
  "header": {
    "title": "1,010",
    "subtitle": "Last 7 days",
    "badge": { "text": "+8%", "icon": "ArrowUp", "color": "Success" }
  }
}
```

### More than one header — the header strip

`headers` takes an array of the same block, so one endpoint can carry several headline numbers
above the widget instead of needing a separate KPI widget for each. `header` is merged in **first**,
so `header` plus `headers` is one list: send only `header`, only `headers`, or both.

The strip lays its blocks out in **equal columns**, and `header` plus `headers` may total at most
**6** — one per pair of grid columns. A seventh is a validation error, not a silent truncation. On a
phone the strip wraps to two per row and the widget grows taller to fit, so a six-block strip stays
readable there too.

```json
{
  "header": { "title": "395", "subtitle": "Visitors", "badge": { "text": "+348.9%", "icon": "ArrowUp", "color": "Success" } },
  "headers": [
    { "title": "932", "subtitle": "New visitors", "badge": { "text": "+565.7%", "icon": "ArrowUp", "color": "Success" } },
    { "title": "1m 50s", "subtitle": "Avg. engagement" },
    { "title": "150K", "subtitle": "Total visitors" }
  ]
}
```

Every block in `headers` needs a `title` — an entry without one renders as an empty column, so it is
rejected.

## Multiple series

Return the most recent events, newest first, each with when it happened in ISO 8601:

```json
{
  "items": [
    { "emoji": "📅", "text": "Larkspur Orthodontics took a booking online", "time": "2026-11-28T15:42:00Z", "subtitle": "Practice" },
    { "emoji": "💳", "text": "Oakridge Oral Health paid their invoice", "time": "2026-11-28T15:40:00Z", "subtitle": "Solo · $83" },
    { "text": "Silverbirch Orthodontics cancelled", "time": "2026-11-28T14:48:00Z", "subtitle": "Group · $389" }
  ]
}
```

**Live events need no endpoint change.** Every event POSTed to the workspace webhook (`{ "emoji": "🚀", "message": "v4.12 deployed" }`) slides into every feed on an open dashboard, and is kept for the rest of the viewer's session. `live: false` keeps a feed to the endpoint's items only.

An item without `emoji` gets a neutral icon. Send `items: []` when nothing has happened yet — the feed shows its empty state (`emptyText`) and fills as events arrive.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Deploys and releases

Every deploy, rollback and release as it happens, for the board an engineering team keeps on the wall.

```json
{
  "title": "Deploys",
  "actions": [{ "title": "Open pipeline", "type": "link", "url": "https://example.com/pipeline" }],
  "data": {
    "header": { "title": "3", "subtitle": "Deploys today" },
    "items": [
      {
        "text": "v4.12.0 deployed to production",
        "emoji": "\uD83D\uDE80",
        "time": "2026-11-28T11:57:00+00:00",
        "subtitle": "api · 2m 14s"
      },
      { "text": "v4.12.0 passed smoke tests", "emoji": "✅", "time": "2026-11-28T11:54:00+00:00", "subtitle": "api" },
      {
        "text": "v4.12.0 deployed to staging",
        "emoji": "\uD83D\uDE80",
        "time": "2026-11-28T11:38:00+00:00",
        "subtitle": "api · 1m 58s"
      },
      {
        "text": "v4.11.3 rolled back on web",
        "emoji": "⏪",
        "time": "2026-11-28T10:25:00+00:00",
        "subtitle": "web · error rate 4.2%"
      },
      {
        "text": "v4.11.3 deployed to production",
        "emoji": "\uD83D\uDE80",
        "time": "2026-11-28T10:16:00+00:00",
        "subtitle": "web · 3m 02s"
      }
    ]
  }
}
```

### Orders, shipments and reviews

A store's day as it happens: orders coming in, parcels leaving, reviews and refunds.

```json
{
  "title": "Store activity",
  "actions": [{ "title": "Open orders", "type": "link", "url": "https://example.com/orders" }],
  "data": {
    "header": { "title": "2", "subtitle": "Orders in the last hour" },
    "items": [
      {
        "text": "New order from Acme Inc.",
        "emoji": "\uD83D\uDCB8",
        "time": "2026-11-28T11:58:00+00:00",
        "subtitle": "$1,240 · 3 items"
      },
      {
        "text": "Order #10482 shipped to Copenhagen",
        "emoji": "\uD83D\uDCE6",
        "time": "2026-11-28T11:49:00+00:00",
        "subtitle": "DHL Express"
      },
      {
        "text": "New 5-star review on the Linen Throw",
        "emoji": "⭐",
        "time": "2026-11-28T11:34:00+00:00",
        "subtitle": "“Softer than expected”"
      },
      {
        "text": "New order from Maple & Co.",
        "emoji": "\uD83D\uDCB8",
        "time": "2026-11-28T11:19:00+00:00",
        "subtitle": "$318 · 1 item"
      },
      {
        "text": "Refund issued for order #10466",
        "emoji": "↩️",
        "time": "2026-11-28T10:47:00+00:00",
        "subtitle": "$59"
      }
    ]
  }
}
```

### A feed waiting for its first event

Nothing has happened yet today: the feed shows its empty state and fills as events arrive.

```json
{
  "title": "Signups",
  "actions": [{ "title": "Open signups", "type": "link", "url": "https://example.com/signups" }],
  "data": { "items": [], "emptyText": "No signups yet today. They appear here as they happen." }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `feed-color` — **Activity feed on a coloured card.** The team's wins as they land, on the brand colour so it reads as the board's headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending the oldest event first — the feed reads top-down, newest first. Sort by time descending.
- Sending `time` without a timezone (`2026-11-28 15:42`) — send ISO 8601 in UTC (`2026-11-28T15:42:00Z`), or the "ago" is off by the server's offset.
- Returning 204 or an error when nothing has happened — send `items: []`; the feed shows its empty state and live events still slide in.
- Using a feed for state — "which orders are open" is a Table. A feed is a history of things that happened.
- Sending hundreds of events — the feed keeps the newest 50. Return the last 20–30.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
