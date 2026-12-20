# GaugeChart widget

> **Load this file when:** building a gauge / dial / progress indicator.

## Purpose

Show a single numeric value as a dial filling from 0 to `maxValue` — ideal for utilization, progress toward a quota, or health scores.

In a setup file, this widget's `type` is `gauge` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/gauge-chart.json` for use with a JSON Schema validator:

```json
{
  "required": [
    "maxValue",
    "value"
  ],
  "type": "object",
  "properties": {
    "header": {
      "type": "object",
      "properties": {
        "title": {
          "type": "string",
          "nullable": true
        },
        "subtitle": {
          "type": "string",
          "nullable": true
        },
        "align": {
          "enum": [
            "Left",
            "Center",
            "Right"
          ],
          "type": "string",
          "nullable": true
        },
        "badge": {
          "required": [
            "text"
          ],
          "type": "object",
          "properties": {
            "text": {
              "minLength": 1,
              "type": "string"
            },
            "icon": {
              "enum": [
                "ArrowUp",
                "ArrowDown",
                "Star"
              ],
              "type": "string",
              "nullable": true
            },
            "color": {
              "enum": [
                "Success",
                "Warning",
                "Danger",
                "Blue",
                "Green",
                "Red",
                "Yellow",
                "Orange",
                "Light",
                "Dark",
                "Gray",
                "Gray1",
                "Gray3",
                "Gray4"
              ],
              "type": "string",
              "nullable": true
            },
            "fill": {
              "enum": [
                "Solid",
                "Clear",
                "Outline",
                "Dot"
              ],
              "type": "string",
              "nullable": true
            }
          },
          "additionalProperties": false,
          "nullable": true
        },
        "color": {
          "enum": [
            "Success",
            "Warning",
            "Danger",
            "Blue",
            "Green",
            "Red",
            "Yellow",
            "Orange",
            "Light",
            "Dark",
            "Gray",
            "Gray1",
            "Gray3",
            "Gray4"
          ],
          "type": "string",
          "nullable": true
        },
        "size": {
          "enum": [
            "S",
            "M",
            "L",
            "XL"
          ],
          "type": "string",
          "nullable": true
        },
        "unit": {
          "maxLength": 24,
          "type": "string",
          "nullable": true
        },
        "label": {
          "maxLength": 40,
          "type": "string",
          "nullable": true
        }
      },
      "additionalProperties": false,
      "nullable": true
    },
    "value": {
      "required": [
        "value"
      ],
      "type": "object",
      "properties": {
        "value": {
          "type": "number",
          "format": "double"
        },
        "prefix": {
          "type": "string",
          "nullable": true
        },
        "postfix": {
          "type": "string",
          "nullable": true
        },
        "note": {
          "type": "string",
          "nullable": true
        },
        "color": {
          "enum": [
            "Success",
            "Warning",
            "Danger",
            "Blue",
            "Green",
            "Red",
            "Yellow",
            "Orange",
            "Light",
            "Dark",
            "Gray",
            "Gray1",
            "Gray3",
            "Gray4"
          ],
          "type": "string",
          "nullable": true
        },
        "style": {
          "enum": [
            "Solid",
            "Striped",
            "Outline"
          ],
          "type": "string",
          "nullable": true
        }
      },
      "additionalProperties": false
    },
    "maxValue": {
      "type": "number",
      "format": "double"
    },
    "headers": {
      "maxItems": 6,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": {
            "type": "string",
            "nullable": true
          },
          "subtitle": {
            "type": "string",
            "nullable": true
          },
          "align": {
            "enum": [
              "Left",
              "Center",
              "Right"
            ],
            "type": "string",
            "nullable": true
          },
          "badge": {
            "required": [
              "text"
            ],
            "type": "object",
            "properties": {
              "text": {
                "minLength": 1,
                "type": "string"
              },
              "icon": {
                "enum": [
                  "ArrowUp",
                  "ArrowDown",
                  "Star"
                ],
                "type": "string",
                "nullable": true
              },
              "color": {
                "enum": [
                  "Success",
                  "Warning",
                  "Danger",
                  "Blue",
                  "Green",
                  "Red",
                  "Yellow",
                  "Orange",
                  "Light",
                  "Dark",
                  "Gray",
                  "Gray1",
                  "Gray3",
                  "Gray4"
                ],
                "type": "string",
                "nullable": true
              },
              "fill": {
                "enum": [
                  "Solid",
                  "Clear",
                  "Outline",
                  "Dot"
                ],
                "type": "string",
                "nullable": true
              }
            },
            "additionalProperties": false,
            "nullable": true
          },
          "color": {
            "enum": [
              "Success",
              "Warning",
              "Danger",
              "Blue",
              "Green",
              "Red",
              "Yellow",
              "Orange",
              "Light",
              "Dark",
              "Gray",
              "Gray1",
              "Gray3",
              "Gray4"
            ],
            "type": "string",
            "nullable": true
          },
          "size": {
            "enum": [
              "S",
              "M",
              "L",
              "XL"
            ],
            "type": "string",
            "nullable": true
          },
          "unit": {
            "maxLength": 24,
            "type": "string",
            "nullable": true
          },
          "label": {
            "maxLength": 40,
            "type": "string",
            "nullable": true
          }
        },
        "additionalProperties": false
      },
      "nullable": true
    },
    "ticks": {
      "title": "Tick marks",
      "type": "boolean",
      "default": false,
      "nullable": true
    },
    "badge": {
      "required": [
        "text"
      ],
      "type": "object",
      "properties": {
        "text": {
          "minLength": 1,
          "type": "string"
        },
        "icon": {
          "enum": [
            "ArrowUp",
            "ArrowDown",
            "Star"
          ],
          "type": "string",
          "nullable": true
        },
        "color": {
          "enum": [
            "Success",
            "Warning",
            "Danger",
            "Blue",
            "Green",
            "Red",
            "Yellow",
            "Orange",
            "Light",
            "Dark",
            "Gray",
            "Gray1",
            "Gray3",
            "Gray4"
          ],
          "type": "string",
          "nullable": true
        },
        "fill": {
          "enum": [
            "Solid",
            "Clear",
            "Outline",
            "Dot"
          ],
          "type": "string",
          "nullable": true
        }
      },
      "additionalProperties": false,
      "nullable": true,
      "x-placeholder": true
    },
    "label": {
      "type": "string",
      "nullable": true,
      "x-placeholder": true
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Server Load",
  "actions": [
    {
      "title": "View Details",
      "type": "link",
      "url": "https://example.com/gauge-details"
    }
  ],
  "data": {
    "value": {
      "value": 75
    },
    "maxValue": 100
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/basic-auth/gaugechart' \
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

**Dress the reading** with `badge` — the change since last time, drawn beside the number like a header's badge — and `label`, a short line under it (`"of 100 points"`). `ticks: true` rings the dial with a scale of tick marks, lit up to the reading — the look for a score.

```json
{
  "ticks": true,
  "value": { "value": 86 },
  "maxValue": 100,
  "badge": { "text": "+3", "icon": "ArrowUp", "color": "Green" },
  "label": "of 100 points"
}
```



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Share completed

A completion rate — tickets closed, tasks done — as a half-dial with the percentage in the middle.

```json
{
  "title": "Tickets",
  "actions": [
    {
      "title": "Support",
      "type": "link",
      "url": "https://example.com/support"
    }
  ],
  "data": {
    "header": {
      "subtitle": "Support requests this week"
    },
    "value": {
      "value": 88,
      "postfix": "%"
    },
    "maxValue": 100
  }
}
```

### Capacity used of the total

Space or quota consumed against a fixed total, the unit on the reading and the total under it.

```json
{
  "title": "Storage",
  "actions": [
    {
      "title": "Storage",
      "type": "link",
      "url": "https://example.com/storage"
    }
  ],
  "data": {
    "header": {
      "subtitle": "816 GB free"
    },
    "value": {
      "value": 1.2,
      "postfix": " TB"
    },
    "maxValue": 2
  }
}
```

### Gauge on a gradient card

A single utilisation reading as the board's hero, on a gradient card.

```json
{
  "title": "CPU",
  "actions": [
    {
      "title": "Servers",
      "type": "link",
      "url": "https://example.com/servers"
    }
  ],
  "data": {
    "header": {
      "subtitle": "Across 12 nodes"
    },
    "value": {
      "value": 64,
      "postfix": "%"
    },
    "maxValue": 100
  },
  "color": {
    "name": "Green",
    "style": "Gradient"
  }
}
```

### Percentage with unit postfix

A health/SLA percentage where the value carries a unit and the header restates it.

```json
{
  "title": "Uptime",
  "actions": [
    {
      "title": "View Status",
      "type": "link",
      "url": "https://example.com/status"
    }
  ],
  "data": {
    "header": {
      "title": "99.9%",
      "subtitle": "Last 30 days"
    },
    "value": {
      "value": 99.9,
      "postfix": "%"
    },
    "maxValue": 100
  }
}
```

### Progress toward a quota

Progress toward a goal where the value can sit anywhere from 0 to the target.

```json
{
  "title": "Quarterly target",
  "actions": [
    {
      "title": "View Goals",
      "type": "link",
      "url": "https://example.com/goals"
    }
  ],
  "data": {
    "header": {
      "title": "62 / 100",
      "subtitle": "Q2 new customers"
    },
    "value": {
      "value": 62
    },
    "maxValue": 100
  }
}
```

### Score with tick marks and a badge

A score out of a fixed total — sales performance, a health or NPS-style score — where the change since last time sits on the dial beside the number and the scale is spelled out under it.

```json
{
  "title": "Sales performance",
  "actions": [
    {
      "title": "Improve your score",
      "type": "link",
      "url": "https://example.com/score"
    }
  ],
  "data": {
    "value": {
      "value": 86
    },
    "maxValue": 100,
    "ticks": true,
    "badge": {
      "text": "+3",
      "icon": "ArrowUp",
      "color": "Green"
    },
    "label": "of 100 points"
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response.

- `gauge-contrast` — **Gauge on a contrast card.** A single reading lifted out of the board on a contrast card.
- `gauge-storage-badge` — **Capacity with a trend badge.** A capacity or quota dial where the recent change matters as much as the level — storage, seats, API quota used.
- `gauge-load-alert` — **Utilisation with a warning alert.** A utilisation dial nearing its ceiling — raise a warning alert before it maxes out.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Before declaring done, validate the response. If the `validate_widget_response` tool is available, call it with the full response body — that checks against the live contract. Otherwise validate the response's `data` field against `assets/schemas/gauge-chart.json` with any JSON Schema validator (e.g. `ajv`, python `jsonschema`).

## Styling

Styling fields use the enums documented in `SKILL.md`:

- `WidgetDataColor` — color of badges, datasets, values
- `WidgetDataAlign` — text alignment
- `WidgetDataSize` — text/icon size
- `WidgetDataIcon` — `ArrowUp` / `ArrowDown` for a change, `Star` for a rating
- `WidgetDataFill` — badge fill style

All values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Returning `value` outside `[0, maxValue]` — Dashboardbase will reject the response. Clamp upstream.
- Setting `maxValue` to `0` — must be strictly greater than `0`.
- Putting the change or the scale's meaning in `header` when it belongs on the dial — `badge` sits beside the reading and `label` under it (`"of 100 points"`).
- Forgetting the `prefix`/`postfix` on `value` (e.g. `$` or `%`) — these go on `WidgetDataValue`, not on the header.
- Returning `204` when the measured quantity is zero — send `value: 0` against the real `maxValue` instead. An empty dial reads as broken; a dial sitting at zero reads as "nothing yet". `204` is never the answer: an empty body cannot be parsed and renders the widget in an error state. Never signal emptiness with `maxValue: 0` either (that is rejected).
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
