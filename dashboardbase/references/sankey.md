# Sankey widget

> **Load this file when:** building a sankey / flow diagram / where traffic, money or users go between stages / source → page → outcome.

## Purpose

Render flows between stages as bands whose width is the amount — traffic source → landing page → outcome, revenue → costs and profit, budget → team → spend — so where the volume goes, and where it leaks, reads at a glance. Stages lay themselves out left to right from the flows; hovering a band shows its amount and its share of where it came from.

In a setup file, this widget's `type` is `sankey` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/sankey.json` for use with a JSON Schema validator:

```json
{
  "required": ["flows"],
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
    "flows": {
      "maxItems": 60,
      "minItems": 1,
      "type": "array",
      "items": {
        "required": ["from", "to", "value"],
        "type": "object",
        "properties": {
          "from": { "maxLength": 40, "minLength": 1, "type": "string" },
          "to": { "maxLength": 40, "minLength": 1, "type": "string" },
          "value": { "type": "number", "format": "double" }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "nodes": {
      "type": ["array", "null"],
      "items": {
        "required": ["label"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 40, "minLength": 1, "type": "string" },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          }
        },
        "additionalProperties": false
      }
    },
    "prefix": { "maxLength": 8, "type": ["string", "null"] },
    "postfix": { "maxLength": 12, "type": ["string", "null"] },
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
  "title": "Visitor journeys",
  "actions": [{ "title": "Open analytics", "type": "link", "url": "https://example.com/journeys" }],
  "data": {
    "header": {
      "title": "12,400",
      "subtitle": "Visitors, last 30 days",
      "badge": { "text": "+8%", "icon": "ArrowUp", "color": "Success" }
    },
    "flows": [
      { "from": "Organic", "to": "Home", "value": 3100 },
      { "from": "Organic", "to": "Pricing", "value": 1800 },
      { "from": "Organic", "to": "Docs", "value": 1300 },
      { "from": "Paid", "to": "Home", "value": 1400 },
      { "from": "Paid", "to": "Pricing", "value": 1700 },
      { "from": "Referral", "to": "Home", "value": 900 },
      { "from": "Referral", "to": "Docs", "value": 600 },
      { "from": "Social", "to": "Home", "value": 1100 },
      { "from": "Social", "to": "Pricing", "value": 500 },
      { "from": "Home", "to": "Signed up", "value": 1300 },
      { "from": "Home", "to": "Left", "value": 5200 },
      { "from": "Pricing", "to": "Signed up", "value": 1600 },
      { "from": "Pricing", "to": "Left", "value": 2400 },
      { "from": "Docs", "to": "Signed up", "value": 500 },
      { "from": "Docs", "to": "Left", "value": 1400 }
    ],
    "postfix": " visitors"
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/sankey'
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

Send each flow as `from`, `to` and its `value`; the stages, their order and their sizes are worked out from the flows.

```json
{
  "prefix": "$",
  "flows": [
    { "from": "Revenue", "to": "Cost of sales", "value": 42000 },
    { "from": "Revenue", "to": "Gross profit", "value": 86000 },
    { "from": "Gross profit", "to": "Operating costs", "value": 51000 },
    { "from": "Gross profit", "to": "Net profit", "value": 35000 }
  ]
}
```

A node is named by the text in `from`/`to`, so spell each one the same everywhere. Flows must run one way — a loop (A → B → A) has no left-to-right order and fails validation.

Nodes are drawn in the card's own ink so the diagram stays monochrome. **Call one out** with `nodes`: `[{ "label": "Churned", "color": "Danger" }]` colours that node and fades its bands into it. The unit goes in the top-level `prefix`/`postfix` and is used on every label and in the tooltip.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Revenue to profit

An income statement as flows — revenue splitting into costs and profit — so where the money goes reads before any number.

```json
{
  "title": "Where revenue goes",
  "actions": [{ "title": "Open P&L", "type": "link", "url": "https://example.com/pnl" }],
  "data": {
    "header": {
      "title": "$128k",
      "subtitle": "Revenue, November",
      "badge": { "text": "+11%", "icon": "ArrowUp", "color": "Success" }
    },
    "flows": [
      { "from": "Subscriptions", "to": "Revenue", "value": 98000 },
      { "from": "Services", "to": "Revenue", "value": 30000 },
      { "from": "Revenue", "to": "Cost of sales", "value": 42000 },
      { "from": "Revenue", "to": "Gross profit", "value": 86000 },
      { "from": "Gross profit", "to": "Payroll", "value": 32000 },
      { "from": "Gross profit", "to": "Marketing", "value": 12000 },
      { "from": "Gross profit", "to": "Tools", "value": 7000 },
      { "from": "Gross profit", "to": "Net profit", "value": 35000 }
    ],
    "nodes": [{ "label": "Net profit", "color": "Success" }],
    "prefix": "$"
  }
}
```

### Plan changes with churn called out

Customers moving between plans over a quarter, with the ones who left coloured so the leak is the first band the eye finds.

```json
{
  "title": "Plan movement, Q3",
  "actions": [{ "title": "Open billing", "type": "link", "url": "https://example.com/billing" }],
  "data": {
    "header": { "title": "164 churned", "subtitle": "Of 2,140 at the start of Q3" },
    "flows": [
      { "from": "Starter (Jul)", "to": "Starter (Sep)", "value": 610 },
      { "from": "Starter (Jul)", "to": "Team (Sep)", "value": 120 },
      { "from": "Starter (Jul)", "to": "Churned", "value": 92 },
      { "from": "Team (Jul)", "to": "Team (Sep)", "value": 840 },
      { "from": "Team (Jul)", "to": "Business (Sep)", "value": 76 },
      { "from": "Team (Jul)", "to": "Starter (Sep)", "value": 31 },
      { "from": "Team (Jul)", "to": "Churned", "value": 55 },
      { "from": "Business (Jul)", "to": "Business (Sep)", "value": 290 },
      { "from": "Business (Jul)", "to": "Team (Sep)", "value": 9 },
      { "from": "Business (Jul)", "to": "Churned", "value": 17 }
    ],
    "nodes": [{ "label": "Churned", "color": "Danger" }],
    "postfix": " customers"
  }
}
```

### Budget to team to spend

A budget followed through the teams that hold it to what it is spent on.

```json
{
  "title": "Engineering budget",
  "actions": [{ "title": "Open finance", "type": "link", "url": "https://example.com/finance" }],
  "data": {
    "header": { "title": "$1.2M", "subtitle": "This year" },
    "flows": [
      { "from": "Budget", "to": "Platform", "value": 480000 },
      { "from": "Budget", "to": "Product", "value": 420000 },
      { "from": "Budget", "to": "Data", "value": 300000 },
      { "from": "Platform", "to": "People", "value": 330000 },
      { "from": "Platform", "to": "Cloud", "value": 120000 },
      { "from": "Platform", "to": "Tools", "value": 30000 },
      { "from": "Product", "to": "People", "value": 360000 },
      { "from": "Product", "to": "Tools", "value": 60000 },
      { "from": "Data", "to": "People", "value": 190000 },
      { "from": "Data", "to": "Cloud", "value": 95000 },
      { "from": "Data", "to": "Tools", "value": 15000 }
    ],
    "prefix": "$"
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `sankey-color` — **Sankey on a coloured card.** The flow a board is built around, on the brand colour so it reads as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Spelling a node two ways (`Organic` and `organic search`) — each spelling becomes its own node. Use one label per stage everywhere it appears.
- Sending a loop — a flow back to an earlier stage (Checkout → Cart) has no left-to-right place. Send only forward flows; a return path is a separate widget.
- Sending percentages — send the real amounts per flow; band widths and the tooltip's shares are worked out from them.
- Sending dozens of tiny flows — past about 30 nodes the labels collide. Group the long tail into an `Other` node.
- Using a Sankey for parts of one total with no stages in between — that is a Treemap or a DonutChart.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
