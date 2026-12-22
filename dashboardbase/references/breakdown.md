# Breakdown widget

> **Load this file when:** building a usage breakdown / context window / what is using up a quota, a budget or a disk.

## Purpose

Show what makes up a total as one split bar over a list: a segment per part, then a row per part with its swatch, `label`, formatted amount and share. Send `max` when the total has a limit — a context window, a storage plan, a budget — and the bar fills towards it, leaving what is free as empty track; every share is then of `max`. Without `max` the parts fill the whole bar. Ideal for token usage, storage by type, spend against a budget or time by project. Like every other chart it is monochrome until you declare colours: parts step down the grey ramp in the order you send them, and `color` on an item colours its segment and its swatch.

In a setup file, this widget's `type` is `breakdown` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/breakdown.json` for use with a JSON Schema validator:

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
      "maxItems": 24,
      "minItems": 1,
      "type": "array",
      "items": {
        "required": ["label", "value"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 60, "minLength": 1, "type": "string" },
          "value": { "type": "number", "format": "double" },
          "display": { "maxLength": 24, "type": ["string", "null"] },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          },
          "excluded": { "type": ["boolean", "null"] }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "max": { "type": ["number", "null"], "format": "double", "x-placeholder": true },
    "remainder": {
      "required": ["label"],
      "type": ["object", "null"],
      "properties": {
        "label": { "maxLength": 60, "minLength": 1, "type": "string" },
        "display": { "maxLength": 24, "type": ["string", "null"] }
      },
      "additionalProperties": false,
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
  "title": "Context window",
  "actions": [{ "title": "Open session", "type": "link", "url": "https://example.com/session" }],
  "data": {
    "header": { "title": "262.5K", "badge": { "text": "66% used" }, "unit": "of 400K tokens" },
    "items": [
      { "label": "Messages", "value": 155800, "display": "155.8K" },
      { "label": "MCP tools", "value": 40000, "display": "40K" },
      { "label": "Memory files", "value": 32300, "display": "32.3K" },
      { "label": "System tools", "value": 18400, "display": "18.4K" },
      { "label": "Skills", "value": 7200, "display": "7.2K" },
      { "label": "System prompt", "value": 6800, "display": "6.8K" },
      { "label": "Server instructions", "value": 2000, "display": "2K" },
      { "label": "MCP tools (deferred)", "value": 62700, "display": "62.7K", "excluded": true },
      { "label": "System tools (deferred)", "value": 17400, "display": "17.4K", "excluded": true }
    ],
    "max": 400000,
    "remainder": { "label": "Free space", "display": "137.5K" }
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/breakdown'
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

## Free space and rows outside the bar

**One item per part, in the order they should be drawn.** `value` is the raw amount, in the same unit for every item and for `max`; `display` is how it reads in the list:

```json
{
  "header": { "title": "262.5K", "unit": "of 400K tokens", "badge": { "text": "66% used" } },
  "max": 400000,
  "items": [
    { "label": "Messages", "value": 155800, "display": "155.8K" },
    { "label": "Tools", "value": 106700, "display": "106.7K" },
    { "label": "Tools (deferred)", "value": 62700, "display": "62.7K", "excluded": true }
  ],
  "remainder": { "label": "Free space", "display": "137.5K" }
}
```

`remainder` names what is left of `max` as a row of its own, after the parts; the widget works out its share, and leaves the row out when nothing is left. An item with `excluded: true` is listed last with a dash for its share: worth knowing about, but not part of the total, so it gets no segment.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Storage by file type

How much of a storage plan is used and by what — photos, videos, backups — with what is left.

```json
{
  "title": "Storage",
  "actions": [{ "title": "Manage storage", "type": "link", "url": "https://example.com/storage" }],
  "data": {
    "header": { "title": "1.42 TB", "unit": "of 2 TB" },
    "items": [
      { "label": "Videos", "value": 742, "display": "742 GB" },
      { "label": "Backups", "value": 318, "display": "318 GB" },
      { "label": "Photos", "value": 251, "display": "251 GB" },
      { "label": "Documents", "value": 71, "display": "71 GB" },
      { "label": "Other", "value": 38, "display": "38 GB" }
    ],
    "max": 2000,
    "remainder": { "label": "Available", "display": "580 GB" }
  }
}
```

### Budget, overspent

Spend by category against a budget that has been passed — the bar is full and the badge says by how much.

```json
{
  "title": "Marketing budget",
  "actions": [{ "title": "Open budget", "type": "link", "url": "https://example.com/budget" }],
  "data": {
    "header": {
      "title": "$26,900",
      "subtitle": "This month",
      "badge": { "text": "$1,900 over", "color": "Danger" },
      "unit": "of $25,000"
    },
    "items": [
      { "label": "Ads", "value": 14800, "display": "$14,800", "color": "Danger" },
      { "label": "Events", "value": 6200, "display": "$6,200" },
      { "label": "Content", "value": 3700, "display": "$3,700" },
      { "label": "Tools", "value": 2200, "display": "$2,200" }
    ],
    "max": 25000
  }
}
```

### Time by project

A total with no limit — hours by project, tickets by team — so the parts fill the whole bar.

```json
{
  "title": "Time tracked",
  "actions": [{ "title": "Open timesheets", "type": "link", "url": "https://example.com/timesheets" }],
  "data": {
    "header": { "title": "164 h", "subtitle": "This week" },
    "items": [
      { "label": "Mobile app", "value": 68, "display": "68 h" },
      { "label": "Website", "value": 47, "display": "47 h" },
      { "label": "Support", "value": 31, "display": "31 h" },
      { "label": "Internal", "value": 18, "display": "18 h" }
    ]
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `breakdown-context-window-color` — **Context window in colour.** The same breakdown with a `color` on the parts, so a segment is found in the list by its hue rather than by its place.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending percentages as `value` — send the real amounts, all in one unit; the widget works out every share.
- Mixing units between `value` and `max` (`155.8` beside `400000`) — both are raw amounts. Formatting belongs in `display` (`"155.8K"`).
- Adding the free space as an item of its own — send `max`, and name what is left with `remainder: { "label": "Free space" }`. An item is drawn as a filled segment.
- Sending `remainder` without `max` — with no limit the parts fill the bar and there is nothing left to name.
- Leaving `display` out for amounts that carry a unit (`"522 GB"`, `"$1,240"`) — without it the raw number is shown, shortened (`155.8K`).
- Using a Breakdown for parts measured against different limits — that is a ProgressList, one bar per part. A Breakdown is one bar that every part shares.
- Sending more than 24 `items` — group the smallest into an "Other" item.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
