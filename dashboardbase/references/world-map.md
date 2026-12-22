# WorldMap widget

> **Load this file when:** building a world map / pins on a map / where offices, customers, servers or orders are / locations or countries around the world.

## Purpose

Render places as pins on a dotted world map — or colour whole countries in (`areas`) with a list of them under the map, for a share of the world by country — offices, data centres, customers, live orders — each with a name and a line of detail in its tooltip. Pins take the card's ink; colour one to call it out (a region down, the office with the most free desks) and set `pulse` to make it breathe. Tooltips take turns on their own, one pin at a time, so a wall screen tells the story without anyone hovering.

In a setup file, this widget's `type` is `map` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/world-map.json` for use with a JSON Schema validator:

```json
{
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
    "pins": {
      "maxItems": 50,
      "type": ["array", "null"],
      "items": {
        "required": ["label"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 40, "minLength": 1, "type": "string" },
          "lat": { "type": ["number", "null"], "format": "double" },
          "lng": { "type": ["number", "null"], "format": "double" },
          "subtitle": { "maxLength": 60, "type": ["string", "null"] },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          },
          "pulse": { "type": ["boolean", "null"] },
          "country": { "maxLength": 60, "type": ["string", "null"] }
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
    },
    "autoplay": { "title": "Cycle tooltips", "type": ["boolean", "null"], "default": true },
    "region": {
      "enum": ["World", "Europe", "NorthAmerica", "SouthAmerica", "Americas", "Africa", "MiddleEast", "Asia", "Oceania", null],
      "type": ["string", "null"],
      "title": "Region",
      "default": "World"
    },
    "areas": {
      "maxItems": 8,
      "type": ["array", "null"],
      "items": {
        "required": ["countries", "label"],
        "type": "object",
        "properties": {
          "label": { "maxLength": 40, "minLength": 1, "type": "string" },
          "countries": { "minItems": 1, "type": "array", "items": { "type": "string" } },
          "value": { "maxLength": 20, "type": ["string", "null"] },
          "color": {
            "enum": ["Success", "Warning", "Danger", "Blue", "Green", "Red", "Yellow", "Orange", "Light", "Dark", "Gray", "Gray1", "Gray3", "Gray4", null],
            "type": ["string", "null"]
          },
          "bar": { "maximum": 100, "minimum": 0, "type": ["number", "null"], "format": "double" }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Desks free today",
  "actions": [{ "title": "Book a desk", "type": "link", "url": "https://example.com/desks" }],
  "data": {
    "header": { "title": "64", "subtitle": "Desks free across 8 offices" },
    "pins": [
      { "label": "Lisbon", "lat": 38.72, "lng": -9.14, "subtitle": "18 desks free today", "pulse": true },
      { "label": "New York", "lat": 40.71, "lng": -74.01, "subtitle": "6 desks free today" },
      { "label": "Mexico City", "lat": 19.43, "lng": -99.13, "subtitle": "9 desks free today" },
      { "label": "Bogotá", "lat": 4.71, "lng": -74.07, "subtitle": "4 desks free today" },
      { "label": "Berlin", "lat": 52.52, "lng": 13.4, "subtitle": "12 desks free today" },
      { "label": "Cape Town", "lat": -33.92, "lng": 18.42, "subtitle": "7 desks free today" },
      { "label": "Mumbai", "lat": 19.08, "lng": 72.88, "subtitle": "5 desks free today" },
      { "label": "Tokyo", "lat": 35.68, "lng": 139.69, "subtitle": "3 desks free today" }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/world-map'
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

Send one pin per place. Place it by `country` — an ISO code (`PT`, `PRT`) or its English name (`Portugal`) — or by `lat`/`lng` in decimal degrees for a city or a site:

```json
{
  "pins": [
    { "label": "Lisbon", "lat": 38.72, "lng": -9.14, "subtitle": "18 desks free today", "pulse": true },
    { "label": "Germany", "country": "DE", "subtitle": "480 signups" },
    { "label": "Japan", "country": "Japan", "subtitle": "260 signups" }
  ]
}
```

A `country` pin sits inside that country, near its middle; `lat`/`lng` win when both are sent. `lat` runs from -90 (south) to 90 (north) and `lng` from -180 (west) to 180 (east). The map shows 83°N to 56°S, so a pin in Antarctica or the high Arctic sits on the edge. `subtitle` is the tooltip's second line — the number that place is pinned for. `autoplay: false` keeps tooltips to hover only.

When every place is on one continent, set `region` so the map frames that part of the world alone and fills the card — the whole world is twice as wide as it is tall and leaves the card's top and bottom empty:

```json
{
  "region": "Europe",
  "pins": [
    { "label": "Copenhagen", "lat": 55.68, "lng": 12.57, "subtitle": "8 people · HQ" },
    { "label": "Lisbon", "lat": 38.72, "lng": -9.14, "subtitle": "3 people" }
  ]
}
```

`region` frames one part of the world: `Europe` (72°N–34°N, 25°W–45°E — Iceland to the Caspian), `NorthAmerica` (75°N–7°N, 170°W–50°W — Alaska to Panama), `SouthAmerica` (13°N–56°S, 92°W–30°W), `Americas` (both, 75°N–56°S, 170°W–30°W), `Africa` (38°N–36°S, 20°W–55°E), `MiddleEast` (43°N–11°N, 25°E–65°E — Egypt and Turkey to Iran), `Asia` (56°N–11°S, 60°E–150°E — India to Japan and Indonesia) and `Oceania` (0°–48°S, 110°E–180°). `World` (the default) is the whole map. The map does not pan or zoom; `region` is the view.

**Colour countries in** with `areas` — a share of the world by country, such as a fund's holdings, revenue by market or the countries a team covers. Each area is a `label`, the `countries` it covers (ISO codes or English names; a group such as the eurozone is one area with many), an optional `value` and an optional `color`. The map colours each area's land and lists the areas under it, one row each with a colour dot, the label and the value, in the order sent — send the largest first. Without `color` the areas take the card's neutral ramp, brightest first. `pins` is optional when `areas` is sent, and the two can be combined. Set `bar` (0–100) on each area to fill its row's background from the left, the way a table row's bar does — the area's share of the whole (`72.65` for 72.65%), or its size against the largest area (`value / max * 100`) when the values are not shares.

```json
{
  "areas": [
    { "label": "United States", "countries": ["US"], "value": "72.65%", "bar": 72.65 },
    { "label": "Eurozone", "countries": ["DE", "FR", "NL", "IT", "ES"], "value": "7.84%", "bar": 7.84 },
    { "label": "Japan", "countries": ["JP"], "value": "5.61%", "bar": 5.61 }
  ]
}
```



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Cloud regions and their health

Where a service runs, with the one region in trouble coloured and pulsing so it reads from across the room.

```json
{
  "title": "Regions",
  "actions": [{ "title": "Open status page", "type": "link", "url": "https://example.com/status" }],
  "data": {
    "header": { "title": "7 of 8", "subtitle": "Regions healthy" },
    "pins": [
      { "label": "us-east-1 · Virginia", "lat": 38.95, "lng": -77.45, "subtitle": "Healthy · 42 ms" },
      { "label": "us-west-2 · Oregon", "lat": 45.6, "lng": -121.18, "subtitle": "Healthy · 51 ms" },
      { "label": "sa-east-1 · São Paulo", "lat": -23.55, "lng": -46.63, "subtitle": "Healthy · 88 ms" },
      { "label": "eu-west-1 · Dublin", "lat": 53.35, "lng": -6.26, "subtitle": "Healthy · 38 ms" },
      {
        "label": "eu-central-1 · Frankfurt",
        "lat": 50.11,
        "lng": 8.68,
        "subtitle": "Degraded · 380 ms",
        "color": "Warning",
        "pulse": true
      },
      { "label": "ap-south-1 · Mumbai", "lat": 19.08, "lng": 72.88, "subtitle": "Healthy · 64 ms" },
      { "label": "ap-southeast-1 · Singapore", "lat": 1.35, "lng": 103.82, "subtitle": "Healthy · 57 ms" },
      { "label": "ap-northeast-1 · Tokyo", "lat": 35.68, "lng": 139.69, "subtitle": "Healthy · 49 ms" }
    ]
  }
}
```

### Orders by city in the last hour

Where orders are coming from right now, with the city of the newest order pulsing.

```json
{
  "title": "Orders, last hour",
  "actions": [{ "title": "Open orders", "type": "link", "url": "https://example.com/orders" }],
  "data": {
    "header": { "title": "312", "subtitle": "Orders in the last hour" },
    "pins": [
      { "label": "London", "lat": 51.51, "lng": -0.13, "subtitle": "64 orders" },
      { "label": "New York", "lat": 40.71, "lng": -74.01, "subtitle": "58 orders" },
      { "label": "Toronto", "lat": 43.65, "lng": -79.38, "subtitle": "31 orders" },
      {
        "label": "Sydney",
        "lat": -33.87,
        "lng": 151.21,
        "subtitle": "42 orders · newest 1 min ago",
        "color": "Success",
        "pulse": true
      },
      { "label": "Berlin", "lat": 52.52, "lng": 13.4, "subtitle": "37 orders" },
      { "label": "Paris", "lat": 48.86, "lng": 2.35, "subtitle": "33 orders" },
      { "label": "São Paulo", "lat": -23.55, "lng": -46.63, "subtitle": "26 orders" },
      { "label": "Singapore", "lat": 1.35, "lng": 103.82, "subtitle": "21 orders" }
    ]
  }
}
```

### Enterprise accounts, hover only

Customers placed where they are, read on hover rather than cycling — for a board people sit in front of.

```json
{
  "title": "Enterprise accounts",
  "actions": [{ "title": "Open accounts", "type": "link", "url": "https://example.com/accounts" }],
  "data": {
    "header": { "title": "$642k", "subtitle": "ARR across 9 accounts" },
    "pins": [
      { "label": "Acme · San Francisco", "lat": 37.77, "lng": -122.42, "subtitle": "$120k ARR" },
      { "label": "Globex · Chicago", "lat": 41.88, "lng": -87.63, "subtitle": "$84k ARR" },
      { "label": "Initech · Austin", "lat": 30.27, "lng": -97.74, "subtitle": "$46k ARR" },
      { "label": "Umbrella · London", "lat": 51.51, "lng": -0.13, "subtitle": "$98k ARR" },
      { "label": "Hooli · Amsterdam", "lat": 52.37, "lng": 4.9, "subtitle": "$52k ARR" },
      { "label": "Stark · Stockholm", "lat": 59.33, "lng": 18.07, "subtitle": "$61k ARR" },
      { "label": "Wayne · Sydney", "lat": -33.87, "lng": 151.21, "subtitle": "$73k ARR" },
      { "label": "Soylent · Tokyo", "lat": 35.68, "lng": 139.69, "subtitle": "$58k ARR" },
      { "label": "Cyberdyne · Seoul", "lat": 37.57, "lng": 126.98, "subtitle": "$50k ARR" }
    ],
    "autoplay": false
  }
}
```

### Store orders across North America

Places spread over one continent — stores, warehouses, field teams — framed to it so the cities sit apart instead of in one cluster.

```json
{
  "title": "Store orders today",
  "actions": [{ "title": "Open stores", "type": "link", "url": "https://example.com/stores" }],
  "data": {
    "header": { "title": "196", "subtitle": "Orders today across 7 stores" },
    "pins": [
      { "label": "New York", "lat": 40.71, "lng": -74.01, "subtitle": "42 orders", "color": "Success", "pulse": true },
      { "label": "Los Angeles", "lat": 34.05, "lng": -118.24, "subtitle": "35 orders" },
      { "label": "Chicago", "lat": 41.88, "lng": -87.63, "subtitle": "28 orders" },
      { "label": "Toronto", "lat": 43.65, "lng": -79.38, "subtitle": "31 orders" },
      { "label": "Vancouver", "lat": 49.28, "lng": -123.12, "subtitle": "19 orders" },
      { "label": "Mexico City", "lat": 19.43, "lng": -99.13, "subtitle": "24 orders" },
      { "label": "Miami", "lat": 25.76, "lng": -80.19, "subtitle": "17 orders" }
    ],
    "region": "NorthAmerica"
  }
}
```

### Cloud regions in Asia

Where a service runs inside one region of the world, with the region in trouble coloured and pulsing.

```json
{
  "title": "Asia regions",
  "actions": [{ "title": "Open status page", "type": "link", "url": "https://example.com/status" }],
  "data": {
    "header": { "title": "5 of 6", "subtitle": "Regions healthy" },
    "pins": [
      { "label": "ap-south-1 · Mumbai", "lat": 19.08, "lng": 72.88, "subtitle": "Healthy · 64 ms" },
      { "label": "ap-southeast-1 · Singapore", "lat": 1.35, "lng": 103.82, "subtitle": "Healthy · 57 ms" },
      { "label": "ap-southeast-3 · Jakarta", "lat": -6.21, "lng": 106.85, "subtitle": "Healthy · 71 ms" },
      {
        "label": "ap-east-1 · Hong Kong",
        "lat": 22.32,
        "lng": 114.17,
        "subtitle": "Degraded · 410 ms",
        "color": "Warning",
        "pulse": true
      },
      { "label": "ap-northeast-2 · Seoul", "lat": 37.57, "lng": 126.98, "subtitle": "Healthy · 52 ms" },
      { "label": "ap-northeast-1 · Tokyo", "lat": 35.68, "lng": 139.69, "subtitle": "Healthy · 49 ms" }
    ],
    "region": "Asia"
  }
}
```

### Allocation by country

A share of the whole per country or group of countries — a fund's holdings, revenue by market — coloured in on the map with a list of the shares under it, each row's background filled to its share.

```json
{
  "title": "Country allocation",
  "actions": [{ "title": "Open holdings", "type": "link", "url": "https://example.com/holdings" }],
  "data": {
    "areas": [
      { "label": "United States", "countries": ["US"], "value": "72.65%", "bar": 72.65 },
      {
        "label": "Eurozone",
        "countries": ["DE", "FR", "NL", "IT", "ES", "BE", "FI", "IE", "AT", "PT"],
        "value": "7.84%",
        "bar": 7.84
      },
      { "label": "Japan", "countries": ["JP"], "value": "5.61%", "bar": 5.61 },
      { "label": "Europe excl. eurozone", "countries": ["CH", "SE", "DK", "NO"], "value": "4.12%", "bar": 4.12 },
      { "label": "United Kingdom", "countries": ["GB"], "value": "3.47%", "bar": 3.47 }
    ]
  }
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response. Leave its `$type` keys and `null` members out of your own.


With icons or colour — only when the user asks for that look (`references/custom-styling.md`):

- `map-by-country` — **Signups by country.** A number per country, placed by its ISO code — no coordinates to look up.
- `map-europe` — **Offices across Europe.** Every place on one continent, framed to that region so the map fills the card rather than leaving it a thin strip.
- `map-color` — **World map on a coloured card.** Where a team is, on the brand colour so it reads as the headline card.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Validate the full response body with the `validate_widget_response` tool, or the public validator in `SKILL.md` → step 6. Enum values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending an empty `areas` or `pins` when there is nothing to show — the map needs at least one. Send one muted area for the home market with `value: "0"`.
- Swapping `lat` and `lng` — Lisbon is `lat: 38.72, lng: -9.14`. A swapped pin lands in the ocean or off the map.
- Sending a city in `country` — `country` takes a country (`FR`, `France`), not a city. Send a city's `lat`/`lng`.
- Sending neither `lat`/`lng` nor `country` — a pin needs one or the other to be placed.
- Pulsing every pin — a pulse is a call-out. Pulse the one or two places the card is about.
- Using a map for a ranking — if the question is "which city has the most", that is a BarChart with `indexAxis: y`. Pin the places when where they are matters.
- Sending hundreds of pins — past about 50 they cover the map. Group nearby places into one pin per city or region.
- Pinning a place outside the `region` — a pin outside the region is not drawn. Leave `region` off (the whole world) when the places span continents.
- Leaving `region` off when every place is on one continent — the whole world is a thin strip on most cards. Set `region` to that continent so the map fills the card.
- Drawing a share by country as pins — when the question is how much of the whole each country holds, colour them in with `areas` (one area per country or group of countries, with its `value`) so the map and its list read together.
- Sending a percentage string or a raw count in an area's `bar` — it is a number from 0 to 100, the share of the row it fills. Keep the formatted figure in `value`.
- Sending a country in more than one area, or more than 8 areas — an area is one colour and one row under the map; group the long tail into one area ("Rest of world") or leave it off.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
