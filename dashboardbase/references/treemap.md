# Treemap widget

> **Load this file when:** building a treemap / share of a total split into many parts / revenue by product, spend by team, storage by folder.

## Purpose

Render a total split into parts as tiles sized by value — revenue by product, spend by team, storage by folder, traffic by country. Reads where a donut has too many slices: up to 40 parts stay comparable, the largest first, and a tile too small for its label simply leaves it to the tooltip.

In a setup file, this widget's `type` is `treemap` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/treemap.json` for use with a JSON Schema validator:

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
      "maxItems": 40,
      "minItems": 2,
      "type": "array",
      "items": {
        "required": ["label", "value"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 40, "minLength": 1, "type": "string" },
          "value": { "type": "number", "format": "double" },
          "prefix": { "type": ["string", "null"] },
          "postfix": { "type": ["string", "null"] },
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
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Revenue by product",
  "actions": [{ "title": "Open billing", "type": "link", "url": "https://example.com/billing" }],
  "data": {
    "header": {
      "title": "$184k",
      "subtitle": "Revenue, this month",
      "badge": { "text": "+9%", "icon": "ArrowUp", "color": "Success" }
    },
    "items": [
      { "label": "Pro plan", "value": 64000, "prefix": "$" },
      { "label": "Team plan", "value": 41000, "prefix": "$" },
      { "label": "Enterprise", "value": 29000, "prefix": "$" },
      { "label": "Add-ons", "value": 17500, "prefix": "$" },
      { "label": "Services", "value": 12000, "prefix": "$" },
      { "label": "Starter plan", "value": 9800, "prefix": "$" },
      { "label": "Marketplace", "value": 6400, "prefix": "$" },
      { "label": "Other", "value": 4300, "prefix": "$" }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/treemap'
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

Send one item per part with its real value; the widget sizes and orders the tiles itself, largest top-left, and shows each part's share of the total in the tooltip.

```json
{
  "header": { "title": "$184k", "subtitle": "Revenue, this month" },
  "items": [
    { "label": "Pro plan", "value": 82000, "prefix": "$" },
    { "label": "Team plan", "value": 51000, "prefix": "$" },
    { "label": "Add-ons", "value": 29000, "prefix": "$" },
    { "label": "Services", "value": 22000, "prefix": "$" }
  ]
}
```

Tiles are shaded by size in the card's own ink, so the treemap stays monochrome. Set `color` on an item to call it out — the part over budget in `Danger`, the one you are growing in `Success` — and leave the rest uncoloured so it stands out. Put the total in `header.title`.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Spend by team with one over budget

Spend split across teams with the one over its budget coloured, so it is the first tile the eye finds.

```json
{
  "title": "Cloud spend by team",
  "actions": [{ "title": "Open cost explorer", "type": "link", "url": "https://example.com/costs" }],
  "data": {
    "header": {
      "title": "$72.4k",
      "subtitle": "Cloud spend, November",
      "badge": { "text": "+14%", "icon": "ArrowUp", "color": "Danger" }
    },
    "items": [
      { "label": "Platform", "value": 24800, "prefix": "$" },
      { "label": "Data", "value": 18200, "prefix": "$", "color": "Danger" },
      { "label": "Search", "value": 9600, "prefix": "$" },
      { "label": "Payments", "value": 7300, "prefix": "$" },
      { "label": "Mobile", "value": 5400, "prefix": "$" },
      { "label": "Growth", "value": 4100, "prefix": "$" },
      { "label": "Internal tools", "value": 3000, "prefix": "$" }
    ]
  }
}
```

### Storage by folder

Where the space goes — storage by folder, bucket or customer, with the unit on each value.

```json
{
  "title": "Storage by folder",
  "actions": [{ "title": "Open storage", "type": "link", "url": "https://example.com/storage" }],
  "data": {
    "header": { "title": "1.82 TB", "subtitle": "of 2 TB used" },
    "items": [
      { "label": "videos", "value": 742, "postfix": " GB" },
      { "label": "backups", "value": 418, "postfix": " GB" },
      { "label": "images", "value": 251, "postfix": " GB" },
      { "label": "exports", "value": 164, "postfix": " GB" },
      { "label": "logs", "value": 96, "postfix": " GB" },
      { "label": "uploads", "value": 71, "postfix": " GB" },
      { "label": "archive", "value": 48, "postfix": " GB" },
      { "label": "docs", "value": 19, "postfix": " GB" },
      { "label": "tmp", "value": 11, "postfix": " GB" }
    ]
  }
}
```

### Traffic by country

A long breakdown — visitors by country, sessions by page — where a donut would have too many slices to read.

```json
{
  "title": "Visitors by country",
  "actions": [{ "title": "Open analytics", "type": "link", "url": "https://example.com/analytics" }],
  "data": {
    "header": {
      "title": "48,210",
      "subtitle": "Visitors, last 30 days",
      "badge": { "text": "+6%", "icon": "ArrowUp", "color": "Success" }
    },
    "items": [
      { "label": "United States", "value": 14200 },
      { "label": "Germany", "value": 6100 },
      { "label": "United Kingdom", "value": 5300 },
      { "label": "Denmark", "value": 4100 },
      { "label": "France", "value": 3600 },
      { "label": "Netherlands", "value": 2700 },
      { "label": "Canada", "value": 2400 },
      { "label": "Sweden", "value": 2000 },
      { "label": "Spain", "value": 1700 },
      { "label": "Australia", "value": 1500 },
      { "label": "India", "value": 1400 },
      { "label": "Brazil", "value": 1100 },
      { "label": "Japan", "value": 1000 },
      { "label": "Other", "value": 1110 }
    ]
  }
}
```

### Revenue mix with the growth line called out

A mix where one part is the one being grown — coloured so the board shows how big it has become.

```json
{
  "title": "Sales by channel",
  "actions": [{ "title": "Open report", "type": "link", "url": "https://example.com/sales" }],
  "data": {
    "header": {
      "title": "$96.3k",
      "subtitle": "Sales, this week",
      "badge": { "text": "+4%", "icon": "ArrowUp", "color": "Success" }
    },
    "items": [
      { "label": "Web shop", "value": 38400, "prefix": "$" },
      { "label": "Marketplaces", "value": 21800, "prefix": "$" },
      { "label": "Retail", "value": 16100, "prefix": "$" },
      { "label": "App", "value": 11700, "prefix": "$", "color": "Success" },
      { "label": "Wholesale", "value": 5900, "prefix": "$" },
      { "label": "Social", "value": 2400, "prefix": "$" }
    ]
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `treemap-color` — **Treemap on a coloured card.** The breakdown a board is built around, on the brand colour so it reads as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending percentages instead of values — send each part's real amount (`82000`, `"prefix": "$"`); the share of the total is worked out for the tooltip.
- Sending parts that are not one total — a treemap says the tiles add up. Rankings of unrelated figures belong in a BarChart with `indexAxis: y`, a Table, or a ProgressList.
- Sending a negative value — a tile cannot have a negative area. Net figures that can fall below zero belong in a BarChart.
- Splitting a total into two or three parts — a DonutChart reads those faster. A treemap earns its place from about six parts up.
- Colouring every item — tiles are shaded by size already. Colour only the one or two items the reader should find first.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
