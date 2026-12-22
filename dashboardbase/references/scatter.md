# Scatter widget

> **Load this file when:** building a scatter or bubble chart / two measures per item / correlation / outliers.

## Purpose

Render one dot per item on two numeric axes — deal size × days to close, latency × traffic per endpoint, price × units sold — so clusters and outliers stand out. Give points a `size` and it becomes a bubble chart, the third measure drawn as the dot's area. Hovering a dot shows its name and every value.

In a setup file, this widget's `type` is `scatter` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/scatter.json` for use with a JSON Schema validator:

```json
{
  "required": ["datasets"],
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
    "datasets": {
      "maxItems": 4,
      "minItems": 1,
      "type": "array",
      "items": {
        "required": ["label", "points"],
        "type": "object",
        "properties": {
          "points": {
            "minItems": 1,
            "type": "array",
            "items": {
              "required": ["x", "y"],
              "type": "object",
              "properties": {
                "x": { "type": "number", "format": "double" },
                "y": { "type": "number", "format": "double" },
                "size": { "type": ["number", "null"], "format": "double" },
                "label": { "maxLength": 60, "type": ["string", "null"] },
                "color": {
                  "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                  "type": ["string", "null"]
                }
              },
              "additionalProperties": false
            },
            "x-placeholder": true
          },
          "label": { "minLength": 1, "type": "string" },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          }
        },
        "additionalProperties": false
      }
    },
    "xAxis": {
      "type": ["object", "null"],
      "properties": {
        "title": { "maxLength": 40, "type": ["string", "null"] },
        "prefix": { "maxLength": 8, "type": ["string", "null"] },
        "postfix": { "maxLength": 12, "type": ["string", "null"] }
      },
      "additionalProperties": false
    },
    "yAxis": {
      "type": ["object", "null"],
      "properties": {
        "title": { "maxLength": 40, "type": ["string", "null"] },
        "prefix": { "maxLength": 8, "type": ["string", "null"] },
        "postfix": { "maxLength": 12, "type": ["string", "null"] }
      },
      "additionalProperties": false
    },
    "sizeTitle": { "maxLength": 40, "type": ["string", "null"] },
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
    "grid": { "title": "Gridlines", "type": ["boolean", "null"], "default": true },
    "ticksX": { "title": "X-axis labels", "type": ["boolean", "null"], "default": true },
    "ticksY": { "title": "Y-axis labels", "type": ["boolean", "null"], "default": true }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Open deals",
  "actions": [{ "title": "Open CRM", "type": "link", "url": "https://example.com/crm" }],
  "data": {
    "header": { "title": "14 deals", "subtitle": "Open this quarter" },
    "datasets": [
      {
        "points": [
          { "x": 12000, "y": 21, "label": "Acme" },
          { "x": 18500, "y": 34, "label": "Initech" },
          { "x": 9000, "y": 12, "label": "Hooli" },
          { "x": 48000, "y": 64, "label": "Globex" },
          { "x": 26000, "y": 29, "label": "Umbrella" },
          { "x": 31000, "y": 47, "label": "Stark" },
          { "x": 7000, "y": 9, "label": "Wonka" },
          { "x": 15500, "y": 40, "label": "Tyrell" },
          { "x": 22000, "y": 18, "label": "Cyberdyne" },
          { "x": 39000, "y": 52, "label": "Wayne" },
          { "x": 11000, "y": 26, "label": "Soylent" },
          { "x": 28500, "y": 71, "label": "Massive" },
          { "x": 6000, "y": 15, "label": "Vandelay" },
          { "x": 19000, "y": 23, "label": "Gringotts" }
        ],
        "label": "Deals"
      }
    ],
    "xAxis": { "title": "Deal size", "prefix": "$" },
    "yAxis": { "title": "Days open", "postfix": " days" }
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/scatter'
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

Name both axes and give each its unit, then send one point per item with its `x`, `y` and a `label` naming it — the label is what the tooltip leads with.

```json
{
  "xAxis": { "title": "Deal size", "prefix": "$" },
  "yAxis": { "title": "Days to close" },
  "datasets": [
    { "label": "Deals", "points": [
      { "x": 12000, "y": 21, "label": "Acme" },
      { "x": 48000, "y": 64, "label": "Globex" }
    ] }
  ]
}
```

**Make it a bubble chart** by adding `size` to the points — the dot's area follows it, so a value twice as large is a dot twice the area. Name the measure in `sizeTitle` so the tooltip can say what the bubble is.

```json
{
  "xAxis": { "title": "Requests / min" },
  "yAxis": { "title": "p95 latency", "postfix": " ms" },
  "sizeTitle": "Errors",
  "datasets": [
    { "label": "Endpoints", "points": [
      { "x": 820, "y": 140, "size": 12, "label": "GET /orders" },
      { "x": 310, "y": 410, "size": 48, "label": "POST /checkout" }
    ] }
  ]
}
```

**Compare groups** with up to four datasets — one per segment, region or plan — each with its own `label` (and `color`, if the default greys are not enough). **Call out one point** with `color` on that point.

**Hide an axis** with `ticksX: false` or `ticksY: false` — its labels and title go, and the tooltip still gives every value. `grid: false` removes the gridlines too, for a clean cloud on a small tile.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Endpoints as bubbles

Three measures per item — traffic, latency and errors per endpoint — with the third drawn as the bubble's area.

```json
{
  "title": "Endpoint health",
  "actions": [{ "title": "Open traces", "type": "link", "url": "https://example.com/traces" }],
  "data": {
    "header": { "title": "3 slow", "subtitle": "Endpoints over 300 ms, last hour" },
    "datasets": [
      {
        "points": [
          { "x": 820, "y": 140, "size": 12, "label": "GET /orders" },
          { "x": 310, "y": 410, "size": 48, "label": "POST /checkout" },
          { "x": 1240, "y": 95, "size": 6, "label": "GET /products" },
          { "x": 460, "y": 220, "size": 9, "label": "GET /cart" },
          { "x": 190, "y": 380, "size": 31, "label": "POST /payments" },
          { "x": 640, "y": 160, "size": 14, "label": "GET /search" },
          { "x": 90, "y": 520, "size": 22, "label": "POST /export" },
          { "x": 1050, "y": 120, "size": 4, "label": "GET /session" }
        ],
        "label": "Endpoints"
      }
    ],
    "xAxis": { "title": "Requests / min" },
    "yAxis": { "title": "p95 latency", "postfix": " ms" },
    "sizeTitle": "Errors"
  }
}
```

### Bubbles without axes

A bubble chart read for its shape — endpoints placed by traffic and latency, sized by errors — with the axes and gridlines off so the slow, failing ones stand out on their own. The tooltip still gives every value.

```json
{
  "title": "Endpoint health",
  "actions": [{ "title": "Open traces", "type": "link", "url": "https://example.com/traces" }],
  "data": {
    "header": { "title": "2 failing", "subtitle": "Endpoints, last hour" },
    "datasets": [
      {
        "points": [
          { "x": 820, "y": 140, "size": 12, "label": "GET /orders" },
          { "x": 310, "y": 410, "size": 48, "label": "POST /checkout", "color": "Danger" },
          { "x": 1240, "y": 95, "size": 6, "label": "GET /products" },
          { "x": 460, "y": 220, "size": 9, "label": "GET /cart" },
          { "x": 190, "y": 380, "size": 31, "label": "POST /payments", "color": "Warning" },
          { "x": 640, "y": 160, "size": 14, "label": "GET /search" },
          { "x": 90, "y": 520, "size": 22, "label": "POST /export" },
          { "x": 1050, "y": 120, "size": 4, "label": "GET /session" },
          { "x": 980, "y": 180, "size": 8, "label": "GET /account" },
          { "x": 540, "y": 260, "size": 11, "label": "PUT /profile" }
        ],
        "label": "Endpoints"
      }
    ],
    "xAxis": { "title": "Requests / min" },
    "yAxis": { "title": "p95 latency", "postfix": " ms" },
    "sizeTitle": "Errors",
    "grid": false,
    "ticksX": false,
    "ticksY": false
  }
}
```

### Two segments compared

The same two measures for two groups side by side — self-serve and sales-led accounts by seats and monthly spend.

```json
{
  "title": "Accounts by seats and spend",
  "actions": [{ "title": "Open accounts", "type": "link", "url": "https://example.com/accounts" }],
  "data": {
    "header": { "title": "$65.5k", "subtitle": "MRR across 16 accounts" },
    "datasets": [
      {
        "points": [
          { "x": 4, "y": 320, "label": "Bluth" },
          { "x": 9, "y": 610, "label": "Pied Piper" },
          { "x": 14, "y": 980, "label": "Dunder" },
          { "x": 6, "y": 450, "label": "Prestige" },
          { "x": 11, "y": 720, "label": "Sterling" },
          { "x": 3, "y": 210, "label": "Bizarro" },
          { "x": 18, "y": 1240, "label": "Oscorp" },
          { "x": 8, "y": 540, "label": "Monarch" }
        ],
        "label": "Self-serve"
      },
      {
        "points": [
          { "x": 42, "y": 4200, "label": "Nakatomi" },
          { "x": 85, "y": 9100, "label": "Weyland" },
          { "x": 60, "y": 5800, "label": "Aperture" },
          { "x": 120, "y": 14500, "label": "Blue Sun" },
          { "x": 36, "y": 3900, "label": "Krusty" },
          { "x": 70, "y": 7600, "label": "Virtucon" },
          { "x": 95, "y": 10200, "label": "Spacely" },
          { "x": 52, "y": 5100, "label": "Cogswell" }
        ],
        "label": "Sales-led"
      }
    ],
    "xAxis": { "title": "Seats" },
    "yAxis": { "title": "MRR", "prefix": "$" }
  }
}
```

### Price against units sold

Products placed by price and volume, with the one that needs attention coloured so it is the first dot the eye finds.

```json
{
  "title": "Products",
  "actions": [{ "title": "Open catalogue", "type": "link", "url": "https://example.com/products" }],
  "data": {
    "header": { "title": "12 products", "subtitle": "Units sold, last 30 days" },
    "datasets": [
      {
        "points": [
          { "x": 19, "y": 1240, "label": "Tote bag" },
          { "x": 49, "y": 610, "label": "Hoodie" },
          { "x": 29, "y": 880, "label": "T-shirt" },
          { "x": 89, "y": 140, "label": "Jacket" },
          { "x": 12, "y": 1530, "label": "Socks" },
          { "x": 39, "y": 720, "label": "Cap" },
          { "x": 129, "y": 60, "label": "Boots" },
          { "x": 59, "y": 410, "label": "Sweater" },
          { "x": 24, "y": 960, "label": "Beanie" },
          { "x": 74, "y": 95, "label": "Backpack", "color": "Warning" },
          { "x": 34, "y": 680, "label": "Scarf" },
          { "x": 99, "y": 120, "label": "Coat" }
        ],
        "label": "Products"
      }
    ],
    "xAxis": { "title": "Price", "prefix": "$" },
    "yAxis": { "title": "Units sold" }
  }
}
```

### A bare cloud on a small tile

Shape over figures — where the dots sit matters more than reading values off the axes. Both axes and the gridlines are off; the tooltip still gives every value.

```json
{
  "title": "Queue health",
  "actions": [{ "title": "Open queues", "type": "link", "url": "https://example.com/queues" }],
  "data": {
    "header": { "title": "2 backed up", "subtitle": "Queues, last 15 minutes" },
    "datasets": [
      {
        "points": [
          { "x": 120, "y": 0.4, "label": "emails" },
          { "x": 80, "y": 0.2, "label": "webhooks" },
          { "x": 940, "y": 3.8, "label": "exports", "color": "Danger" },
          { "x": 310, "y": 0.9, "label": "thumbnails" },
          { "x": 60, "y": 0.1, "label": "audit" },
          { "x": 720, "y": 2.6, "label": "imports", "color": "Warning" },
          { "x": 210, "y": 0.6, "label": "search-index" },
          { "x": 150, "y": 0.5, "label": "billing" }
        ],
        "label": "Queues"
      }
    ],
    "xAxis": { "title": "Jobs waiting" },
    "yAxis": { "title": "Oldest job", "postfix": " min" },
    "grid": false,
    "ticksX": false,
    "ticksY": false
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `scatter-campaign-bubbles` — **Campaigns as bubbles in colour.** Campaigns by cost per click and conversion rate, sized by spend, with two channels in their own colours.
- `scatter-color` — **Scatter on a coloured card.** The relationship a board is built around, on the brand colour so it reads as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Leaving the axes unnamed — without `xAxis.title` and `yAxis.title` a reader cannot tell which measure runs which way. Name both, with their unit in `prefix`/`postfix`.
- Leaving out each point's `label` — a dot with no name is an outlier nobody can act on. The tooltip leads with it.
- Using a Scatter for a time series — when `x` is a date or a step in order, a LineChart reads the trend; a scatter is for items that have no order.
- Sending the bubble `size` as a radius — send the measure itself (errors, revenue, seats); the widget turns it into an area, so the bubbles compare honestly.
- Plotting thousands of raw points — past 500 points the dots merge into a smear. Aggregate (one point per customer, per endpoint) before sending.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
