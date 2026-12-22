# Cohort widget

> **Load this file when:** building a cohort / retention grid / how many of each signup cohort are still active / churn by cohort.

## Purpose

Render a retention triangle: one row per signup cohort, one column per period since signup, each cell the share of that cohort still active — shaded so the decay reads at a glance. Each row leads with its cohort size, recent cohorts simply have fewer periods, and an average row sums the board up.

In a setup file, this widget's `type` is `cohort` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/cohort.json` for use with a JSON Schema validator:

```json
{
  "required": ["cohorts"],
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
    "cohorts": {
      "maxItems": 24,
      "minItems": 1,
      "type": "array",
      "items": {
        "required": ["label", "values"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 24, "minLength": 1, "type": "string" },
          "values": { "minItems": 1, "type": "array", "items": { "type": "number", "format": "double" } }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "unit": {
      "enum": ["Day", "Week", "Month", null],
      "type": ["string", "null"],
      "title": "Period",
      "default": "Week"
    },
    "display": {
      "enum": ["Percent", "Count", null],
      "type": ["string", "null"],
      "title": "Cells show",
      "default": "Percent"
    },
    "average": { "title": "Average row", "type": ["boolean", "null"], "default": true },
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
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Weekly retention",
  "actions": [{ "title": "Open analytics", "type": "link", "url": "https://example.com/retention" }],
  "data": {
    "header": {
      "title": "33%",
      "subtitle": "Week-4 retention, September cohorts",
      "badge": { "text": "+4 pts", "icon": "ArrowUp", "color": "Success" }
    },
    "cohorts": [
      { "label": "Sep 1", "values": [1200, 540, 432, 396, 372, 351, 338, 330] },
      { "label": "Sep 8", "values": [1350, 621, 513, 459, 432, 410, 397] },
      { "label": "Sep 15", "values": [980, 470, 382, 343, 324, 309] },
      { "label": "Sep 22", "values": [1410, 691, 578, 522, 494] },
      { "label": "Sep 29", "values": [1280, 640, 538, 486] },
      { "label": "Oct 6", "values": [1520, 775, 653] },
      { "label": "Oct 13", "values": [1390, 723] },
      { "label": "Oct 20", "values": [1460] }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/cohort'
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

Send one cohort per row, oldest first, each with its **real counts**: the first value is how many joined (the cohort size), every later value how many of them were still active that period. The widget works out each cell's share of the first value, so never send percentages.

```json
{
  "unit": "Week",
  "cohorts": [
    { "label": "Sep 1", "values": [1200, 540, 432, 396, 372] },
    { "label": "Sep 8", "values": [1350, 621, 513, 459] },
    { "label": "Sep 15", "values": [980, 470, 382] },
    { "label": "Sep 22", "values": [1410, 691] }
  ]
}
```

`unit` names the columns — `Week` gives W1, W2…, `Month` M1, M2…, `Day` D1, D2…. Recent cohorts have fewer values, which is what makes the triangle; send only the periods that have finished.

Set `display: "Count"` to show the counts in the cells instead of the share (the shading still follows the share). An average row under the cohorts gives each period's retention across them all, weighted by size; `average: false` leaves it out.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Monthly subscription retention

Paying customers by the month they subscribed, followed month by month — the curve finance reads churn from.

```json
{
  "title": "Subscription retention",
  "actions": [{ "title": "Open billing", "type": "link", "url": "https://example.com/billing" }],
  "data": {
    "header": { "title": "83%", "subtitle": "Still paying after 3 months" },
    "cohorts": [
      { "label": "May", "values": [420, 388, 362, 345, 331, 322] },
      { "label": "Jun", "values": [465, 431, 405, 384, 370] },
      { "label": "Jul", "values": [510, 476, 447, 426] },
      { "label": "Aug", "values": [488, 459, 433] },
      { "label": "Sep", "values": [532, 503] },
      { "label": "Oct", "values": [571] }
    ],
    "unit": "Month"
  }
}
```

### Day-by-day app retention

A mobile app's installs followed day by day through their first week — where new users fall off.

```json
{
  "title": "New user retention",
  "actions": [{ "title": "Open product analytics", "type": "link", "url": "https://example.com/app-retention" }],
  "data": {
    "header": { "title": "22%", "subtitle": "Day-7 retention" },
    "cohorts": [
      { "label": "Nov 1", "values": [2400, 1010, 790, 670, 610, 570, 540, 528] },
      { "label": "Nov 2", "values": [2210, 950, 742, 640, 585, 547, 521] },
      { "label": "Nov 3", "values": [2630, 1080, 850, 726, 662, 620] },
      { "label": "Nov 4", "values": [2320, 997, 788, 678, 612] },
      { "label": "Nov 5", "values": [2510, 1100, 870, 742] },
      { "label": "Nov 6", "values": [2280, 980, 772] },
      { "label": "Nov 7", "values": [2450, 1060] }
    ],
    "unit": "Day"
  }
}
```

### Active customers as counts

The same triangle with the counts in the cells — for a team that thinks in customers, not percentages. The shading still follows the share.

```json
{
  "title": "Repeat customers",
  "actions": [{ "title": "Open CRM", "type": "link", "url": "https://example.com/customers" }],
  "data": {
    "header": { "title": "1,184", "subtitle": "Still buying from the July cohort" },
    "cohorts": [
      { "label": "Jul", "values": [3200, 1640, 1380, 1250, 1184] },
      { "label": "Aug", "values": [3450, 1720, 1460, 1310] },
      { "label": "Sep", "values": [3010, 1580, 1330] },
      { "label": "Oct", "values": [3620, 1890] },
      { "label": "Nov", "values": [3380] }
    ],
    "unit": "Month",
    "display": "Count",
    "average": false
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `cohort-color` — **Cohorts on a coloured card.** The retention grid a board is built around, on the brand colour so it reads as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending percentages — send the counts. The first value is the cohort size and every cell is worked out as a share of it, so the size column and the average row stay right.
- Leaving the cohort size out of `values` — the first value is period 0, everyone who joined. Without it the second period reads as 100%.
- Sending an unfinished period — a week still in progress reads as a drop. Send only finished periods; the newest cohort has the fewest.
- Sending the newest cohort first — oldest first, so the triangle's long rows sit at the top.
- Sending a later period larger than the cohort size — a cohort can only shrink. Count each period's actives among the people who joined in that cohort.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
