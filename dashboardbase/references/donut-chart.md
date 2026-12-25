# DonutChart widget

> **Load this file when:** building a donut chart / ring breakdown.

## Purpose

Same as PieChart but rendered with a hollow centre — useful when you want a 'ring' visual style for a category breakdown.

In a setup file, this widget's `type` is `donut` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/donut-chart.json` for use with a JSON Schema validator:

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
    "labels": { "type": ["array", "null"], "items": { "type": "string" } },
    "datasets": {
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "data": {
            "type": ["array", "null"],
            "items": {
              "required": ["value"],
              "type": "object",
              "properties": {
                "value": { "type": "number", "format": "double" },
                "prefix": { "type": ["string", "null"] },
                "postfix": { "type": ["string", "null"] },
                "note": { "type": ["string", "null"] },
                "color": {
                  "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                  "type": ["string", "null"]
                },
                "style": { "enum": ["Solid", "Striped", "Outline", null], "type": ["string", "null"] }
              },
              "additionalProperties": false
            },
            "x-placeholder": true
          },
          "label": { "type": ["string", "null"] },
          "color": {
            "type": ["array", "null"],
            "items": {
              "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4"],
              "type": "string"
            }
          }
        },
        "additionalProperties": false
      }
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
  "title": "Product Sales Distribution",
  "actions": [{ "title": "View Details", "type": "link", "url": "https://example.com/donut-details" }],
  "data": {
    "header": { "title": "$52,500", "subtitle": "Sales, last 30 days" },
    "labels": ["Electronics", "Clothing", "Home Goods", "Books"],
    "datasets": [
      {
        "data": [
          { "value": 30000, "prefix": "$" },
          { "value": 5000, "prefix": "$" },
          { "value": 10000, "prefix": "$" },
          { "value": 7500, "prefix": "$" }
        ],
        "label": "Sales"
      }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/basic-auth/donutchart' \
-u "test:test"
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

The canonical example omits `color` — the default palette renders well without one. To color each slice explicitly, pass `color` as a **list** of `WidgetDataColor` values, one per slice, matching the order of `data`.

```json
{
  "labels": ["Electronics", "Clothing", "Home Goods", "Books"],
  "datasets": [
    {
      "label": "Sales",
      "data": [{"value": 300}, {"value": 50}, {"value": 100}, {"value": 75}],
      "color": ["Light", "Gray1", "Gray", "Gray3"]
    }
  ]
}
```



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Three states in greys

A breakdown that should stay calm — confirmed, checked in, checked out — in three tones of the card's ink.

```json
{
  "title": "Reservations",
  "actions": [{ "title": "Bookings", "type": "link", "url": "https://example.com/bookings" }],
  "data": {
    "header": { "subtitle": "Status of this week's bookings" },
    "labels": ["Confirmed", "Checked in", "Checked out"],
    "datasets": [
      {
        "data": [{ "value": 180 }, { "value": 120 }, { "value": 62 }],
        "label": "Bookings",
        "color": ["Light", "Gray", "Dark"]
      }
    ]
  }
}
```

### Subscription plan mix

Share of customers (or revenue) across subscription tiers.

```json
{
  "title": "Plan mix",
  "actions": [{ "title": "View Plans", "type": "link", "url": "https://example.com/plans" }],
  "data": {
    "labels": ["Free", "Pro", "Enterprise"],
    "datasets": [{ "data": [{ "value": 420 }, { "value": 180 }, { "value": 36 }], "label": "Customers" }]
  }
}
```

### Tabs: one total, three splits

One total the viewer splits by different dimensions (plan, region, channel) — up to 3 `tabs`, each a full DonutChart `data` that adds up to the same total.

```json
{
  "title": "Customers",
  "actions": [{ "title": "View customers", "type": "link", "url": "https://example.com/customers" }],
  "tabs": [
    {
      "id": "plan",
      "label": "Plan",
      "data": {
        "labels": ["Free", "Pro", "Enterprise"],
        "datasets": [{ "data": [{ "value": 420 }, { "value": 180 }, { "value": 36 }], "label": "Customers" }]
      }
    },
    {
      "id": "region",
      "label": "Region",
      "data": {
        "labels": ["Europe", "North America", "Asia-Pacific"],
        "datasets": [{ "data": [{ "value": 268 }, { "value": 251 }, { "value": 117 }], "label": "Customers" }]
      }
    },
    {
      "id": "channel",
      "label": "Channel",
      "data": {
        "labels": ["Organic", "Paid", "Referral"],
        "datasets": [{ "data": [{ "value": 302 }, { "value": 186 }, { "value": 148 }], "label": "Customers" }]
      }
    }
  ]
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.

- `donut-goal-alert` — **Ring breakdown with a success alert.** A tier breakdown where a target was hit — surface a success alert above the ring.
- `donut-multi-header` — **Ring with a header strip.** A category ring that should also carry the total and the top category as headline numbers.

With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `donut-visits-by-source` — **Visitors by source, five colours.** Where traffic or revenue comes from — five sources in distinct colours, the total in the middle, value and share in the legend.
- `donut-gradient` — **Breakdown on a gradient card.** A share-of-total that is the board's focus, on a gradient card with the slices in the card's ink.
- `donut-contrast` — **Breakdown on a contrast card.** A share-of-total lifted out of the board on a contrast card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Treating `color` as a single value — for Donut it is a list of `WidgetDataColor`, one per slice.
- Drawing a limit as a slice (`"Free"`, `"Remaining"`) — a donut has no capacity. Parts of a quota, budget or context window belong in the Breakdown widget, whose `max` and `remainder` draw what is left.
- Negative values produce undefined rendering — pass only non-negative numbers.
- Mismatched lengths between `labels`, `data`, and `color` arrays.
- Sending `datasets: []` when there is nothing to break down — it is rejected. Do not reach for `204` either: an empty body cannot be parsed and renders the widget in an error state. Return `200` with a single placeholder slice (e.g. label `"No data"`, value `0`) so the widget says so plainly.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
