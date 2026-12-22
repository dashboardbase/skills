# Custom styling

> **Load this file when:** the user has asked for colour, title icons, an (i) explanation on a card, a highlighted card, or any look other than the default. Do not load it to decide how a new board should look — that is `SKILL.md` → "Make it look good".

Everything here is opt-in. Apply it to the widgets the user named, and leave the rest of the board in the default look.

## Title icon

`"icon": "Cart"` on the envelope draws a small monochrome icon tile before the title, on every widget type. One of `Analytics`, `Bag`, `BarChart`, `Briefcase`, `Bug`, `Calendar`, `Card`, `Cart`, `Cash`, `Chat`, `CheckCircle`, `Cloud`, `Code`, `Cube`, `Desktop`, `Download`, `Eye`, `Flash`, `Gift`, `Globe`, `Heart`, `Home`, `Location`, `Mail`, `Megaphone`, `Notifications`, `People`, `Person`, `PersonAdd`, `Phone`, `PieChart`, `Pulse`, `Receipt`, `Rocket`, `Server`, `Shield`, `Speedometer`, `Star`, `Ticket`, `Time`, `TrendingDown`, `TrendingUp`, `Trophy`, `Wallet`, or `Warning`. An unknown name is ignored rather than failing the widget. Give a whole row of tiles icons or none.

## An (i) that explains the number

`"hint": "Orders paid in the selected period, refunds excluded."` on the envelope puts an (i) after the title; tapping it shows the text. One or two sentences on what the number means and how it is calculated. Truncated beyond 280 characters.

## A coloured card

`"color": "Contrast"` on the envelope fills the whole card in one of `Success`, `Warning`, `Danger`, `Blue`, `Green`, `Red`, `Yellow`, `Orange`, `Light`, `Dark`, `Gray`, `Gray1`, `Gray3`, `Gray4`, or `Contrast`.

- `Contrast` always stands out from the board it is on (white on a dark board, near-black on a light one, milk or smoked glass on Glass), so it survives a change of Scene. It is a card colour only. `Light` is a white card, `Dark` a near-black one; the others are the workspace's own brand colours.
- For a card that glows, send an object: `{ "name": "Blue", "style": "Gradient" }`. `style` is one of `Solid` or `Gradient`; `Solid` is the default.
- The content is re-inked to stay readable on the card, so the payload needs no other change. An unknown name or style falls back to the normal card.
- One or two coloured cards per board, usually a KPI in the top row; colouring every card cancels it out. Keep `Success` / `Warning` / `Danger` for a card whose *state* is the message, and change it with the data.

## Colour in charts

- Give each series its own `color` on the dataset: `Success`, `Warning`, `Danger`, `Blue`, `Green`, `Red`, `Yellow`, `Orange`, `Light`, `Dark`, `Gray`, `Gray1`, `Gray3`, or `Gray4`. A Pie or Donut takes a list, one per slice. A Breakdown takes `color` on an item, for its segment and its swatch.
- `Light`, `Gray1`, `Gray`, `Gray3`, `Gray4`, `Dark` are a neutral ramp from the card's ink to the card, for up to five parts in a chosen order without a hue.
- **Highlight one value:** colour a BarChart's dataset `Gray` and the last point `Light`. A dataset's `style` hatches its bars (`Striped`) or draws a dashed outline (`Outline`), and one value's `style` overrides it: striped past months, the current one `Solid` in `Light`, forecast months `Outline`.
- In a Table, `progress` (`{ "value": 86 }`) draws an inline bar with its percentage, and `bar` a quiet ranking bar behind the row.

## Other shapes beside a KPI

- `"trend": { "values": [...], "type": "Bars" }` draws small bars instead of a line; `"smooth": true` a curve; `"fill": false` a bare line. `color` recolours it.
- `"progress": { "value": 82, "shape": "Ring" }` draws a share as a ring in the trend's place, and `"shape": "Meter"` as a row of ticks — send a progress or a trend, not both.
- **One card with a strip of equal numbers**, instead of a row of tiles. Four to six numbers of the same weight (orders, sales, commission, refund rate) are one KPI with `header` + `headers` and `"strip": "Equal"` — every block the same size across the card, a hairline between each — not a row of separate tiles. Give each block a `label` (`"Orders"` above `"315"`), keep `subtitle` for the comparison (`"vs previous 30 days"`), and leave the widget's `title` out: the labels name the numbers. The default strip (`Headline`) is for a headline and its supporting figures above a chart.
