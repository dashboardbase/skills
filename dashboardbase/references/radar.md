# Radar widget

> **Load this file when:** building a radar / spider chart / scores across several dimensions / a profile against a target or competitor.

## Purpose

Render one shape per series over 3–8 named axes — product scores, team skills, plan features, an account's health — each axis scaled from 0 to its own maximum, so dimensions in different units share one shape. A second series is the reference it is read against (a target, last quarter, a competitor), drawn as a dashed outline. Hovering an axis lists every series' value on it.

In a setup file, this widget's `type` is `radar` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/radar.json` for use with a JSON Schema validator:

```json
{
  "required": ["axes", "datasets"],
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
    "axes": {
      "maxItems": 8,
      "minItems": 3,
      "type": "array",
      "items": {
        "required": ["label"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 24, "minLength": 1, "type": "string" },
          "max": { "type": ["number", "null"], "format": "double" },
          "prefix": { "maxLength": 8, "type": ["string", "null"] },
          "postfix": { "maxLength": 12, "type": ["string", "null"] }
        },
        "additionalProperties": false
      }
    },
    "datasets": {
      "maxItems": 2,
      "minItems": 1,
      "type": "array",
      "items": {
        "required": ["label", "values"],
        "type": "object",
        "properties": {
          "values": { "minItems": 1, "type": "array", "items": { "type": "number", "format": "double" } },
          "label": { "minLength": 1, "type": "string" },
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
    "fill": { "title": "Filled shape", "type": ["boolean", "null"], "default": true }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Review scores",
  "actions": [{ "title": "Open reviews", "type": "link", "url": "https://example.com/reviews" }],
  "data": {
    "header": {
      "title": "82",
      "subtitle": "Average score across 6 categories, out of 100",
      "badge": { "text": "+3.3 pts vs Competitor", "icon": "ArrowUp", "color": "Success" }
    },
    "axes": [
      { "label": "Ease of use", "max": 100 },
      { "label": "Setup", "max": 100 },
      { "label": "Support", "max": 100 },
      { "label": "Features", "max": 100 },
      { "label": "Value", "max": 100 },
      { "label": "Integrations", "max": 100 }
    ],
    "datasets": [
      { "values": [88, 82, 91, 74, 86, 69], "label": "Us" },
      { "values": [79, 71, 76, 88, 72, 84], "label": "Competitor" }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/radar'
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

Name the axes in order, then send each series' values in the same order — one value per axis.

```json
{
  "axes": [
    { "label": "Speed", "max": 100 },
    { "label": "Reliability", "max": 100 },
    { "label": "Docs", "max": 100 },
    { "label": "Support", "max": 100 },
    { "label": "Price", "max": 100 }
  ],
  "datasets": [
    { "label": "Us", "values": [82, 91, 64, 77, 70] },
    { "label": "Competitor", "values": [74, 80, 81, 60, 85] }
  ]
}
```

**Each axis has its own scale.** Give it a `max` (and a `prefix`/`postfix` for its unit) and the axis runs from 0 to that max, so `NPS` out of 100 and `Uptime` out of 99.99 share one chart. Leave `max` out on every axis and they all share the largest value sent.

**The second series is the reference** — a target, last quarter, the industry average, a competitor — and is drawn as a dashed outline behind the first. Two series at most, so the overlap stays readable.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Account health in mixed units

Dimensions in different units on one shape — each axis has its own max and unit, read against the healthy-account target.

```json
{
  "title": "Account health · Globex",
  "actions": [{ "title": "Open account", "type": "link", "url": "https://example.com/accounts/globex" }],
  "data": {
    "header": { "title": "72", "subtitle": "Health score" },
    "axes": [
      { "label": "Seats used", "max": 120 },
      { "label": "Weekly logins", "max": 600 },
      { "label": "NPS", "max": 100 },
      { "label": "Uptime", "max": 100, "postfix": "%" },
      { "label": "Open tickets", "max": 40 },
      { "label": "Features adopted", "max": 12 }
    ],
    "datasets": [
      { "values": [96, 410, 52, 99.9, 9, 7], "label": "Globex" },
      { "values": [100, 450, 60, 99.9, 6, 9], "label": "Target" }
    ]
  }
}
```

### Team skills against the plan

Where a team is strong and thin — current skill levels against what the roadmap needs.

```json
{
  "title": "Platform team skills",
  "actions": [{ "title": "Open skills matrix", "type": "link", "url": "https://example.com/skills" }],
  "data": {
    "header": { "title": "4 gaps", "subtitle": "Below what Q1 needs" },
    "axes": [
      { "label": "Backend", "max": 5 },
      { "label": "Frontend", "max": 5 },
      { "label": "DevOps", "max": 5 },
      { "label": "Data", "max": 5 },
      { "label": "Security", "max": 5 },
      { "label": "Mobile", "max": 5 },
      { "label": "Design", "max": 5 }
    ],
    "datasets": [
      { "values": [4.6, 3.8, 4.2, 2.4, 2.9, 1.8, 3.1], "label": "Today" },
      { "values": [4.5, 4, 4, 3.5, 3.8, 3, 3], "label": "Q1 plan" }
    ]
  }
}
```

### A single profile

One shape on its own — a support queue's mix of ticket topics this week, where the bulge is the story.

```json
{
  "title": "Tickets by topic",
  "actions": [{ "title": "Open helpdesk", "type": "link", "url": "https://example.com/helpdesk" }],
  "data": {
    "header": { "title": "412", "subtitle": "Tickets this week" },
    "axes": [
      { "label": "Billing" },
      { "label": "Login" },
      { "label": "Integrations" },
      { "label": "Bugs" },
      { "label": "Feature requests" },
      { "label": "Onboarding" }
    ],
    "datasets": [{ "values": [64, 41, 112, 88, 57, 50], "label": "This week" }]
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `radar-color` — **Radar on a coloured card.** The profile a board is built around, on the brand colour so it reads as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending values in a different order from `axes` — the n-th value of every series belongs to the n-th axis.
- Mixing scales on one axis set without `max` — `NPS` (0–100) beside `Tickets` (0–3,000) flattens the small one to the centre. Give each axis its own `max`.
- Using a Radar for a trend or a ranking — a radar compares a profile across dimensions. Values over time belong in a LineChart; a ranked list in a BarChart with `indexAxis: y`.
- Sending three or more series — the shapes overlap into a knot. Keep one series and one reference; split the rest into separate widgets.
- Sending fewer than three axes — two dimensions are a scatter point, not a shape.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
