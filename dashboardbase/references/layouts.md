# Layouts

> **Load this file when:** placing widgets on the board — choosing a layout, sizing a widget, or fitting more widgets than a recipe has. A recipe used as written (`references/dashboard-recipes.md`) already carries its positions and needs nothing from here.

When you are **creating new widgets** (mapping State B or State C), don't invent `position` / `size` values — start from one of the known-good layouts below so the imported dashboard looks right immediately.

Grid constraints (every layout slot below satisfies them):

- The grid is **12 columns wide**. A widget's `size.w` must be **2–12** columns and `size.h` must be **1–8** rows.
- **2 columns is only for the compact single-value types** — KPI, Status, Clock and Countdown. Six of those fit across one row, which is how a payments-status or web-analytics strip is built. Every other type declares a higher minimum in the table below and looks squeezed under it.
- If a mapping omits `size`, the widget gets its type's default: **3×1** for compact single-value widgets (KPI-style), **6×4** for everything else (charts, tables).
- That fallback is deliberately coarse. Set `size` explicitly from the per-widget "Recommended widget sizes" table below, which is generated from the same values `GET /bff/v1/widget-types` publishes.
- A size outside 2–12 × 1–8, or one that puts `position.x + size.w` past column 12, is **rejected** by the validator and by the save itself. A size inside that range but below the widget type's own minimum is accepted with a **warning** — the dashboard imports, it just reads poorly.

How to use them:

1. List the widgets you're adding and note each one's slot role from the affinity table below (a single-number widget like KPI / Status is a `Kpi` slot; a hero chart like Line / Bar is `Primary`; supporting charts and tables like Table / Pie / Donut are `Secondary`).
2. Pick a layout from "Choosing a layout" below. Designing a whole dashboard for a known domain? `references/dashboard-recipes.md` has the widgets *and* the layout already worked out.
3. Assign each widget to a slot of its role that is at least its minimum size, and copy that slot's `position` and `size` straight into the mapping. A role alone is not enough — a GaugeChart is a `Kpi`-role widget but needs two rows, so it does not go in a one-row tile. A slot marked **too short for a chart or table** is exactly that, whatever the layout's description says: choose another layout, or use the *Store operations* recipe's grid for a chart with many supporting widgets.
4. Apply the "Composition rules" below so no slot is left empty. The user can drag things around afterward, but the dashboard should look finished before they touch it.

Worked examples:

- **LineChart + Table** → *Two Columns*: the line chart takes the `Primary` slot (`position {x:0,y:0}`, `size {w:8,h:6}`), the table the `Secondary` slot (`position {x:8,y:0}`, `size {w:4,h:6}`).
- **LineChart + Table + KPI** → *Spotlight*: the KPI drops into the small `Kpi` slot, the line chart into `Primary`, the table into `Secondary`.
- **3 KPIs + LineChart + DonutChart** → *Starter Kit* with the KPI row widened: three `w:4 h:1` tiles at `x:0 / 4 / 8` instead of four `w:3` slots with a hole at the end.
- **One widget on its own** → *Single Panel*: whatever its role, give it the whole board (`position {x:0,y:0}`, `size {w:12,h:6}`) rather than a default-sized tile — a lone `w:6 h:4` chart leaves three quarters of the screen empty.

## Choosing a layout

| The widgets you have | Layout |
| --- | --- |
| One widget | *Single Panel* |
| A main chart or table + one supporting widget | *Two Columns* |
| A main chart + one headline number + one supporting widget | *Spotlight* (*Reversed Spotlight* puts the chart on the right) |
| 2–4 headline numbers + a main chart + one supporting widget | *Starter Kit* — the default for a general dashboard (*Reversed Starter Kit* puts the chart on the right) |
| 2–4 headline numbers + a main chart, nothing else | *Starter Kit Single Column* |
| 2–4 headline numbers + three widgets of equal weight (a bar chart, a donut, a table) | *Starter Kit - Three Columns* |
| 5–6 compact tiles + a main chart — a wallboard | *Six Across* |
| 2–4 headline numbers + a short full-width strip above a wide panel | *Starter Kit - Two Rows* — its `Primary` slot is only 2 rows high, so it takes a ProgressList, Text or Image, never a chart |

## Composition rules

A layout is a starting point; these rules are what make the result look finished. Check every one before writing the file.

1. **Every row spans all 12 columns.** Never leave a slot empty — an unused slot is a hole in the dashboard. With fewer headline tiles than the layout has, widen the ones you have: three are `w:4` at `x:0 / 4 / 8`, two are `w:6` at `x:0 / 6`. A single headline number goes in *Spotlight* when there is also a supporting widget; otherwise fold it into the main chart's `header`, or give it a full-width `w:12 h:1` tile above the main panel.
2. **The board is 6 rows tall.** Six rows are exactly one screen on a desktop and on a TV, so a dashboard whose rows add up to 6 shows everything without scrolling. Every layout below adds up to 6; when you extend one, add whole rows rather than stretching one widget.
3. **Widgets side by side share a `y` and an `h`.** A row whose tiles end at different heights leaves a ragged edge. A stack counts as one tile when its heights add up: three `h:1` KPIs beside an `h:3` chart.
4. **Rows stack with no gaps and no overlaps.** Each row's `y` is the previous row's `y` + `h`.
5. **Respect each widget's minimum.** "Recommended widget sizes" below lists them. A chart needs at least 3 rows, a LineChart at least 6 columns, a GaugeChart 2 rows.
6. **Most important first.** The number the user cares about most goes top-left; the main chart sits left of its supporting widget. Phones stack the widgets in a single column, so this is also the order they are read in there.
7. **Headline numbers go in one strip, not scattered.** Up to four at `w:3`, five or six at `w:2` (KPI, Status, Clock and Countdown only). More than six is a second row — or numbers that belong in a chart's `headers`.


## What fits in a tile

Sizes are for a desktop screen; a taller window shows more. Content past the bottom edge scrolls or is faded, so send what fits and leave the rest to View data (`references/data-view.md`).

| Tile | Holds |
| --- | --- |
| KPI `w:3 h:1` | A subtitle of about 20 characters beside a badge and a sparkline or ring; about 35 without one. |
| KPI `w:2 h:1` | A subtitle of about 14 characters beside a badge, and no sparkline or ring. |
| Table `h:3` / `h:5` | About 3 / 7 rows with an icon tile or a second line; about 5 / 10 plain rows. |
| ProgressList `h:3` | About 6 rows; about 4 when they carry a `marker` with a label. |
| List `h:3` | About 5 rows with a subtitle. |
| ActivityFeed `h:3` | About 6 rows in view; it scrolls, so the last 20–30 events are fine. |
| Header strip on a `w:8` chart | 3–4 blocks, each subtitle about 22 characters. |

### Which widget fits which slot

| Slot role | Recommended widgets |
| --- | --- |
| `Kpi` | Clock, Countdown, GaugeChart, KPI, Rings, Status |
| `Primary` | ActivityFeed, BarChart, Breakdown, Cohort, ContributionsGrid, Funnel, Image, LineChart, List, ProgressList, Radar, Sankey, Scatter, Table, Text, Treemap, Uptime, WorldMap |
| `Secondary` | ActivityFeed, BarChart, Breakdown, Clock, ContributionsGrid, DonutChart, Funnel, GaugeChart, Image, List, PieChart, ProgressList, Radar, Rings, Table, Text, Treemap, Uptime, WorldMap |

### Recommended widget sizes

Below the minimum a widget stops reading properly — a line chart squeezed into a KPI
tile has no room for its axis. Prefer the default when nothing else dictates the size.

| Widget | Minimum | Default | Slot roles |
| --- | --- | --- | --- |
| ActivityFeed | `w:3 h:3` | `w:4 h:5` | Secondary, Primary |
| BarChart | `w:4 h:3` | `w:6 h:4` | Primary, Secondary |
| Breakdown | `w:3 h:3` | `w:4 h:5` | Secondary, Primary |
| Clock | `w:2 h:1` | `w:3 h:1` | Kpi, Secondary |
| Cohort | `w:6 h:4` | `w:8 h:5` | Primary |
| ContributionsGrid | `w:6 h:3` | `w:12 h:3` | Primary, Secondary |
| Countdown | `w:2 h:1` | `w:3 h:1` | Kpi |
| DonutChart | `w:4 h:3` | `w:4 h:5` | Secondary |
| Funnel | `w:4 h:3` | `w:6 h:4` | Primary, Secondary |
| GaugeChart | `w:3 h:2` | `w:4 h:3` | Kpi, Secondary |
| Image | `w:3 h:2` | `w:6 h:4` | Primary, Secondary |
| KPI | `w:2 h:1` | `w:3 h:1` | Kpi |
| LineChart | `w:6 h:3` | `w:8 h:5` | Primary |
| List | `w:3 h:2` | `w:4 h:4` | Secondary, Primary |
| PieChart | `w:4 h:3` | `w:4 h:5` | Secondary |
| ProgressList | `w:3 h:2` | `w:4 h:4` | Primary, Secondary |
| Radar | `w:4 h:4` | `w:5 h:5` | Primary, Secondary |
| Rings | `w:3 h:3` | `w:4 h:4` | Kpi, Secondary |
| Sankey | `w:6 h:4` | `w:8 h:5` | Primary |
| Scatter | `w:4 h:3` | `w:6 h:5` | Primary |
| Status | `w:2 h:1` | `w:3 h:1` | Kpi |
| Table | `w:4 h:3` | `w:6 h:4` | Primary, Secondary |
| Text | `w:3 h:2` | `w:4 h:3` | Primary, Secondary |
| Treemap | `w:4 h:3` | `w:6 h:4` | Primary, Secondary |
| Uptime | `w:4 h:3` | `w:8 h:4` | Primary, Secondary |
| WorldMap | `w:4 h:3` | `w:6 h:4` | Primary, Secondary |

### Layouts

#### Single Panel

One widget filling the entire board — nothing else on screen.

- `Primary` `w:12 h:6` at `x:0 y:0`

#### Starter Kit

A balanced dashboard with KPIs and charts to get you started.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:8 h:5` at `x:0 y:1`
- `Secondary` `w:4 h:5` at `x:8 y:1`

#### Reversed Starter Kit

A starter kit with the second row's column order reversed.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Secondary` `w:4 h:5` at `x:0 y:1`
- `Primary` `w:8 h:5` at `x:4 y:1`

#### Starter Kit Single Column

A starter kit with a single large column in the second row.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:12 h:5` at `x:0 y:1`

#### Six Across

Six compact tiles across the top with a single large panel below.

- `Kpi` `w:2 h:1` at `x:0 y:0`, `x:2 y:0`, `x:4 y:0`, `x:6 y:0`, `x:8 y:0`, `x:10 y:0`
- `Primary` `w:12 h:5` at `x:0 y:1`

#### Starter Kit - Two Rows

A starter kit with the second row split into two.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:12 h:2` at `x:0 y:1` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:12 h:3` at `x:0 y:3`

#### Starter Kit - Three Columns

A starter kit with three columns in the second row.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:4 h:5` at `x:0 y:1`
- `Secondary` `w:4 h:5` at `x:4 y:1`, `x:8 y:1`

#### Two Columns

Two full-height columns side by side, one wide and one narrow.

- `Primary` `w:8 h:6` at `x:0 y:0`
- `Secondary` `w:4 h:6` at `x:8 y:0`

#### Spotlight

A wide full-height panel beside a stacked pair in a narrow column.

- `Primary` `w:8 h:6` at `x:0 y:0`
- `Kpi` `w:4 h:1` at `x:8 y:0`
- `Secondary` `w:4 h:5` at `x:8 y:1`

#### Reversed Spotlight

A stacked pair in a narrow column beside a wide full-height panel.

- `Kpi` `w:4 h:1` at `x:0 y:0`
- `Secondary` `w:4 h:5` at `x:0 y:1`
- `Primary` `w:8 h:6` at `x:4 y:0`

#### Overview

Four KPIs, a wide chart beside a breakdown, then three cards — the classic analytics board.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:8 h:2` at `x:0 y:1` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:4 h:2` at `x:8 y:1` — **too short for a chart or table**: only Clock, GaugeChart, Image, List, ProgressList, Text
- `Secondary` `w:4 h:3` at `x:0 y:3`, `x:4 y:3`, `x:8 y:3`

#### Pair and Trio

Four KPIs, two charts side by side, then three cards below.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:6 h:2` at `x:0 y:1`, `x:6 y:1` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:4 h:3` at `x:0 y:3`, `x:4 y:3`, `x:8 y:3`

#### Wide Chart and Trio

Four KPIs, one full-width chart, then three cards below.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Primary` `w:12 h:2` at `x:0 y:1` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:4 h:3` at `x:0 y:3`, `x:4 y:3`, `x:8 y:3`

#### Storage

Four KPIs over a full-width strip, two charts, then a wide list beside a breakdown.

- `Kpi` `w:3 h:1` at `x:0 y:0`, `x:3 y:0`, `x:6 y:0`, `x:9 y:0`
- `Kpi` `w:12 h:1` at `x:0 y:1`
- `Primary` `w:6 h:2` at `x:0 y:2` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:6 h:2` at `x:6 y:2` — **too short for a chart or table**: only Clock, GaugeChart, Image, List, ProgressList, Text
- `Primary` `w:8 h:2` at `x:0 y:4` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:4 h:2` at `x:8 y:4` — **too short for a chart or table**: only Clock, GaugeChart, Image, List, ProgressList, Text

#### Hero and KPI Grid

A headline chart beside a 2×2 grid of KPIs, then a breakdown beside a wide chart.

- `Primary` `w:6 h:2` at `x:0 y:0` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Kpi` `w:3 h:1` at `x:6 y:0`, `x:9 y:0`, `x:6 y:1`, `x:9 y:1`
- `Secondary` `w:4 h:4` at `x:0 y:2`
- `Primary` `w:8 h:4` at `x:4 y:2`

#### Mosaic

Three rows of cards whose wide and narrow columns alternate — no KPI row.

- `Secondary` `w:4 h:2` at `x:0 y:0`, `x:4 y:0`, `x:8 y:0`, `x:0 y:2`, `x:8 y:4` — **too short for a chart or table**: only Clock, GaugeChart, Image, List, ProgressList, Text
- `Primary` `w:8 h:2` at `x:4 y:2`, `x:0 y:4` — **too short for a chart or table**: only Image, List, ProgressList, Text

#### Sidebar

Two KPIs over a wide list, with a tall card running down the right.

- `Kpi` `w:4 h:1` at `x:0 y:0`, `x:4 y:0`
- `Primary` `w:8 h:5` at `x:0 y:1`
- `Secondary` `w:4 h:6` at `x:8 y:0`

#### Strip, Chart and Table

A full-width stat strip, a chart under it, then a full-width list — a page about one thing.

- `Kpi` `w:12 h:1` at `x:0 y:0`
- `Primary` `w:12 h:2` at `x:0 y:1` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:12 h:3` at `x:0 y:3`

#### Trio, Chart and Table

Three KPIs across the top, a wide chart beside a narrow one, then a table beside a feed.

- `Kpi` `w:4 h:1` at `x:0 y:0`, `x:4 y:0`, `x:8 y:0`
- `Primary` `w:8 h:2` at `x:0 y:1` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Secondary` `w:4 h:2` at `x:8 y:1` — **too short for a chart or table**: only Clock, GaugeChart, Image, List, ProgressList, Text
- `Secondary` `w:8 h:3` at `x:0 y:3`
- `Secondary` `w:4 h:3` at `x:8 y:3`

#### KPI Rail

A wide chart with three KPIs stacked beside it, then a table beside a feed.

- `Primary` `w:8 h:3` at `x:0 y:0`
- `Kpi` `w:4 h:1` at `x:8 y:0`, `x:8 y:1`, `x:8 y:2`
- `Secondary` `w:8 h:3` at `x:0 y:3`
- `Secondary` `w:4 h:3` at `x:8 y:3`

#### Trio and Rail

A stat strip, a wide chart and two cards under it, with a tall list running down the right.

- `Kpi` `w:8 h:1` at `x:0 y:0`
- `Primary` `w:8 h:3` at `x:0 y:1`
- `Secondary` `w:4 h:2` at `x:0 y:4`, `x:4 y:4` — **too short for a chart or table**: only Clock, GaugeChart, Image, List, ProgressList, Text
- `Secondary` `w:4 h:6` at `x:8 y:0`

#### Hero and Rail

A hero chart, a stat strip and a second chart down the left, with two cards stacked on the right.

- `Primary` `w:8 h:2` at `x:0 y:0` — **too short for a chart or table**: only Image, List, ProgressList, Text
- `Kpi` `w:8 h:1` at `x:0 y:2`
- `Primary` `w:8 h:3` at `x:0 y:3`
- `Secondary` `w:4 h:3` at `x:8 y:0`, `x:8 y:3`

## When no layout fits

Count the widgets first. Up to nine fit on one screen, so look for a fitting grid before adding rows:

- **A chart, up to three headline numbers and three or four supporting widgets** → the *Store operations* grid in `references/dashboard-recipes.md`: KPIs stacked at the left of the chart, two bands of three rows, nothing below the fold.
- **Four headline numbers and three supporting widgets, no main chart** → *Starter Kit - Three Columns*.

Only when the board has to be longer than one screen, extend the closest layout — keep the existing slots as-is and add rows below them. Tell the user it will scroll.

Before extending the grid, check that the extra widgets really are extra *widgets*. Several numbers that come from one endpoint and describe one dataset belong in that widget's `headers` strip (up to 6 blocks including `header`), which costs no slots at all — see `SKILL.md` → "Make it look good". Extend the layout only for widgets that genuinely have their own data.

- **More than four KPI-role widgets that each have their own endpoint** → repeat the KPI row: four more `w:3 h:1` slots at `x:0 / 3 / 6 / 9` on the next row, shifting every later row's `y` down by 1.
- **Five or six such KPI-role widgets that belong on one row** → use six `w:2 h:1` slots at `x:0 / 2 / 4 / 6 / 8 / 10` (the *Six Across* layout). Compact types only — a Gauge or Table at `w:2` is below its minimum.
- **A GaugeChart among the headline numbers** → it needs 2 rows, so it cannot sit in a one-row strip. Give it a `Secondary` slot, or make the whole top row `h:2` or `h:3` and fill it with gauges (`w:3` or `w:4` each).
- **More than one Primary-role widget** → give each extra one its own full-width row (`w:12 h:5`), or pair two side by side as `w:6 h:5`.
- **More Secondary-role widgets than slots** → tile the extras in rows of three `w:4 h:5` or two `w:6 h:5` below the layout.

Rules that keep an extended layout valid: each added row starts at `y` = the previous row's `y` + its `h` (so nothing overlaps), each row's widths sum to 12 columns, and every slot stays inside the size constraints listed above. Tell the user which layout you extended and how, so they can rearrange in dashboardbase if they prefer.
