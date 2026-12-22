# Rings widget

> **Load this file when:** building goal rings / activity rings / several goals against their targets in one card / a radial progress chart.

## Purpose

Render 1–4 goals as concentric rings, each filling toward its own target — revenue, signups and NPS against this quarter's goals, or move / exercise / stand — with a legend that reads each ring's value and its share of the target. Each goal keeps its own unit, so money, counts and scores share one card. A goal past its target closes its ring and keeps reading its real share (112%).

In a setup file, this widget's `type` is `rings` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/rings.json` for use with a JSON Schema validator:

```json
{
  "required": ["rings"],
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
    "rings": {
      "maxItems": 4,
      "minItems": 1,
      "type": "array",
      "items": {
        "required": ["label", "target", "value"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 32, "minLength": 1, "type": "string" },
          "value": { "type": "number", "format": "double" },
          "target": { "type": "number", "format": "double" },
          "prefix": { "maxLength": 8, "type": ["string", "null"] },
          "postfix": { "maxLength": 12, "type": ["string", "null"] },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          }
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
    "legend": { "title": "Legend", "type": ["boolean", "null"], "default": true }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Q4 goals",
  "actions": [{ "title": "Open goals", "type": "link", "url": "https://example.com/goals" }],
  "data": {
    "header": { "title": "82%", "subtitle": "Average progress to target" },
    "rings": [
      { "label": "Revenue", "value": 182000, "target": 250000, "prefix": "$" },
      { "label": "Signups", "value": 1840, "target": 2000 },
      { "label": "NPS", "value": 48, "target": 60 }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/rings'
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

Send one ring per goal, outermost first, each with its real value and its target:

```json
{
  "rings": [
    { "label": "Revenue", "value": 182000, "target": 250000, "prefix": "$" },
    { "label": "Signups", "value": 1840, "target": 2000 },
    { "label": "NPS", "value": 48, "target": 60 }
  ]
}
```

The share of the target is worked out for you — never send percentages as `value` unless the goal itself is a percentage. Rings are drawn in the card's grey ramp so the card stays monochrome; give a ring a `color` to call it out.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Daily activity rings

Today's progress on a few daily goals that reset each morning — move, exercise and stand.

```json
{
  "title": "Today's activity",
  "actions": [{ "title": "Open activity", "type": "link", "url": "https://example.com/activity" }],
  "data": {
    "header": { "title": "420 kcal", "subtitle": "Of a 600 kcal move goal" },
    "rings": [
      { "label": "Move", "value": 420, "target": 600, "postfix": " kcal" },
      { "label": "Exercise", "value": 24, "target": 30, "postfix": " min" },
      { "label": "Stand", "value": 10, "target": 12, "postfix": " h" }
    ]
  }
}
```

### Service levels against their targets

Each SLA as a ring toward its own target, so the one that is slipping reads at a glance.

```json
{
  "title": "Support SLAs",
  "actions": [{ "title": "Open helpdesk", "type": "link", "url": "https://example.com/helpdesk" }],
  "data": {
    "header": { "title": "1 of 3", "subtitle": "SLAs met this week" },
    "rings": [
      { "label": "First reply < 1h", "value": 96, "target": 95, "postfix": "%" },
      { "label": "Resolved < 24h", "value": 81, "target": 90, "postfix": "%" },
      { "label": "CSAT", "value": 4.6, "target": 5 }
    ]
  }
}
```

### Quota with a goal past its target

A sales quota split into its parts, where one has already passed its target and keeps reading its real share.

```json
{
  "title": "Q4 quota",
  "actions": [{ "title": "Open pipeline", "type": "link", "url": "https://example.com/pipeline" }],
  "data": {
    "header": {
      "title": "$408k",
      "subtitle": "Booked of a $400k quota",
      "badge": { "text": "102%", "icon": "ArrowUp", "color": "Success" }
    },
    "rings": [
      { "label": "New business", "value": 312000, "target": 280000, "prefix": "$" },
      { "label": "Expansion", "value": 96000, "target": 120000, "prefix": "$" }
    ]
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `rings-color` — **Rings on a coloured card.** The goals a board is built around, on the brand colour so they read as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending the share as `value` with a `target` of 100 — send the real amount and the real target (`182000` of `250000`), so the legend can read `$182k of $250k`.
- Sending more than four rings — the inner ones shrink to a dot. Split the rest into a ProgressList.
- Using Rings for one goal on its own when the number is the story — that is a GaugeChart or a KPI with a progress ring.
- Using Rings for parts of one total — rings don't add up. That is a DonutChart.
- Sending a `target` of 0 — every ring needs a target above 0 to fill toward.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
