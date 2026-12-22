# Text widget

> **Load this file when:** building a text / quote / announcement / message-of-the-day tile.

## Purpose

Show a block of free text with optional attribution — ideal for announcements, a message-of-the-day, the current on-call name, or a rotating quote — or a short written read of the numbers with a few bullet points. Pairs well with a TV wall.

In a setup file, this widget's `type` is `text` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/text.json` for use with a JSON Schema validator:

```json
{
  "required": ["text"],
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
    "text": { "minLength": 1, "type": "string" },
    "author": { "type": ["string", "null"] },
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
    "style": { "enum": ["Text", "Insight", null], "type": ["string", "null"] },
    "points": {
      "type": ["array", "null"],
      "items": {
        "required": ["text"],
        "type": "object",
        "properties": {
          "text": { "minLength": 1, "type": "string" },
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
          }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "updatedAt": { "type": ["string", "null"], "format": "date-time", "x-placeholder": true }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Notice",
  "data": {
    "header": { "title": "On call" },
    "text": "Ada Lovelace is on call this week. Ping #ops for anything urgent."
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/textchart'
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

**Write a summary** with `style: "Insight"`: `text` is the lead sentence, `points` adds up to 5 bullets under it — each `{ "text" }` with an optional `badge` after it — and `updatedAt` (an ISO 8601 time) prints when it was written. A small sparkle "Insight" tag sits above the lead. Your endpoint writes the words, with an LLM or a template; dashboardbase only draws them, as plain text — no Markdown.

```json
{
  "style": "Insight",
  "text": "Revenue is up on last month, carried by annual plans.",
  "points": [
    { "text": "Annual plans were 41% of new revenue", "badge": { "text": "+12 pts", "color": "Success" } },
    { "text": "Churn held at 2.1%" },
    { "text": "Refunds doubled after the price change", "badge": { "text": "Watch", "color": "Warning" } }
  ],
  "updatedAt": "2026-09-14T08:00:00Z"
}
```

`points` and `updatedAt` are drawn in the plain style too, for release notes or a checklist that should not look like an insight.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Attributed quote

A rotating quote with attribution — culture dashboards, kickoff screens.

```json
{
  "title": "Quote of the day",
  "data": { "text": "Simplicity is a prerequisite for reliability.", "author": "Edsger W. Dijkstra" }
}
```

### Insight summary

A short written read of the numbers — a weekly summary, what changed and why — that your endpoint writes.

```json
{
  "title": "This month",
  "data": {
    "text": "Revenue is up on last month, carried by annual plans.",
    "style": "Insight",
    "points": [
      { "text": "Annual plans were 41% of new revenue", "badge": { "text": "+12 pts", "color": "Success" } },
      { "text": "Churn held at 2.1%" },
      { "text": "Refunds doubled after the price change", "badge": { "text": "Watch", "color": "Warning" } }
    ],
    "updatedAt": "2026-09-14T08:00:00+00:00"
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `text-review` — **Customer review.** A testimonial or latest review — the rating above, the words, and who said it.
- `text-gradient` — **Message on a gradient card.** An announcement that should be impossible to miss, on a gradient card.
- `text-contrast` — **Message on a contrast card.** A short notice lifted out of the board on a contrast card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Leaving `text` empty — it is required and cannot be blank.
- Putting the author inside `text` (e.g. `"— Ada"`) instead of the `author` field — attribution renders separately.
- Using this for a single headline number — that's the KPI widget.
- Writing bullets into `text` with `•`, `-` or line breaks — send them as `points`, which are laid out as a list and keep the lead sentence on its own.
- Sending Markdown (`**bold**`, `[link](…)`) — text is drawn exactly as sent. Keep each point to one plain sentence; put a figure that needs emphasis in its `badge`.
- Putting the time the summary was written in the text ("as of 8am") — send `updatedAt` and it is printed under the points in the viewer's own time.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
