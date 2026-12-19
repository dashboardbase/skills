# LineChart widget

> **Load this file when:** building a line chart / time series / trend over time / stacked or 100% area chart.

## Purpose

Render one or more series of values across a shared label axis as connected lines — ideal for time-series data (traffic, revenue, latency over time).

In a setup file, this widget's `type` is `line` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/line-chart.json` for use with a JSON Schema validator:

```json
{
  "required": [
    "datasets"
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
    "labels": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "nullable": true
    },
    "datasets": {
      "minItems": 1,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "data": {
            "type": "array",
            "items": {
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
            "nullable": true,
            "x-placeholder": true
          },
          "label": {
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
              "Comparison"
            ],
            "type": "string",
            "nullable": true
          }
        },
        "additionalProperties": false
      }
    },
    "fill": {
      "title": "Filled area",
      "type": "boolean",
      "default": true,
      "nullable": true
    },
    "ticksX": {
      "title": "X-axis labels",
      "type": "boolean",
      "default": true,
      "nullable": true
    },
    "ticksY": {
      "title": "Y-axis labels",
      "type": "boolean",
      "default": false,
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
    "smooth": {
      "title": "Smooth lines",
      "type": "boolean",
      "default": false,
      "nullable": true
    },
    "points": {
      "title": "Points",
      "type": "boolean",
      "nullable": true
    },
    "grid": {
      "title": "Gridlines",
      "type": "boolean",
      "default": true,
      "nullable": true
    },
    "target": {
      "required": [
        "value"
      ],
      "type": "object",
      "properties": {
        "value": {
          "type": "number",
          "format": "double"
        },
        "label": {
          "maxLength": 40,
          "type": "string",
          "nullable": true
        },
        "good": {
          "enum": [
            "Above",
            "Below"
          ],
          "type": "string",
          "title": "Colour by target",
          "nullable": true
        }
      },
      "additionalProperties": false,
      "nullable": true
    },
    "stacked": {
      "title": "Stacked area",
      "type": "boolean",
      "default": false,
      "nullable": true
    },
    "stackedPercent": {
      "title": "Show as 100%",
      "type": "boolean",
      "default": false,
      "nullable": true
    },
    "lastIncomplete": {
      "type": "boolean",
      "nullable": true,
      "x-placeholder": true
    },
    "markers": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "at": {
            "type": "string",
            "nullable": true
          },
          "label": {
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
          }
        },
        "additionalProperties": false
      },
      "nullable": true,
      "x-placeholder": true
    },
    "extremes": {
      "title": "High and low labels",
      "type": "boolean",
      "default": false,
      "nullable": true
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Website Traffic",
  "actions": [
    {
      "title": "Analyze Traffic",
      "type": "link",
      "url": "https://example.com/traffic-analysis"
    }
  ],
  "data": {
    "header": {
      "title": "1,010",
      "subtitle": "Last 7 days",
      "badge": {
        "text": "+12%",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "labels": [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 100
          },
          {
            "value": 120
          },
          {
            "value": 150
          },
          {
            "value": 130
          },
          {
            "value": 160
          },
          {
            "value": 180
          },
          {
            "value": 170
          }
        ],
        "label": "Page Views"
      }
    ],
    "points": false
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/api-key/linechart' \
-H "x-api-key: test"
```

## Header — headline, subtitle, and colored badge

The `header` block is optional in the schema — **always include it anyway**. Without it the chart is a bare plot with no headline and no period; the header is what makes it read at a glance. Use the three parts together:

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

The canonical example shows a single dataset because colors and multi-series are optional. To draw multiple lines, pass several entries in `datasets`; each has its own `label` and an optional `color`. `labels` is shared across all datasets. The area beneath each line is filled by default; set `fill: false` for bare lines.

```json
{
  "labels": ["Mon", "Tue"],
  "datasets": [
    { "label": "Page Views", "color": "Blue", "data": [{"value": 100}, {"value": 120}] },
    { "label": "Unique Visitors", "color": "Green", "data": [{"value": 40}, {"value": 55}] }
  ]
}
```

**Compare with a previous period** by adding the earlier series with `style: "Comparison"`. It is drawn as a dashed grey line behind the others — no fill, no dots — and the tooltip shows the change against it ("▲ 12% vs Last week"). Give it a label that names the period, and the same number of points as `labels`.

```json
{
  "labels": ["Mon", "Tue", "Wed"],
  "datasets": [
    { "label": "This week", "data": [{"value": 120}, {"value": 150}, {"value": 170}] },
    { "label": "Last week", "style": "Comparison", "data": [{"value": 100}, {"value": 130}, {"value": 140}] }
  ]
}
```

**Mark a goal** with `target`: a labelled line across the chart at that value, which the value axis always stretches to include.

```json
{
  "labels": ["Jul", "Aug", "Sep"],
  "datasets": [{ "label": "MRR", "data": [{"value": 41000, "prefix": "$"}, {"value": 44500, "prefix": "$"}, {"value": 47200, "prefix": "$"}] }],
  "target": { "value": 50000, "label": "Q3 goal" }
}
```

**Mark what happened** with `markers`: each names the reading it belongs to by its label (`at`) and is drawn as a dashed guide with its `label` in a chip above the plot, so a spike lines up with the release or campaign behind it. A `note` is shown in that reading's tooltip. Up to 8. **Label the extremes** with `extremes: true`, which prints the highest and lowest reading on the line.

```json
{
  "labels": ["Sep 1", "Sep 2", "Sep 3", "Sep 4"],
  "datasets": [{ "label": "Signups", "data": [{"value": 120}, {"value": 310}, {"value": 180}, {"value": 90}] }],
  "markers": [
    { "at": "Sep 2", "label": "Launch", "note": "Product Hunt launch" },
    { "at": "Sep 4", "label": "Outage", "color": "Danger" }
  ],
  "extremes": true
}
```

**Colour the line by the target** with `good` on it: `"Above"` draws the line and its fill green where it is above the target and red where it is below, so the story reads without the numbers; `"Below"` flips it for a metric where lower is better (churn, latency, spend). It applies to a single line that is not stacked.

```json
{
  "labels": ["Jul", "Aug", "Sep"],
  "datasets": [{ "label": "Churn", "data": [{"value": 2.4, "postfix": "%"}, {"value": 1.8, "postfix": "%"}, {"value": 2.1, "postfix": "%"}] }],
  "target": { "value": 2, "label": "Churn limit", "good": "Below" }
}
```

**Stack the areas** with `stacked: true` when the series are parts of one total in the same unit — visitors by channel, MRR by plan, requests by region. Each series is drawn as a band on top of the one before it, so the top edge is the total: put that total in `header.title`. The tooltip lists every part and the total. Do not stack series that do not add up (rates, averages, mixed units), and send no negative values.

```json
{
  "stacked": true,
  "labels": ["Jul", "Aug", "Sep"],
  "datasets": [
    { "label": "Organic", "data": [{"value": 4200}, {"value": 4600}, {"value": 5100}] },
    { "label": "Paid", "data": [{"value": 2100}, {"value": 2600}, {"value": 2400}] },
    { "label": "Referral", "data": [{"value": 900}, {"value": 1100}, {"value": 1300}] }
  ]
}
```

**Show the share over time** with `stackedPercent: true` (it stacks on its own; `stacked` can be left out). Each column is scaled to 100%, so the bands show how the mix moves rather than how the total grows — the tooltip gives each part's share and its value. Send the real values, not percentages. A comparison series has no place on a 100% chart.

```json
{
  "stackedPercent": true,
  "labels": ["Q1", "Q2", "Q3"],
  "datasets": [
    { "label": "iOS", "data": [{"value": 5200}, {"value": 6100}, {"value": 7400}] },
    { "label": "Android", "data": [{"value": 4100}, {"value": 4300}, {"value": 4500}] },
    { "label": "Web", "data": [{"value": 2600}, {"value": 2200}, {"value": 1900}] }
  ]
}
```

In a stacked chart a `style: "Comparison"` series is never added to the stack: send the previous period's **total** and it is drawn as a dashed line against the top edge. `target` is measured against the total too, or against 0–100 on a 100% chart.

**Mark the bucket still filling** with `lastIncomplete: true` when the last label is a period that has not ended — this week, this month, this quarter. The line's last stretch is dashed and its tooltip says "so far", so a month that is half over doesn't read as a crash. Leave it out and a chart whose last label is today's `YYYY-MM-DD` date is treated the same way on its own; `false` switches that off.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Minimal area under a headline

A headline total with its trend as a soft area underneath — no grid, no value axis, just the shape.

```json
{
  "title": "Total Revenue",
  "actions": [
    {
      "title": "Revenue",
      "type": "link",
      "url": "https://example.com/revenue"
    }
  ],
  "data": {
    "header": {
      "title": "$15,232",
      "subtitle": "vs last month",
      "badge": {
        "text": "+20.1%",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "labels": [
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 9800,
            "prefix": "$"
          },
          {
            "value": 10200,
            "prefix": "$"
          },
          {
            "value": 10100,
            "prefix": "$"
          },
          {
            "value": 11900,
            "prefix": "$"
          },
          {
            "value": 11700,
            "prefix": "$"
          },
          {
            "value": 12100,
            "prefix": "$"
          },
          {
            "value": 12900,
            "prefix": "$"
          },
          {
            "value": 15231,
            "prefix": "$"
          }
        ],
        "label": "Revenue",
        "color": "Light"
      }
    ],
    "fill": true,
    "ticksY": false,
    "smooth": true,
    "points": false,
    "grid": false
  }
}
```

### Two coloured series with fill

Two series that must never be confused — returning vs new, paid vs organic — in green and yellow with a soft fill.

```json
{
  "title": "Returning Rate",
  "actions": [
    {
      "title": "Customers",
      "type": "link",
      "url": "https://example.com/customers"
    }
  ],
  "data": {
    "header": {
      "title": "$42,379",
      "subtitle": "vs last period",
      "badge": {
        "text": "+2.5%",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "labels": [
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov",
      "Dec"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 1200,
            "prefix": "$"
          },
          {
            "value": 1500,
            "prefix": "$"
          },
          {
            "value": 2600,
            "prefix": "$"
          },
          {
            "value": 1900,
            "prefix": "$"
          },
          {
            "value": 2800,
            "prefix": "$"
          },
          {
            "value": 1700,
            "prefix": "$"
          },
          {
            "value": 3000,
            "prefix": "$"
          },
          {
            "value": 1900,
            "prefix": "$"
          },
          {
            "value": 2000,
            "prefix": "$"
          },
          {
            "value": 2700,
            "prefix": "$"
          },
          {
            "value": 4200,
            "prefix": "$"
          }
        ],
        "label": "Returning",
        "color": "Green"
      },
      {
        "data": [
          {
            "value": 600,
            "prefix": "$"
          },
          {
            "value": 900,
            "prefix": "$"
          },
          {
            "value": 1100,
            "prefix": "$"
          },
          {
            "value": 900,
            "prefix": "$"
          },
          {
            "value": 1300,
            "prefix": "$"
          },
          {
            "value": 900,
            "prefix": "$"
          },
          {
            "value": 1500,
            "prefix": "$"
          },
          {
            "value": 1100,
            "prefix": "$"
          },
          {
            "value": 1200,
            "prefix": "$"
          },
          {
            "value": 1400,
            "prefix": "$"
          },
          {
            "value": 2600,
            "prefix": "$"
          }
        ],
        "label": "New",
        "color": "Yellow"
      }
    ],
    "fill": true,
    "smooth": true,
    "points": false
  }
}
```

### Stacked area — a total and its parts

Series that add up to one total in the same unit — visitors by channel, MRR by plan, requests by region. Set `stacked: true` and the top edge reads as the total.

```json
{
  "title": "Visitors by channel",
  "actions": [
    {
      "title": "Traffic",
      "type": "link",
      "url": "https://example.com/traffic"
    }
  ],
  "data": {
    "header": {
      "title": "9,840",
      "subtitle": "Visitors, Nov",
      "badge": {
        "text": "+8%",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "labels": [
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 3900
          },
          {
            "value": 4100
          },
          {
            "value": 4300
          },
          {
            "value": 4200
          },
          {
            "value": 4600
          },
          {
            "value": 5000
          },
          {
            "value": 5100
          },
          {
            "value": 5400
          }
        ],
        "label": "Organic"
      },
      {
        "data": [
          {
            "value": 1800
          },
          {
            "value": 2100
          },
          {
            "value": 2000
          },
          {
            "value": 2300
          },
          {
            "value": 2600
          },
          {
            "value": 2400
          },
          {
            "value": 2700
          },
          {
            "value": 2900
          }
        ],
        "label": "Paid"
      },
      {
        "data": [
          {
            "value": 700
          },
          {
            "value": 800
          },
          {
            "value": 900
          },
          {
            "value": 900
          },
          {
            "value": 1100
          },
          {
            "value": 1200
          },
          {
            "value": 1300
          },
          {
            "value": 1540
          }
        ],
        "label": "Referral"
      }
    ],
    "smooth": true,
    "points": false,
    "grid": false,
    "stacked": true
  }
}
```

### Share of the total over time (100%)

How the mix moves when the total does not matter — platform share of sessions, plan mix of revenue. Set `stackedPercent: true` and send the real values; each column is scaled to 100%.

```json
{
  "title": "Sessions by platform",
  "actions": [
    {
      "title": "Analytics",
      "type": "link",
      "url": "https://example.com/analytics"
    }
  ],
  "data": {
    "header": {
      "title": "52%",
      "subtitle": "iOS share, Nov",
      "badge": {
        "text": "+1.3 pts",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "labels": [
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug",
      "Sep",
      "Oct",
      "Nov"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 5200
          },
          {
            "value": 5600
          },
          {
            "value": 5900
          },
          {
            "value": 6400
          },
          {
            "value": 6800
          },
          {
            "value": 7100
          },
          {
            "value": 7500
          },
          {
            "value": 7900
          }
        ],
        "label": "iOS"
      },
      {
        "data": [
          {
            "value": 4100
          },
          {
            "value": 4200
          },
          {
            "value": 4300
          },
          {
            "value": 4300
          },
          {
            "value": 4400
          },
          {
            "value": 4500
          },
          {
            "value": 4500
          },
          {
            "value": 4600
          }
        ],
        "label": "Android"
      },
      {
        "data": [
          {
            "value": 3400
          },
          {
            "value": 3200
          },
          {
            "value": 3100
          },
          {
            "value": 2900
          },
          {
            "value": 2800
          },
          {
            "value": 2700
          },
          {
            "value": 2700
          },
          {
            "value": 2600
          }
        ],
        "label": "Web"
      }
    ],
    "ticksY": true,
    "points": false,
    "stackedPercent": true
  }
}
```

### Rate with its unit and change

A rate or price whose unit belongs beside it — an exchange rate, a cost per token — with the change over the window in red or green.

```json
{
  "title": "Exchange rates",
  "actions": [
    {
      "title": "Convert",
      "type": "link",
      "url": "https://example.com/convert"
    }
  ],
  "data": {
    "header": {
      "title": "1.0907",
      "subtitle": "in 30D",
      "badge": {
        "text": "-1.28%",
        "icon": "ArrowDown",
        "color": "Danger"
      },
      "unit": "USD"
    },
    "labels": [
      "Jun 3",
      "Jun 8",
      "Jun 13",
      "Jun 18",
      "Jun 23",
      "Jun 30"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 1.108,
            "postfix": " USD"
          },
          {
            "value": 1.112,
            "postfix": " USD"
          },
          {
            "value": 1.104,
            "postfix": " USD"
          },
          {
            "value": 1.109,
            "postfix": " USD"
          },
          {
            "value": 1.098,
            "postfix": " USD"
          },
          {
            "value": 1.0907,
            "postfix": " USD"
          }
        ],
        "label": "EUR → USD",
        "color": "Light"
      }
    ],
    "fill": true,
    "ticksY": false,
    "points": false,
    "grid": false
  }
}
```

### Usage climbing toward a limit

A cumulative count heading for a hard cap — the limit drawn as a target line so the gap reads at a glance.

```json
{
  "title": "Additional Tokens",
  "actions": [
    {
      "title": "Plan",
      "type": "link",
      "url": "https://example.com/plan"
    }
  ],
  "data": {
    "header": {
      "subtitle": "Avg 307k"
    },
    "labels": [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ],
    "datasets": [
      {
        "data": [
          {
            "value": 20000
          },
          {
            "value": 160000
          },
          {
            "value": 300000
          },
          {
            "value": 370000
          },
          {
            "value": 330000
          },
          {
            "value": 320000
          },
          {
            "value": 650000
          }
        ],
        "label": "Tokens",
        "color": "Light"
      }
    ],
    "fill": false,
    "ticksY": true,
    "smooth": true,
    "points": false,
    "target": {
      "value": 1000000,
      "label": "Limit"
    }
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response.

- `line-week-vs-average` — **This week against the average.** This period's line against a quieter typical one, each total in the header with its unit.
- `line-campaign-two` — **Visits and bookings over a week.** Two related series over a short window — visited and booked — with each total in the header and the change on the right.
- `line-gradient` — **Trend on a gradient card.** The board's main trend on a gradient card — one series in the card's ink.
- `line-contrast` — **Trend on a contrast card.** A single trend that should read first in the room, on a contrast card.
- `line-multi-series` — **Multi-series (filled).** Comparing two trends on one chart with a filled area beneath each line.
- `line-ops-latency` — **Latency trend (unit postfix).** An average/percentile metric over time where each point carries a unit (ms, %, $).
- `line-traffic-alert` — **Trend with an info alert.** A trend where a spike has a known cause — add an info alert so viewers don't misread it.
- `line-multi-header` — **Trend with a header strip.** One endpoint should carry several headline numbers above a single trend — visitors, new visitors, engagement and the running total, instead of four separate KPI widgets.
- `line-vs-previous-period` — **This period vs the last one.** A trend that should be read against the same window before it — this week vs last week, this year vs last year.
- `line-target` — **Trend toward a target.** A metric tracked against a goal, quota or budget — MRR toward this quarter's target, spend against a monthly budget.
- `line-stacked-vs-last-year` — **Stacked total against last year.** A total split into its parts that should also be read against the same window a year earlier — MRR by plan vs last year. Send last year's total as a `Comparison` series; it is drawn against the top of the stack.
- `line-smooth-clean` — **Smooth curve, no gridlines.** A longer trend read for its shape rather than its exact values — daily active users over two weeks on a wallboard.
- `line-icon-hint` — **Chart with a title icon and an explanation.** A chart whose metric needs defining for the people reading it (who counts as an active user), with an icon that ties it to the KPI tiles beside it.
- `line-color` — **Chart on a coloured card.** The trend a board is built around, given the brand colour so it reads as the headline chart rather than one card among many.
- `line-target-colored` — **Line coloured by its target.** One metric judged against a limit or goal, where the reader should see on track or missing it before reading a number — churn under 2%, latency under an SLA, signups above a daily goal.
- `line-markers` — **Events and the high and low on a trend.** A trend whose spikes and dips have known causes — a launch, a campaign, an outage — marked on the day they happened (up to 8 `markers`), with `extremes` printing the highest and lowest reading.
- `line-so-far` — **This month so far.** A trend by week, month or quarter whose last period has not ended yet, so a half-over month doesn't read as a drop — send `lastIncomplete: true`.
- `line-tabs` — **Tabs: switch the metric.** One chart the viewer flips between related metrics over the same days (visitors, signups, conversion) — up to 3 `tabs`, each a full LineChart `data`.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Before declaring done, validate the response. If the `validate_widget_response` tool is available, call it with the full response body — that checks against the live contract. Otherwise validate the response's `data` field against `assets/schemas/line-chart.json` with any JSON Schema validator (e.g. `ajv`, python `jsonschema`).

## Styling

Styling fields use the enums documented in `SKILL.md`:

- `WidgetDataColor` — color of badges, datasets, values
- `WidgetDataAlign` — text alignment
- `WidgetDataSize` — text/icon size
- `WidgetDataIcon` — `ArrowUp` / `ArrowDown` for a change, `Star` for a rating
- `WidgetDataFill` — badge fill style

All values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending `labels` as timestamps (`'2026-05-19T00:00:00Z'`) — labels are shown as sent, except that a set made entirely of plain `YYYY-MM-DD` dates is shortened to `'May 19'`. Send plain dates or your own short text (`'Mon'`, `'May 19'`).
- Sending uneven dataset lengths — every dataset's `data` length should match `labels`.
- Returning `null` between values to indicate a gap — Dashboardbase expects every index to have a `{ "value": <number> }` entry.
- Returning `204` (or an empty series) for a period with no activity — emit every bucket in the window with `{ "value": 0 }` instead. A flat zero line is the honest answer and reads as intentional; a blank widget reads as broken.
- Turning `ticksX` off for a long daily series — the labels stay level and thin themselves to fit, so thirty or ninety dates read fine. Leave them on and keep each label short (`"Sep 9"`, not `"2026-09-09T00:00:00Z"`); the dates are what make the trend readable.
- Setting `fill`, `grid` or `points` just to make the chart look finished — omit them. The defaults (filled area, faint value gridlines, dots only on short series, straight segments) are the designed look; the fields exist only to switch an effect off (`fill: false`, `grid: false`, `points: false`) or to ask for curves (`smooth: true`).
- Sending a previous period as an ordinary second series — set `style: "Comparison"` on it so it reads as the baseline (a dashed grey ghost) rather than a competing line, and label it with the period (`"Last week"`, `"2025"`).
- Using a flat second series, or a header block, to show a goal — send `target: { "value": 50000, "label": "Q3 goal" }` instead. It draws one labelled line and keeps it on the chart even when every reading is below it.
- Stacking series that do not add up — `stacked: true` says the top edge is a total. Rates, averages and series in different units are separate lines; leave `stacked` out.
- Sending percentages to a 100% chart — with `stackedPercent: true` send the real values (users, dollars); the chart works out each part's share per column and still shows the value in the tooltip.
- Leaving this month's (or this week's) point as an ordinary reading while the period is still running — the line appears to crash. Send `lastIncomplete: true` and its last stretch is drawn dashed, "so far".
- Annotating an event with a second series, a point `note` nobody hovers, or the header — send `markers: [{ "at": "Sep 2", "label": "Launch" }]` and it is drawn on the chart at that reading. `at` must be one of `labels`.
- Colouring readings red or green one by one to show a goal being missed — set `good` on the `target` (`"Above"`, or `"Below"` when lower is better) and the line is coloured by the side of the target it is on, fill included.
- Sending a negative value to a stacked chart — bands cannot hang below zero, and the response fails validation. For gains and losses use a BarChart.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
