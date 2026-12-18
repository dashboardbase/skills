# Point details

> **Load this file when:** adding "point details" to a chart endpoint — the rows behind one reading (a day on a line, a bar, a slice) that open from the chart's tooltip — or working out why a point's details say the endpoint does not support them.

Hovering a chart shows a tooltip; clicking (or tapping) a reading pins it, and each series in the pinned tooltip opens **the rows behind that one reading**: the pages viewed on Nov 14, the orders in Tuesday's "Custom" bar, the customers in the "Enterprise" slice. Like [View data](data-view.md) it is filled by **the widget's own endpoint** — same URL, same authentication — with `view=point` and the reading attached. Nothing to register or configure.

**Point details is separate from View data.** An endpoint that answers `view=data` has not implemented points, and dashboardbase never assumes it has:

- the request carries `view=point`, a different value — an endpoint that branches on `view === 'data'` answers with its usual chart, which is reported as "not set up yet";
- the reading itself travels in plain keys (`label`, `series`, …) beside `page`, `pageSize` and `search`, so one table handler can serve both views. On a point request dashboardbase's own values replace any `label`, `index`, `series` or `seriesIndex` already in the datasource URL; View data and the board's own poll leave them as they are;
- the reply must say `"view": "point"` at the top level. A table without it — for example the View data table, from a handler that answers any `view` with it — is reported as "not set up yet" rather than shown as the rows behind one reading.

Gauge and World map have no point details; their ⋮ menu's View data covers them.

## The request

```
GET https://api.example.com/widgets/pageviews?dateRange=ThirtyDays&view=point&label=2026-11-14&index=6&series=Page%20Views&seriesIndex=0&page=1&pageSize=50&audience=member
```

| Parameter | Value |
|---|---|
| `view` | Always `point` on a point request. Branch on it at the top of the handler, apart from any `view=data` branch. |
| `label` | Always present. The reading's label **exactly as your response sent it** — see the table below. A set of plain `YYYY-MM-DD` dates is displayed shortened ("Nov 14") but sent back in full. At most 200 characters. |
| `index` | The 0-based position of that label in your response. Use it only if labels can repeat. |
| `series` | The dataset's `label`, when the viewer opened one series. Absent means every series at that label ("View all for Tue"). At most 200 characters. |
| `seriesIndex` | The 0-based position of that dataset. Present with `series`. |
| `page`, `pageSize`, `search`, `audience`, `dateRange`, `tab`, `filter[key]` | Exactly as on a [View data](data-view.md) request. `tab` names the open tab of a widget that sends `tabs`; `filter[key]` carries the viewer's [filter](filters.md) picks. |

What a reading is, per chart:

| Widget | `label` | `series` |
|---|---|---|
| LineChart, BarChart | The x label (`labels[i]`) | The dataset's `label` (a `style: "Comparison"` series is never offered) |
| Radar | The axis `label` (from `axes`) | The dataset's `label` |
| PieChart, DonutChart | The slice's label | The dataset's `label` |
| Funnel, Rings, Treemap | The stage, ring or tile label | Absent |
| Scatter | The point's own `label`, or `x, y` when it has none | The dataset's `label` |
| Sankey | The flow, `from → to` | Absent |

Every value is chosen by the viewer, who may be anyone holding a public share link: clamp `page` and `pageSize` as for View data, parse a date label strictly, and only ever pass `label`, `series` and `search` to a query as bound parameters.

## The response

A complete **Table** response — whatever type the widget itself is — with `"view": "point"` and `data.pagination`:

```json
{
  "view": "point",
  "data": {
    "columns": [
      { "text": "Page", "width": 60 },
      { "text": "Views", "width": 20 },
      { "text": "Visitors", "width": 20 }
    ],
    "rows": [
      [{ "text": "/pricing" }, { "text": "48" }, { "text": "41" }],
      [{ "text": "/docs/view-data" }, { "text": "27" }, { "text": "19" }]
    ],
    "pagination": { "page": 1, "pageSize": 50, "total": 14 }
  }
}
```

The table follows every rule of a [View data](data-view.md) table — cells, caps, `pagination`, a small list returned whole. In addition:

- `"view": "point"` is required. It is ignored on every other response, so it is safe to leave in a shared builder.
- A label with nothing behind it — or one you don't recognise — gets `rows: []`, never an error.
- `title` is optional; the modal already names the reading ("Nov 14 · Page Views").

## How to implement it

1. **Branch first.** `if (view === 'point') return pointDetails(query)` before the existing code. Keep `view=data` (if you have it) and the normal response untouched.
2. **Narrow the card's own rows.** Use the source, filters and `dateRange` window the chart aggregates, then the bucket `label` names and, when sent, the series `series` names — so the rows add up to the value the tooltip showed. A date bucket is usually the day (or week) the label stands for; a category is a `WHERE category = $1`.
3. **Search, sort, page** — as for View data.
4. **Respect `audience`** — as for View data: `public` rows are readable by anyone with the link; mask or drop personal data. Answer `view=point` only after the signature (or Endpoint Secret) check passes.
5. **Echo `"view": "point"`.**

## Verify

```bash
curl -sS -X POST https://api.dashboardbase.com/tools/v1/validate/widget-response \
  -H 'Content-Type: application/json' \
  -d '{"widgetType":"Table","response":<THE VIEW=POINT RESPONSE BODY>}'
```

Use a reading with rows behind it — the validator rejects an empty `rows`. Then call the endpoint without `view`, and with `view=data` if it has View data, to prove both are unchanged.

## Troubleshooting

| The point's details show | Cause |
|---|---|
| "not set up yet" | The `view=point` response had no `data.rows` array, or had no top-level `"view": "point"` — the handler never branched, it answered with its View data table, or a gateway/cache stripped the query string. |
| The same rows for every reading | `label` is ignored, or does not match: compare it with your own `labels` (full dates, not "Nov 14"). |
| No rows for a reading that has a value | The filter's bucket differs from the chart's — a time zone, or a week vs. day boundary. |
| An error | The endpoint failed or the table did not validate. Owners see the status and body under Details. |
