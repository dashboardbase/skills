# Table widget

> **Load this file when:** building a table / list / rows-and-columns widget.

## Purpose

Render rows of structured data with optional column labels — ideal for top-N lists, ranked items, status grids, recent activity. A ranked list can carry a quiet bar behind each row (`bar` on one cell, 0–100) so every row reads against the top one, any cell can draw a sparkline of its recent readings (`trend`), any cell can draw an inline progress bar with its percentage (`progress`, as many per row as there are columns for it), a cell without a picture can lead with a square `icon` tile instead: a bundled icon, a country flag or a person's initials, either picture can be cropped round (`imageShape: "Circle"`) and carry a small round flag, icon or initials pinned to its corner (`imageBadge`) — a fund's logo with the market it trades on, any cell can carry a muted second line (`subtitle`) under its text — an email under a name, a price under a product — and a row can end in a ⋮ menu of its own links (`actions` on one cell, the same shape as the widget's).

In a setup file, this widget's `type` is `table` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/table.json` for use with a JSON Schema validator:

```json
{
  "required": ["rows"],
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
    "columns": {
      "type": ["array", "null"],
      "items": {
        "type": "object",
        "properties": {
          "text": { "type": ["string", "null"] },
          "width": { "type": ["integer", "null"], "format": "int32" }
        },
        "additionalProperties": false
      }
    },
    "rows": {
      "minItems": 1,
      "type": "array",
      "items": {
        "minItems": 1,
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "text": { "type": ["string", "null"] },
            "imageUrl": { "type": ["string", "null"], "x-placeholder": true },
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
            "link": { "type": ["string", "null"], "x-placeholder": true },
            "bar": { "maximum": 100, "minimum": 0, "type": ["number", "null"], "format": "double" },
            "trend": {
              "oneOf": [
                {
                  "maxItems": 120,
                  "minItems": 2,
                  "type": "array",
                  "items": { "type": "number", "format": "double" },
                  "x-placeholder": true
                },
                {
                  "required": ["values"],
                  "type": "object",
                  "properties": {
                    "values": {
                      "maxItems": 120,
                      "minItems": 2,
                      "type": "array",
                      "items": { "type": "number", "format": "double" },
                      "x-placeholder": true
                    },
                    "color": {
                      "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                      "type": ["string", "null"]
                    },
                    "smooth": { "title": "Smooth line", "type": ["boolean", "null"], "default": false },
                    "fill": { "title": "Filled area", "type": ["boolean", "null"], "default": true },
                    "type": { "enum": ["Line", "Bars", null], "type": ["string", "null"], "title": "Trend style" }
                  },
                  "additionalProperties": false
                },
                { "type": "null" }
              ]
            },
            "progress": {
              "required": ["value"],
              "type": ["object", "null"],
              "properties": {
                "value": { "type": "number", "format": "double" },
                "max": { "type": ["number", "null"], "format": "double" },
                "label": { "type": ["string", "null"] },
                "color": {
                  "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                  "type": ["string", "null"]
                },
                "shape": { "enum": ["Bar", "Ring", "Meter", null], "type": ["string", "null"] },
                "display": { "maxLength": 24, "type": ["string", "null"] },
                "marker": {
                  "required": ["value"],
                  "type": ["object", "null"],
                  "properties": {
                    "value": { "type": "number", "format": "double" },
                    "label": { "maxLength": 32, "type": ["string", "null"] }
                  },
                  "additionalProperties": false
                }
              },
              "additionalProperties": false
            },
            "icon": {
              "type": ["object", "null"],
              "properties": {
                "name": {
                  "enum": ["Analytics", "Bag", "BarChart", "Briefcase", "Bug", "Calendar", "Card", "Cart", "Cash", "Chat", "CheckCircle", "Cloud", "Code", "Cube", "Desktop", "Download", "Eye", "Flash", "Gift", "Globe", "Heart", "Home", "Location", "Mail", "Megaphone", "Notifications", "People", "Person", "PersonAdd", "Phone", "PieChart", "Pulse", "Receipt", "Rocket", "Server", "Shield", "Speedometer", "Star", "Ticket", "Time", "TrendingDown", "TrendingUp", "Trophy", "Wallet", "Warning", null],
                  "type": ["string", "null"]
                },
                "country": { "type": ["string", "null"] },
                "initials": { "type": ["string", "null"] },
                "color": {
                  "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                  "type": ["string", "null"]
                }
              },
              "additionalProperties": false
            },
            "subtitle": { "type": ["string", "null"] },
            "actions": {
              "type": ["array", "null"],
              "items": {
                "type": "object",
                "properties": {
                  "title": { "type": ["string", "null"] },
                  "type": { "enum": ["link"], "type": "string" },
                  "url": { "type": ["string", "null"], "x-placeholder": true }
                },
                "additionalProperties": false
              }
            },
            "avatars": {
              "required": ["items"],
              "type": ["object", "null"],
              "properties": {
                "items": {
                  "maxItems": 10,
                  "minItems": 1,
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "initials": { "type": ["string", "null"] },
                      "imageUrl": { "type": ["string", "null"], "x-placeholder": true },
                      "color": {
                        "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                        "type": ["string", "null"]
                      }
                    },
                    "additionalProperties": false
                  }
                },
                "more": { "maximum": 2147483647, "minimum": 0, "type": ["integer", "null"], "format": "int32" }
              },
              "additionalProperties": false,
              "x-placeholder": true
            },
            "imageShape": { "enum": ["Square", "Circle", null], "type": ["string", "null"], "default": "Square" },
            "imageBadge": {
              "type": ["object", "null"],
              "properties": {
                "name": {
                  "enum": ["Analytics", "Bag", "BarChart", "Briefcase", "Bug", "Calendar", "Card", "Cart", "Cash", "Chat", "CheckCircle", "Cloud", "Code", "Cube", "Desktop", "Download", "Eye", "Flash", "Gift", "Globe", "Heart", "Home", "Location", "Mail", "Megaphone", "Notifications", "People", "Person", "PersonAdd", "Phone", "PieChart", "Pulse", "Receipt", "Rocket", "Server", "Shield", "Speedometer", "Star", "Ticket", "Time", "TrendingDown", "TrendingUp", "Trophy", "Wallet", "Warning", null],
                  "type": ["string", "null"]
                },
                "country": { "type": ["string", "null"] },
                "initials": { "type": ["string", "null"] },
                "color": {
                  "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
                  "type": ["string", "null"]
                }
              },
              "additionalProperties": false
            }
          },
          "additionalProperties": false
        }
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
    "pagination": {
      "required": ["page", "pageSize"],
      "type": ["object", "null"],
      "properties": {
        "page": { "type": "integer", "format": "int32" },
        "pageSize": { "type": "integer", "format": "int32" },
        "total": { "type": ["integer", "null"], "format": "int32" },
        "hasMore": { "type": ["boolean", "null"] }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Products",
  "actions": [{ "title": "View All Products", "type": "link", "url": "https://example.com/products" }],
  "data": {
    "header": { "title": "128", "subtitle": "Products in stock" },
    "columns": [
      { "text": "Product", "width": 40 },
      { "text": "Status", "width": 25 },
      { "text": "Price", "width": 20 },
      { "text": "Link", "width": 15 }
    ],
    "rows": [
      [
        { "text": "Graphic T-Shirt", "imageUrl": "https://app.dashboardbase.com/assets/example/product1.jpeg" },
        { "text": "In Stock", "badge": { "text": "Available", "icon": "ArrowUp", "color": "Success" } },
        { "text": "$29" },
        { "text": "View", "link": "https://example.com/products/graphic-t-shirt" }
      ],
      [
        { "text": "Slim Fit Pants", "imageUrl": "https://app.dashboardbase.com/assets/example/product2.jpeg" },
        { "text": "Low Stock", "badge": { "text": "Few left", "color": "Warning" } },
        { "text": "$59" },
        { "text": "View", "link": "https://example.com/products/slim-fit-pants" }
      ],
      [
        { "text": "Zip-Up Hoodie", "imageUrl": "https://app.dashboardbase.com/assets/example/product3.jpeg" },
        {
          "text": "Out of Stock",
          "badge": { "text": "Sold out", "icon": "ArrowDown", "color": "Danger", "fill": "Solid" }
        },
        { "text": "$79" },
        { "text": "View", "link": "https://example.com/products/zip-up-hoodie" }
      ]
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/tablechart'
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

## Sparkline cells

Any cell can carry `trend` — the same as a KPI's: the recent readings, oldest first, ending with the reading the row shows, as a plain array of numbers or, when the line needs styling, an object with that array in `values` and `color`, `smooth` and `fill` beside it. It is drawn as a small sparkline in that cell, the same line a KPI draws beside its number, coloured like the cell's badge with a soft fill under it. Give the trend its own column (a cell with only `trend`) or put it beside a value (a cell with `text` and `trend`; the line sits before the text so numbers stay right-aligned). On a phone a line that shares its cell with a value is left out so the columns still fit; one in its own column always shows. Like a KPI it is drawn with straight segments; set `smooth: true` for a curve, `color` to pick the line's colour (a cell without a badge or `color` draws it in the card's own text colour), and `fill: false` for a bare line. Each row's line is scaled to its own readings, so it shows the row's shape, not its size against the other rows — use `bar` for that.

```json
{
  "columns": [{ "text": "Product", "width": 45 }, { "text": "Last 14 days", "width": 30 }, { "text": "Revenue", "width": 25 }],
  "rows": [
    [{ "text": "Pro plan" }, { "trend": { "values": [320, 340, 335, 360, 390, 410, 440], "color": "Success" } }, { "text": "$4,400" }],
    [{ "text": "Starter" }, { "trend": [120, 118, 125, 131, 128, 140, 152] }, { "text": "$1,520" }]
  ]
}
```

## Icon tiles

Where a row has no picture to show, a cell can lead with a square `icon` tile instead — drawn in the
same rounded box as an `imageUrl`, so a leaderboard of people without photos or a breakdown by
country reads as cleanly as a product list with thumbnails. Set **exactly one** of:

- `name` — one of the bundled icons: `Analytics`, `Bag`, `BarChart`, `Briefcase`, `Bug`, `Calendar`, `Card`, `Cart`, `Cash`, `Chat`, `CheckCircle`, `Cloud`, `Code`, `Cube`, `Desktop`, `Download`, `Eye`, `Flash`, `Gift`, `Globe`, `Heart`, `Home`, `Location`, `Mail`, `Megaphone`, `Notifications`, `People`, `Person`, `PersonAdd`, `Phone`, `PieChart`, `Pulse`, `Receipt`, `Rocket`, `Server`, `Shield`, `Speedometer`, `Star`, `Ticket`, `Time`, `TrendingDown`, `TrendingUp`, `Trophy`, `Wallet`, or `Warning`. The same names as the envelope's title `icon`.
- `country` — a flag, as a two-letter ISO 3166-1 alpha-2 code in either case (`"DK"`, `"us"`). The United Kingdom is `GB`, not `UK`. A code without a flag is shown as its two letters and flagged by the validator.
- `initials` — one to 3 characters (`"NA"`, `"ML"`), shown in capitals. Send the initials themselves, not the full name — the tile does not work them out.

`color` is optional and tints the tile with any `WidgetDataColor` (e.g. `"Success"`); without it the
tile is the card's quiet neutral. Put the name or label in the same cell's `text` — the tile sits
before it. When a cell has both `imageUrl` and `icon`, the image is drawn and the tile takes over if
the image fails to load.

```json
[
  { "text": "Neil Ashworth", "icon": { "initials": "NA" } },
  { "text": "Denmark", "icon": { "country": "DK" } },
  { "text": "Orders", "icon": { "name": "Cart", "color": "Success" } }
]
```

Country codes with a flag:

`AD`, `AE`, `AF`, `AG`, `AI`, `AL`, `AM`, `AO`, `AQ`, `AR`, `AS`, `AT`, `AU`, `AW`, `AX`, `AZ`, `BA`, `BB`, `BD`, `BE`, `BF`, `BG`, `BH`, `BI`, `BJ`, `BL`, `BM`, `BN`, `BO`, `BQ`, `BR`, `BS`, `BT`, `BV`, `BW`, `BY`, `BZ`, `CA`, `CC`, `CD`, `CF`, `CG`, `CH`, `CI`, `CK`, `CL`, `CM`, `CN`, `CO`, `CP`, `CR`, `CU`, `CV`, `CW`, `CX`, `CY`, `CZ`, `DE`, `DG`, `DJ`, `DK`, `DM`, `DO`, `DZ`, `EC`, `EE`, `EG`, `EH`, `ER`, `ES`, `ET`, `EU`, `FI`, `FJ`, `FK`, `FM`, `FO`, `FR`, `GA`, `GB`, `GD`, `GE`, `GF`, `GG`, `GH`, `GI`, `GL`, `GM`, `GN`, `GP`, `GQ`, `GR`, `GS`, `GT`, `GU`, `GW`, `GY`, `HK`, `HM`, `HN`, `HR`, `HT`, `HU`, `IC`, `ID`, `IE`, `IL`, `IM`, `IN`, `IO`, `IQ`, `IR`, `IS`, `IT`, `JE`, `JM`, `JO`, `JP`, `KE`, `KG`, `KH`, `KI`, `KM`, `KN`, `KP`, `KR`, `KW`, `KY`, `KZ`, `LA`, `LB`, `LC`, `LI`, `LK`, `LR`, `LS`, `LT`, `LU`, `LV`, `LY`, `MA`, `MC`, `MD`, `ME`, `MF`, `MG`, `MH`, `MK`, `ML`, `MM`, `MN`, `MO`, `MP`, `MQ`, `MR`, `MS`, `MT`, `MU`, `MV`, `MW`, `MX`, `MY`, `MZ`, `NA`, `NC`, `NE`, `NF`, `NG`, `NI`, `NL`, `NO`, `NP`, `NR`, `NU`, `NZ`, `OM`, `PA`, `PC`, `PE`, `PF`, `PG`, `PH`, `PK`, `PL`, `PM`, `PN`, `PR`, `PS`, `PT`, `PW`, `PY`, `QA`, `RE`, `RO`, `RS`, `RU`, `RW`, `SA`, `SB`, `SC`, `SD`, `SE`, `SG`, `SH`, `SI`, `SJ`, `SK`, `SL`, `SM`, `SN`, `SO`, `SR`, `SS`, `ST`, `SV`, `SX`, `SY`, `SZ`, `TC`, `TD`, `TF`, `TG`, `TH`, `TJ`, `TK`, `TL`, `TM`, `TN`, `TO`, `TR`, `TT`, `TV`, `TW`, `TZ`, `UA`, `UG`, `UM`, `UN`, `US`, `UY`, `UZ`, `VA`, `VC`, `VE`, `VG`, `VI`, `VN`, `VU`, `WF`, `WS`, `XK`, `YE`, `YT`, `ZA`, `ZM`, `ZW`

## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Wide list with trends and two-line cells

A full-width list where every row is a thing with its own performance — links, campaigns, products — the identifier under the name, a sparkline beside the volume, rates and a status.

```json
{
  "title": "Your links",
  "actions": [{ "title": "New link", "type": "link", "url": "https://example.com/links" }],
  "data": {
    "header": { "subtitle": "Clicks, conversions and EPC for the last 30 days. Commission is all time." },
    "columns": [
      { "text": "Link", "width": 20 },
      { "text": "Campaign", "width": 15 },
      { "text": "Channel", "width": 10 },
      { "text": "Clicks (30d)", "width": 14 },
      { "text": "Conversions", "width": 9 },
      { "text": "Conv. rate", "width": 8 },
      { "text": "EPC", "width": 6 },
      { "text": "Commission", "width": 10 },
      { "text": "Status", "width": 8 }
    ],
    "rows": [
      [
        { "text": "Aria ANC review video", "subtitle": "go.tobyb.link/aria-review" },
        { "text": "Northwind Audio", "subtitle": "8% per sale" },
        { "text": "YouTube" },
        { "text": "1,324", "trend": { "values": [40, 38, 42, 39, 41, 44, 52], "color": "Light" } },
        { "text": "44" },
        { "text": "3.32%" },
        { "text": "$0.59" },
        { "text": "$3,431" },
        {
          "badge": { "text": "Active", "color": "Success", "fill": "Dot" },
          "actions": [
            { "title": "Edit link", "type": "link", "url": "https://example.com/links/1/edit-link" },
            { "title": "Pause", "type": "link", "url": "https://example.com/links/1/pause" }
          ]
        }
      ],
      [
        { "text": "Black Friday story", "subtitle": "go.tobyb.link/bf-audio" },
        { "text": "Northwind Audio", "subtitle": "8% per sale" },
        { "text": "Instagram" },
        { "text": "660", "trend": { "values": [2, 2, 3, 10, 18, 20, 22], "color": "Light" } },
        { "text": "20" },
        { "text": "3.03%" },
        { "text": "$0.60" },
        { "text": "$395" },
        {
          "badge": { "text": "Active", "color": "Success", "fill": "Dot" },
          "actions": [
            { "title": "Edit link", "type": "link", "url": "https://example.com/links/2/edit-link" },
            { "title": "Pause", "type": "link", "url": "https://example.com/links/2/pause" }
          ]
        }
      ],
      [
        { "text": "Morning routine TikTok", "subtitle": "go.tobyb.link/glow" },
        { "text": "Lumen Skincare", "subtitle": "15% per sale" },
        { "text": "TikTok" },
        { "text": "2,290", "trend": { "values": [60, 55, 64, 58, 66, 60, 70], "color": "Light" } },
        { "text": "113" },
        { "text": "4.93%" },
        { "text": "$0.49" },
        { "text": "$4,562" },
        {
          "badge": { "text": "Active", "color": "Success", "fill": "Dot" },
          "actions": [
            { "title": "Edit link", "type": "link", "url": "https://example.com/links/3/edit-link" },
            { "title": "Pause", "type": "link", "url": "https://example.com/links/3/pause" }
          ]
        }
      ]
    ]
  }
}
```

### People directory with role and status

A team or customer roster — initials, the email under the name, a role, a department tag and an employment status.

```json
{
  "title": "All Employees",
  "actions": [{ "title": "Directory", "type": "link", "url": "https://example.com/employees" }],
  "data": {
    "columns": [
      { "text": "Employee", "width": 36 },
      { "text": "Role", "width": 24 },
      { "text": "Department", "width": 22 },
      { "text": "Status", "width": 18 }
    ],
    "rows": [
      [
        { "text": "Justin Vetrovs", "icon": { "initials": "JV" }, "subtitle": "justin.vetrovs@example.com" },
        { "text": "Project Manager" },
        { "badge": { "text": "Team Projects", "color": "Gray", "fill": "Outline" } },
        { "badge": { "text": "Full-time", "color": "Success", "fill": "Dot" } }
      ],
      [
        { "text": "Ahmad Kenter", "icon": { "initials": "AK" }, "subtitle": "ahmad.kenter@example.com" },
        { "text": "Web Designer" },
        { "badge": { "text": "Head of Projects", "color": "Gray", "fill": "Outline" } },
        { "badge": { "text": "Full-time", "color": "Success", "fill": "Dot" } }
      ],
      [
        { "text": "Davis Herwitz", "icon": { "initials": "DH" }, "subtitle": "davis.herwitz@example.com" },
        { "text": "Marketing Coordinator" },
        { "badge": { "text": "Client & Team", "color": "Gray", "fill": "Outline" } },
        { "badge": { "text": "Full-time", "color": "Success", "fill": "Dot" } }
      ]
    ]
  }
}
```

### Recent files with type icons

A recent-activity list where an icon says what each row is — file types, event kinds — with size and date beside it.

```json
{
  "title": "Recently Uploaded Files",
  "actions": [{ "title": "View all", "type": "link", "url": "https://example.com/files" }],
  "data": {
    "columns": [{ "text": "Name", "width": 52 }, { "text": "Size", "width": 20 }, { "text": "Uploaded", "width": 28 }],
    "rows": [
      [
        { "text": "project-proposal.docx", "icon": { "name": "Receipt" } },
        { "text": "2.38 MB" },
        { "text": "Aug 19, 2026" }
      ],
      [{ "text": "company-logo.png", "icon": { "name": "Eye" } }, { "text": "1.14 MB" }, { "text": "Aug 18, 2026" }],
      [{ "text": "budget.xlsx", "icon": { "name": "Analytics" } }, { "text": "957.03 KB" }, { "text": "Aug 14, 2026" }]
    ]
  }
}
```

### Transactions in and out

A ledger where money moves both ways — an arrow tile per direction, the state and date under the description, incoming amounts in green.

```json
{
  "title": "Transactions",
  "actions": [{ "title": "View all", "type": "link", "url": "https://example.com/transactions" }],
  "data": {
    "header": { "subtitle": "Updated every few minutes" },
    "columns": [{ "text": "Transaction", "width": 70 }, { "text": "Amount", "width": 30 }],
    "rows": [
      [
        {
          "text": "Withdrawal to JP Morgan Chase (1133)",
          "icon": { "name": "TrendingUp" },
          "subtitle": "Completed · Aug 20, 2025"
        },
        { "text": "-3,420.00 USD" }
      ],
      [
        { "text": "Payment from Stripe", "icon": { "name": "TrendingDown" }, "subtitle": "Completed · Aug 18, 2025" },
        { "badge": { "text": "+2,345.75 USD", "color": "Success", "fill": "Clear" } }
      ],
      [
        {
          "text": "Withdrawal to Citibank (2290)",
          "icon": { "name": "TrendingUp" },
          "subtitle": "Completed · Aug 5, 2025"
        },
        { "text": "-202.99 USD" }
      ]
    ]
  }
}
```

### Countries with change under each

Sales or traffic by country where each row carries its own change — the flag, the change as a second line, the total on the right.

```json
{
  "title": "Sales by Countries",
  "actions": [{ "title": "View all", "type": "link", "url": "https://example.com/countries" }],
  "data": {
    "header": { "subtitle": "Last 28 days" },
    "rows": [
      [
        { "text": "United States", "icon": { "country": "US" }, "subtitle": "+27.4% vs last month" },
        { "text": "$48,920" }
      ],
      [{ "text": "Australia", "icon": { "country": "AU" }, "subtitle": "+10.9% vs last month" }, { "text": "$14,310" }],
      [{ "text": "Brazil", "icon": { "country": "BR" }, "subtitle": "+20.1% vs last month" }, { "text": "$12,460" }]
    ]
  }
}
```

### Funnel steps with change

A campaign or funnel read top to bottom — an icon per step, the count, and the change in colour.

```json
{
  "title": "Monthly Campaign State",
  "actions": [{ "title": "Campaigns", "type": "link", "url": "https://example.com/campaigns" }],
  "data": {
    "header": { "subtitle": "Last 30 days" },
    "rows": [
      [
        { "text": "Emails sent", "icon": { "name": "Mail" } },
        { "text": "12,400" },
        { "badge": { "text": "-0.3%", "color": "Danger", "fill": "Clear" } }
      ],
      [
        { "text": "Opened", "icon": { "name": "Eye" } },
        { "text": "6,043" },
        { "badge": { "text": "+2.1%", "color": "Success", "fill": "Clear" } }
      ],
      [
        { "text": "Clicked", "icon": { "name": "Flash" } },
        { "text": "600" },
        { "badge": { "text": "-2.1%", "color": "Danger", "fill": "Clear" } }
      ]
    ]
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.

- `table-top-customers` — **Ranked top-N list.** A leaderboard / top-N list of text values with one badge column for a status or tier.
- `table-row-bars` — **Ranked list with row bars.** A ranked breakdown (top pages, referrers, countries, customers) where the reader should see each row's size relative to the others at a glance — set `bar` on the cell holding the number, scaled so the top row is 100.
- `table-sparklines` — **Rows with sparklines.** A breakdown (plans, products, regions, endpoints) where each row has a recent history worth seeing next to its current value — set `trend` on a cell, oldest reading first, ending with the value the row shows.
- `table-status-grid` — **Status grid (coloured badges).** A grid of services/checks where each row's badge colour communicates health.
- `table-incident-alert` — **Status grid with a warning alert.** A grid of services where some are degraded — summarise the impact in a warning alert above the table.
- `table-multi-header` — **Rows under a header strip.** A list that should be read against its totals — put the summary numbers in the header strip instead of building separate KPI widgets beside the table.
- `table-progress` — **Progress bars in cells.** Rows that each track progress toward something — projects against their fee, tasks against their estimate, goals per team — with one or more bars per row and a colour for the rows that need attention.
- `table-initials` — **People without photos (initials).** A ranked list of people — reviewers, sales reps, contractors — where there is no photo to show: each row leads with a tile of the person's initials.
- `table-countries` — **Breakdown by country (flags).** A list keyed by country — revenue, users or orders per market — where a flag beside each name makes the list scannable.
- `table-round-logos` — **Round logos with a flag badge.** A list of funds, stocks, apps or accounts that each have a logo — crop it round with `imageShape: "Circle"` and pin the market, country or platform to its corner with `imageBadge`; a sparkline and a coloured change sit on the right.
- `table-round-logos-list` — **Logo list with a flag badge.** A short related-items list — similar funds, competitors, top apps — where each row is a round logo with a flag in its corner, a name and one figure.
- `table-tabs` — **Tabs: one breakdown three ways.** One total broken down by several dimensions the viewer switches between (pages, referrers, countries) — up to 3 `tabs`, each holding the Table's normal `data`.

With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `table-payments` — **Payments with status pills.** Recent transactions or orders where each row ends in a calm status — Success, Processing, Failed — as a dot pill.
- `table-orders-people` — **Orders with people and a second line.** An order or ticket list where each row names a person and an item — initials tiles, the item under the order number, a status pill.
- `table-best-sellers` — **Best sellers with units and revenue.** Top products ranked by revenue — the price under the name, units sold as a bar against the best seller, and the total.
- `table-listings` — **Listings with the people on each.** Properties, deals or projects where who is involved matters — the address under the name, a stack of avatars with a count, and a status.
- `table-bookings` — **Bookings with type and status pills.** A reservation or ticket list with two tagged columns — the kind of thing booked and where it stands.
- `table-projects` — **Projects with status and progress.** A portfolio list — the client, the deadline, where it stands and how far along it is.
- `table-leads-contrast` — **Lead list on a contrast card.** A short follow-up list that should stand out from the board's charts — people with where they are, on a contrast card.
- `table-team-gradient` — **Team list on a gradient card.** A small roster that is the board's focus — who is on call, who joined — on a gradient card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Expecting the card to page — it scrolls the rows it is given, never asks for another page and ignores `pagination`. A longer list is paged in View data, which calls the same endpoint with `view=data&page=1&pageSize=50` and reads `pagination` (`page` and `pageSize` required, `total` or `hasMore` optional) from the answer.
- Rows is `List<List<Column>>` (a 2-D array), not a list of objects — each row is an array of column cells.
- Putting column labels in `headers` — that is now the header strip. Column labels live in `columns`; a legacy `headers: [{text, width}]` is still accepted and read as `columns`, but new endpoints should send `columns`.
- Sending five or more columns — a phone shows three or four and hides the rest behind a sideways scroll. Keep the ones people act on, and put secondary facts in the first cell's `subtitle` (the subject with the customer under it).
- Column widths in `columns` must sum to ~100 (they're treated as percentages).
- Putting a URL in `text` instead of `link` — set `link` for clickable cells; `text` is the visible label.
- Using `imageUrl` for inline icons — it renders as an image; for badges use `badge`, and for an icon, a country flag or a person's initials in the picture's place use `icon` (`{ "name": "People" }`, `{ "country": "DK" }` or `{ "initials": "NA" }`).
- Faking a round logo with a pre-cropped image, or putting the flag in its own column — send the square logo with `imageShape: "Circle"` and the flag as `imageBadge: { "country": "DE" }`. `imageBadge` is an icon tile (`name`, `country` or `initials`), not a text `badge`, and needs an `imageUrl` or `icon` to sit on.
- Setting more than one of `icon.name`, `icon.country` and `icon.initials` — a tile draws one thing. `name` is one of the title icons, `country` a two-letter ISO code, `initials` at most 3 characters.
- Squeezing two facts into one cell's `text` (`"Toby Belhome · toby.belhome@example.com"`) — put the second in `subtitle`, drawn as a muted line under the text.
- Colouring a status column with Solid badges — for a calm status pill set `badge.fill: "Dot"`: a softly tinted pill with a coloured dot (`color`) and its label in that colour, the way `Paid`, `Processing` and `Failed` read in a payments table.
- Listing people as text (`"Jessica, John +9"`) — send `avatars`: `{ "items": [{ "initials": "JC" }, { "imageUrl": "https://…" }], "more": 9 }` draws up to 4 overlapping round avatars and a "+9".
- Linking a row's actions from its `text` or a `link` column ("Edit", "Refund") — put them in one cell's `actions`, the same `{ "title", "type": "link", "url" }` list the widget's own menu takes, and the row ends in a ⋮ that opens them (at most 6, one cell per row).
- Returning `rows: []` when there is no data — `Rows` requires at least one row and an empty list is rejected. Return `200` with a single placeholder row saying so (e.g. `No customers yet`), padded with empty cells to match the column count.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
- Sending a raw count in `bar` — it is a percentage of the row's width (0–100), not the value itself. Scale each row against your largest one (`value / max * 100`) so the top row fills the row and the rest read relative to it.
- Setting `bar` on more than one cell in a row — the bar fills the whole row, so a row carries at most one. Put it on the cell holding the number it measures.
- Confusing `bar` with `progress` — `bar` is one quiet bar behind the whole row for ranking; `progress` is a visible bar inside its own cell (`{ "value": 86 }`, or `value` with `max`), drawn with its percentage, and a row may carry several. Colour it with `progress.color` (e.g. `Danger` for a project over budget); without one it takes the card's text colour.
- Sending a cell's readings as objects (`[{ "value": 320 }]`) or formatted strings — like a KPI's, `trend` (or `trend.values`) is a plain array of numbers, oldest first. Send 2 to 120 points; 7–30 reads best in a row.
