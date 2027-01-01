# Gotchas

> **Load this file when:** your endpoint returns `200 OK` but the widget shows an error, renders incorrectly, or behaves unexpectedly.

These are the environment-specific facts that defy reasonable assumptions — the things that will trip up a developer if they don't know to look for them.

## 1. Enum values are case-sensitive

`"color": "success"` is **invalid**. The only accepted spelling is `"Success"`. Same applies to every enum: `Align`, `Size`, `Icon`, `Fill`, `WidgetActionType`, `WidgetStatusIndicator`. See SKILL.md for the authoritative tables.

## 2. `additionalProperties: false` — extra fields cause silent render failures

Each widget schema has `additionalProperties: false` — it applies to the `data` payload. If `data` contains a key not in the schema (a typo, an extra debug field, a wrapper from your serialiser), dashboardbase rejects the response. Strip unknown fields before responding. At the envelope level the allowed fields are exactly `title`, `icon`, `hint`, `color`, `actions`, `data`, `tabs`, `filters`, `filtered`, and `alert`, and inside a tab only `id`, `label` and `data` (see the response-envelope section in `SKILL.md`).

Common offenders:
- `_id`, `__v` from MongoDB
- `created_at`, `updated_at` audit fields
- Wrapper objects from REST framework conventions (e.g. `{ "data": { ... }, "meta": { ... } }` when only `data` is expected)

## 3. `null` is not the same as omitted

Most optional fields should be **omitted**, not set to `null`. Returning `"color": null` may render differently from omitting `color`. When in doubt, omit.

The exception is fields whose schema `type` includes `"null"` — those tolerate it.

## 4. Chart labels are dates or short words, not timestamps

In a chart's `labels`, send the day (`"2026-05-19"`) or a short pre-formatted string (`"Mon"`, `"May 19"`, `"14:00"`). Never a full timestamp (`"2026-05-19T12:00:00Z"`) or JavaScript's `Date.toString()` output — neither fits under an axis. Plain dates are drawn as `May 19`, but with the year on every label (`Dec 19, 2026`) when the series crosses New Year; send your own short text (`"Dec 19"`) if you don't want it. Fields that are a moment in time, such as an ActivityFeed item's `time`, do take a full ISO-8601 timestamp.

## 5. Action URLs must be absolute HTTPS

```json
{ "actions": [{ "title": "Open", "type": "link", "url": "https://example.com" }] }
```

Relative URLs (`/details`) and `http://` URLs are rejected. Always use a fully-qualified `https://` URL.

## 6. `datasets` is always an array

Even a single-series chart uses `"datasets": [{ ... }]`, not `"datasets": { ... }`. Multi-series means multiple entries in the array.

## 7. Pie/Donut `color` is a list

For PieChart and DonutChart datasets, `color` is `List<WidgetDataColor>` (one per slice), **not** a single value. For Bar/Line, `color` on the dataset is a single value (the whole series).

## 8. Empty arrays are different from missing arrays

For `Table`, `"rows": []` is a validation error (must contain at least one row, and every row must contain at least one cell). For charts, an empty `"datasets": []` is likewise rejected. A dataset whose `data` is `[]` passes validation but draws an empty series.

**`204 No Content` is not an escape hatch.** It is tempting to answer "nothing to show" with an empty
response, but dashboardbase parses the body of every 2xx, and a 204 has no body to parse — the widget
lands in an error state, not an empty one. There is no "empty" outcome in the contract. Always answer
with `200` and a valid payload that *says* there is nothing:

- **A chart bucketed over a date range** (LineChart / BarChart over days, weeks or months, ContributionsGrid) — emit **every** bucket in the requested window with `{ "value": 0 }`, including when every bucket is zero. A Cohort is the same per row: one value for every period the cohort has finished, `0` where nobody was active — a missing period shifts every later column. A flat zero line is the honest answer and reads as intentional; a blank widget reads as broken. Set `header.title` to `"0"` so the tile still says something.
- **A gauge** — send `value: 0` against the real `maxValue`. Do not signal emptiness with `maxValue: 0`; that is rejected.
- **A Table with no rows** — send one placeholder row whose first cell carries the message (e.g. `"No customers yet"`), padded with `{ "text": "" }` cells so the row matches the header count.
- **A WorldMap with nothing to place** — an empty `areas` or `pins` is rejected. Send one muted area for the home market with `value: "0"` (`{ "label": "No orders yet", "countries": ["DK"], "value": "0", "color": "Gray" }`).
- **A List or ProgressList with nothing in it** — `items` needs at least one entry (an ActivityFeed may send `[]`). Send one that says so (`"No orders yet today"`, `"Nothing is low on stock"`).
- **A Pie/Donut with no categories** — send a single slice labelled `"No data"` with value `0`. There is no honest way to draw a share-of-total of nothing, so draw the absence instead.

## 9. Non-finite numbers fail JSON

`Infinity`, `-Infinity`, and `NaN` are not valid JSON. Convert these to numbers (e.g. `0` for `NaN`, your domain's maximum for `Infinity`) before serialising.

## 10. Oversized payloads

A response body over **10 MB** is dropped and the widget errors — that is a hard cap on the client that
fetches your endpoint. Nothing near that is normal for a widget: keep responses to a few KB. A Table
with hundreds of rows or a chart with thousands of buckets is a design problem long before it is a size
problem — the tile cannot show them, and it never asks for a second page. Aggregate upstream and return
the top N; a Table's full list is paged in View data instead (`references/data-view.md`).

## 11. Auth middleware that redirects (`302`)

If your auth layer redirects unauthenticated requests to a login page, dashboardbase does not follow the redirect — the widget shows an opaque error. Return `401` directly with a JSON body. This applies to every redirect, not just auth: a `301` from a trailing-slash normaliser or an HTTP→HTTPS hop errors the widget just the same. Configure the widget with the URL that actually serves the data.

## 12. Non-deterministic sort order causes flicker

If `rows` in a Table change order between polls (because your query sorts by `created_at` and two rows share a timestamp), the table flickers as dashboardbase re-renders. Sort by a stable, unique field.

## 13. Ignoring the `dateRange` query parameter

When a dashboard has a date selector, dashboardbase appends `?dateRange=<value>` to every poll, where `<value>` is one of `Today`, `SevenDays`, `ThirtyDays`, `SixtyDays`, or `NinetyDays`. If your endpoint ignores it, the widget never responds to the user's date selection — the data looks frozen. Read the parameter and map it to a time window (see `references/hosting-and-http.md`). Also make sure your **cache key includes `dateRange`** — otherwise `Today` and `NinetyDays` collide and you serve the wrong data.

## 14. Handling `dateRange` correctly, but not showing it

Even when your endpoint filters by `dateRange` correctly, nothing on the widget tells the viewer which window they're looking at — it can look like the selector was ignored even when it wasn't. Echo the active window in `header.subtitle` (e.g. `"Last 7 days"`), and remember the subtitle is plain text: colored accents belong on `header.badge`, not in the subtitle string.

## 15. A shared endpoint returning the wrong widget's shape

When one endpoint serves several widgets via `?widget=<slug>`, a widget that renders as an error (or as another widget's data) usually means the handler branched on the wrong thing. Check that it reads `widget` — not `dateRange` — to pick the payload, that every slug in the setup file has a matching case, and that an unknown slug returns `400` rather than `200` with an empty body, which renders as a blank widget and hides the typo. `additionalProperties: false` still applies per branch: validate each one separately — one `validate_widget_response` call per branch if that tool is available, otherwise one call to the public validator. See `references/endpoint-layout.md`.

## 16. The chart is correct but the widget looks broken

A time-series widget that returns valid, accurate data can still render as an empty box with no
context. Three independent omissions compound into it, and all three are worth fixing together:

- **No `header`.** The widget has no headline and no context line, so there is nothing to read when the
  plot itself is flat. LineChart and BarChart should always carry one — see "Make it look good" in
  `SKILL.md`. (On non-plotting widgets the header stays optional.)
- **A series that is entirely zeros.** This is usually correct (nothing happened in the window) but the
  line sits on the baseline and is easy to miss. Keep returning the zero-filled series — it is the
  honest answer — and let the `header` carry the meaning: `title` = `"0"`, `subtitle` = the window.
  Do not switch to `204` — it errors the widget; see gotcha 8.
- **No readable axis.** `ticksX: false`, or labels sent as full timestamps, leaves a trend with no dates
  under it. Keep `ticksX` on (the default) and send short labels — `"Sep 9"`, not
  `"2026-09-09T00:00:00Z"`. The labels stay level and thin themselves to fit a long series.

A widget with a header reading "0" over "Last 30 days" and a dated axis says "nothing happened,
and we know it". The same endpoint without those three says "this is broken".
