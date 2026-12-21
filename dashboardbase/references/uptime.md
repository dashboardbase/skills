# Uptime widget

> **Load this file when:** building a status page / uptime history per service.

## Purpose

Draw a status page: one row per service — its `label` on the left, its `value` (`99.98% uptime`) on the right — over a strip of bars from its `history`, one bar per period (usually a day), oldest first, each with that period's `status` (empty when omitted). Like every other chart the strips are monochrome until you declare colours: a bar is `Light` when `Ok` and steps down the grey ramp on `Warning` and again on `Error`; give a point a `color` (`Success`, `Warning`, `Danger`, …) to colour that bar, and a service its own `color` for the dot beside its name. Put the overall verdict in `header` (`All systems operational`); the overall `status` is the live dot beside it — leave it out and the dot shows the worst service's latest bar. Rows stack one under another, and `startLabel` / `endLabel` caption the strips (`90 days ago` … `Today` when omitted). Answers "how has each service been", where a Status answers "is it up right now".

In a setup file, this widget's `type` is `uptime` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/uptime.json` for use with a JSON Schema validator:

```json
{
  "required": [
    "services"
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
    "services": {
      "maxItems": 24,
      "type": "array",
      "items": {
        "required": [
          "history",
          "label"
        ],
        "type": "object",
        "properties": {
          "label": {
            "maxLength": 60,
            "minLength": 1,
            "type": "string"
          },
          "history": {
            "maxItems": 120,
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "status": {
                  "enum": [
                    "Ok",
                    "Error",
                    "Warning"
                  ],
                  "type": "string",
                  "nullable": true
                },
                "label": {
                  "maxLength": 80,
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
                }
              },
              "additionalProperties": false
            }
          },
          "value": {
            "maxLength": 24,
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
          }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "status": {
      "enum": [
        "Ok",
        "Error",
        "Warning"
      ],
      "type": "string",
      "nullable": true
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
    "startLabel": {
      "maxLength": 24,
      "type": "string",
      "nullable": true
    },
    "endLabel": {
      "maxLength": 24,
      "type": "string",
      "nullable": true
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "System status",
  "actions": [
    {
      "title": "Open Status Page",
      "type": "link",
      "url": "https://example.com/status-page"
    }
  ],
  "data": {
    "header": {
      "title": "All systems operational",
      "subtitle": "Last incident 12 days ago"
    },
    "services": [
      {
        "label": "API",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Warning",
            "label": "Elevated latency for 40 min"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          }
        ],
        "value": "99.98% uptime"
      },
      {
        "label": "Dashboard",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          }
        ],
        "value": "100% uptime"
      },
      {
        "label": "Webhooks",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Warning",
            "label": "Delayed deliveries for 1 h"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Error",
            "label": "Deliveries failed for 2 h"
          },
          {
            "status": "Warning",
            "label": "Retrying backlog"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          }
        ],
        "value": "99.91% uptime"
      },
      {
        "label": "Notifications",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Warning",
            "label": "Push delays for 15 min"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          }
        ],
        "value": "99.99% uptime"
      }
    ],
    "status": "Ok"
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/uptime'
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

## Services

**One row per service.** Each entry in `services` is a strip; its `history` runs oldest first, so the last point is today:

```json
{
  "header": { "title": "All systems operational", "subtitle": "Last incident 12 days ago" },
  "status": "Ok",
  "services": [
    { "label": "API", "value": "99.98% uptime", "history": [ { "status": "Ok" }, { "status": "Warning", "label": "Elevated latency for 40 min" }, { "status": "Ok" } ] },
    { "label": "Webhooks", "value": "100% uptime", "history": [ { "status": "Ok" }, { "status": "Ok" }, { "status": "Ok" } ] }
  ]
}
```

A service with a shorter history than the rest is padded with empty bars on the left, so every strip ends on the same day. Send hourly points with `startLabel: "24 hours ago"` and `endLabel: "Now"` for a short-range strip.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Status page in green, amber and red

The same status page in status colours — give every `history` point a `color` (`Success`, `Warning`, `Danger`) and each service its own, since nothing is coloured unless it says so.

```json
{
  "title": "System status",
  "actions": [
    {
      "title": "Open Status Page",
      "type": "link",
      "url": "https://example.com/status-page"
    }
  ],
  "data": {
    "header": {
      "title": "All systems operational",
      "subtitle": "Last incident 12 days ago"
    },
    "services": [
      {
        "label": "API",
        "history": [
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Warning",
            "label": "Elevated latency for 40 min",
            "color": "Warning"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          }
        ],
        "value": "99.98% uptime",
        "color": "Success"
      },
      {
        "label": "Dashboard",
        "history": [
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          }
        ],
        "value": "100% uptime",
        "color": "Success"
      },
      {
        "label": "Webhooks",
        "history": [
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Warning",
            "label": "Delayed deliveries for 1 h",
            "color": "Warning"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Error",
            "label": "Deliveries failed for 2 h",
            "color": "Danger"
          },
          {
            "status": "Warning",
            "label": "Retrying backlog",
            "color": "Warning"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          }
        ],
        "value": "99.91% uptime",
        "color": "Success"
      },
      {
        "label": "Notifications",
        "history": [
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Warning",
            "label": "Push delays for 15 min",
            "color": "Warning"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          },
          {
            "status": "Ok",
            "color": "Success"
          }
        ],
        "value": "99.99% uptime",
        "color": "Success"
      }
    ],
    "status": "Ok"
  }
}
```

### Last 24 hours, one bar per hour

A short-range strip — one bar per hour, captioned with `startLabel` / `endLabel` instead of the default days.

```json
{
  "title": "Last 24 hours",
  "actions": [
    {
      "title": "Check Logs",
      "type": "link",
      "url": "https://example.com/status-logs"
    }
  ],
  "data": {
    "header": {
      "title": "Degraded",
      "subtitle": "Queue is catching up"
    },
    "services": [
      {
        "label": "API",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          }
        ],
        "value": "112 ms"
      },
      {
        "label": "Queue",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Warning",
            "label": "Backlog growing"
          },
          {
            "status": "Warning",
            "label": "Backlog growing"
          },
          {
            "status": "Warning",
            "label": "Backlog growing"
          }
        ],
        "value": "1.2k jobs"
      }
    ],
    "status": "Warning",
    "startLabel": "24 hours ago",
    "endLabel": "Now"
  }
}
```

### One service, down right now

A single service in an outage with no header — the dot and the word beside it carry the verdict, and the last bar shows today's outage.

```json
{
  "title": "Payments",
  "actions": [
    {
      "title": "Open Incident",
      "type": "link",
      "url": "https://example.com/incidents"
    }
  ],
  "data": {
    "services": [
      {
        "label": "Card payments",
        "history": [
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Ok"
          },
          {
            "status": "Warning",
            "label": "Elevated declines"
          },
          {
            "status": "Error",
            "label": "Card payments failing"
          }
        ],
        "value": "Down"
      }
    ],
    "status": "Error"
  }
}
```

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Before declaring done, validate the response. If the `validate_widget_response` tool is available, call it with the full response body — that checks against the live contract. Otherwise validate the response's `data` field against `assets/schemas/uptime.json` with any JSON Schema validator (e.g. `ajv`, python `jsonschema`).

## Styling

Styling fields use the enums documented in `SKILL.md`:

- `WidgetDataColor` — color of badges, datasets, values
- `WidgetDataAlign` — text alignment
- `WidgetDataSize` — text/icon size
- `WidgetDataIcon` — `ArrowUp` / `ArrowDown` for a change, `Star` for a rating
- `WidgetDataFill` — badge fill style

All values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending `history` newest first — the strip reads left to right, oldest period first, so the last entry is today.
- Expecting `status` alone to colour a bar green, amber or red — bars are monochrome unless the point sends a `color`, as in every other chart.
- Sending more than 120 `history` points — one per day for 90 days is the usual strip; group older periods instead of sending every check.
- Encoding uptime in `label` (`'API 99.9%'`) — send it as `value`, which is drawn on the right of the row.
- Using Uptime for a single up-or-down light — that is a Status widget. Uptime is the history behind it, one strip per service.
- Sending more than 24 `services`, or one without a `label` — group minor checks under the service they belong to.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
