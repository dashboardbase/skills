# Changing an endpoint that is already live

> **Load this file when:** a widget endpoint already exists and is being polled, and the task is to change what it returns — add a header, a badge, an action link, a colour, another bar or line, another column, or an alert — or to change how it authenticates.

Building the first version of an endpoint and changing the tenth are different jobs. The endpoint is already wired to a widget someone is looking at, so the question is not "what shape should this be" but "what is the smallest change that gets the new thing on screen without breaking what is already there".

Nothing here replaces the per-widget references — every shape lives in `references/<widget>.md`. This file is the map from *what the user asked for* to *which part of the payload changes*, plus the two things you cannot see from the JSON: what is safe to change on a live endpoint, and when the setup file has to change too.

## 1. Orient before you edit

1. **Read `.dashboardbase/*.json` in the repo.** The setup file names each widget's `type` and the endpoint it is wired to — that is the fastest way to know which widget you are editing and which reference to load. It is also the file you may have to update in step 4.
2. **No setup file?** `curl` the live endpoint and match the shape of its `data` object against the widget references. The `data` keys are distinctive: `datasets` + `labels` is a chart, `rows` + `columns` is a Table, `value` + `max` is a Gauge.
3. **Load that widget's `references/<widget>.md`** and keep it open. Its "Resolved JSON schema" is the contract, and its "Variations" section usually already shows the thing being asked for.

Do not guess the widget type from the endpoint's name. A route called `/widgets/revenue` can be a KPI, a BarChart or a LineChart, and each takes a different `data` shape.

## 2. Find where the change goes

| The ask | What changes | Where to look |
| --- | --- | --- |
| Headline number, subtitle, or a coloured trend badge | `data.header` — `title`, `subtitle`, `badge` | `references/<widget>.md` → "Header" |
| A second, third or fourth headline number above the widget | `data.headers` — an array of the same block; `header` merges in front, 6 in total | `references/<widget>.md` → "More than one header" |
| A badge icon (`ArrowUp` / `ArrowDown` / `Star`) | `data.header.badge.icon` | `SKILL.md` → `WidgetDataIcon` |
| An icon before the title, or an (i) explaining the metric | envelope `icon` / `hint` (**not** inside `data`) | `references/custom-styling.md` |
| Several views of one widget (Pages / Referrers, 7d / 30d, Revenue / Orders) | envelope `tabs` (up to 3), each holding the normal `data` | `SKILL.md` → "Response envelope" |
| Let viewers filter the board (customer, plan, region, status, search) | envelope `filters` on one widget, `filter[key]` read and echoed in `filtered` by every endpoint it changes | `references/filters.md` |
| A click-through link on the widget | envelope `actions` (**not** inside `data`) | "Adding a link" below |
| Other data: group by week, leave out test accounts, top 5, clearer names | the query behind `data`, never its shape | "Changing or fixing the data" below |
| Wrong data: a total that is too high, missing or duplicate rows | the bug behind `data` | "Changing or fixing the data" below |
| The rows behind the widget, or what that table looks like | the `view=data` answer, a Table | `references/data-view.md`, `references/table.md` |
| The rows behind one point of a chart | the `view=point` answer | `references/point-details.md` |
| Mark an event, draw a goal line, or explain one point of a chart | `markers`, `target` or a point's `note`, in `data` | "Adding an event, a goal or a note" below |
| Change a colour | `badge.color`, dataset `color`, indicator `color` | `SKILL.md` → `WidgetDataColor` |
| Make one card stand out in a colour | envelope `color` (**not** inside `data`) | `references/custom-styling.md` |
| Another bar, another line, a second series | a new entry in `data.datasets` | `references/<widget>.md` → "Multiple series" |
| Another column, row, slice, or list item | the widget's own arrays in `data` | `references/<widget>.md` → schema + "Variations" |
| Raise an alert from the endpoint | envelope `alert` **and a toggle in the editor** | `references/alerting.md` |
| Honour the dashboard's date-range selector | the `?dateRange=` query parameter | `references/hosting-and-http.md` |
| Split one endpoint into several, or merge several into one | route shape, then the setup file | `references/endpoint-layout.md` |
| Change how the endpoint authenticates, or add another method | the auth check in the handler **and** the credential on each datasource | `references/authentication.md` → "Changing or adding an authentication method on a live endpoint" |

Two placements catch people out every time:

- **`actions` is an envelope key, not a `data` key.** Putting it inside `data` fails `additionalProperties: false` and the widget stops rendering.
- **`alert` is an envelope key too**, and lowercase, unlike every styling enum.

### Adding a link

`actions` puts links in the widget's ⋮ menu, on every widget type:

```json
{
  "actions": [
    { "title": "Open in Stripe", "type": "link", "url": "https://dashboard.stripe.com/subscriptions" }
  ]
}
```

- **Link to the page someone opens next** after reading the number: the filtered list behind it, or the one record it is about. If the user didn't say where, work out which system the data comes from and propose one or two links before writing code.
- One to three links, each a short verb phrase naming the destination. `url` is an absolute `https://` URL.
- Build the URL in the handler. Read the store handle, portal id or live/test mode from the project's configuration, and URL-encode every dynamic part. Missing an id? Ask, never guess a URL.
- **Everyone who sees the board sees the link**, share links and TVs included. Link only to pages that ask the viewer to sign in, and never put a key, a token, a signed URL or personal data in it.
- A link per table row is not this: give one of the row's cells `actions`, or a `link`.

### Adding an event, a goal or a note

| Ask | Field | Fits |
| --- | --- | --- |
| "Mark the launch on Jun 24" | `data.markers`: `{ "at": "2026-06-24", "label": "Launch", "note": "Product Hunt" }` | LineChart, BarChart with vertical bars |
| "Show our goal of 50,000" | `data.target`: `{ "value": 50000, "label": "Goal" }` | LineChart, BarChart |
| "Say why Jun 24 dipped" | `note` on that one point in `datasets[].data` | LineChart, BarChart |

- **Store an event or a note with its date, not with a label.** Labels change with `dateRange`: days become weeks. For each request, find the bucket the date falls in, and leave it out when it is outside the range. A marker's `at` must equal one of `labels`.
- **A goal has to cover the same period as one point.** A monthly goal on daily points is wrong. Say what one point covers, and ask when it isn't obvious. Never invent a goal.
- Read them from where the project already keeps them (releases, incidents, a targets table). Otherwise keep one short list beside the handler, so the next one is a single line.
- Everyone who sees the board sees them, share links and TVs included.

### Changing or fixing the data

Both leave the look alone: same keys, title, colours, `actions` and `alert`.

**Changing it** (another grouping, filter, limit or name): find the query first, and say in a line what it counts today and what it will count. Read the project's own definitions (`metrics.md`, a glossary). Ask when the words can mean two things: which day a week starts, whether "top 5" keeps an "Other". Update a `subtitle` that describes the old figure, keep `labels` in step with every dataset, and keep reading `dateRange` and `filter[...]` if the handler does today.

**Fixing it** (the numbers are wrong): the widget keeps meaning what it means.

1. Reproduce it with the same `dateRange` the dashboard sends. Can't? Say what you get instead, and stop.
2. Find the cause before editing. The usual ones: a join that duplicates rows, a missing filter, a time zone or date boundary, cents shown as whole units, nulls counted as zero, a stale cache, an error caught and returned as an empty result.
3. Fix the cause. Never hard-code or clamp a value to make it look right. If the definition itself is wrong, ask before changing it.
4. Tell the user what was wrong, with a value before and after.

The same rules hold for the rows behind View data (`view=data`): keep its search, sorting, paging and `audience` handling working.

## 3. What is safe to change on a live endpoint

The widget is being polled right now, so a bad deploy shows up as a broken tile rather than a failed build.

- **Keep the envelope to its keys** — `title`, `icon`, `hint`, `color`, `actions`, `data` (or `tabs`), `filters`, `filtered`, `alert`. Adding another is the most common way to break a working widget. Moving to `tabs` keeps the same `data` shape, one per tab.
- **Adding is safer than renaming.** A new optional field inside `data` renders on the next poll. Renaming or removing a key the widget already renders blanks that part of the tile.
- **Adding `headers` is purely additive.** The strip appears above the widget on the next poll and nothing else moves — no setup-file change, no re-import. It is the cheapest answer to "can we also show X"; check the 6-block total first.
- **Keep parallel arrays in step.** On a chart, `labels` and every dataset's `data` array must stay the same length. Adding a series means adding a whole `datasets` entry — not lengthening one array and leaving the others behind.
- **Changing the widget *type* is not an edit.** A KPI that should become a LineChart is a different `data` contract, a different setup-file `type`, and a different widget in dashboardbase. Treat it as a new widget and retire the old one.
- **Match the board.** A new series needs no `color`: it takes the next grey by itself. If the existing series on the widget are coloured, give the new one its own colour too.
- **An auth change breaks every widget at once, or none.** Like alerting it is half code and half configuration — the check is in your handler, the credential is on each datasource — but here a wrong order is not an inert feature, it is a `401` on every poll. Widen first (accept both the old and the new), switch the datasources, then narrow (drop the old). Removing the old credential in the deploy that adds the new one 401s every dashboard polling the endpoint. See `references/authentication.md`.
- **Do not change what the endpoint *means* without saying so.** Switching a KPI from all-time to last-30-days is invisible in the JSON and silently changes what the number on the wall means. Tell the user.

## 4. Does the setup file need updating?

| The change | Setup file | What the user has to do |
| --- | --- | --- |
| Anything inside `data`, `tabs`, `title`, `icon`, `hint`, `color`, `actions`, or `alert` | No change | Nothing — the next poll picks it up |
| New endpoint, or the endpoint's URL / query string changed | Yes | Re-import, or edit the datasource URL in the app |
| A new widget on the dashboard | Yes | Re-import, or add the widget in the app |
| Widget changed type | Yes | Re-import, or replace the widget in the app |
| Turning on alerting | No | **Enable alerts on that widget in the editor** — see `references/alerting.md` |
| How the endpoint authenticates | No — credentials never live in the setup file | Update the credential on **every** datasource pointing at the endpoint, unless the method is request signing or the Endpoint Secret (nothing to configure) |

When the setup file does change, update `.dashboardbase/<slug>.json` in the repo in the same commit as the endpoint change, then hand it over the same way as a new dashboard (`references/setup-files.md` → "How to load your setup file into dashboardbase"). Keeping the file in sync is what makes the dashboard reproducible; a repo whose setup file no longer matches the live dashboard is worse than no setup file.

## 5. Verify the change

1. `curl` the live endpoint and look at the **whole** response, not just the part you changed — it is easy to add a `header` and drop a key from `data` in the same edit.
2. Validate it. If `validate_widget_response` is available, pass it the full envelope; otherwise `POST` it to the public validator (`SKILL.md` → step 6).
3. Reload the widget in dashboardbase and confirm the new element renders. If the tile went blank, the change added a key the schema does not allow — `references/gotchas.md` § 2.
4. If you touched `dateRange` handling, check the endpoint under two different ranges, not one.

## Common mistakes

- **Rewriting the endpoint instead of editing it.** The user asked for a badge, not a new handler. Match the surrounding code — the existing endpoint already shows the project's conventions for auth, config and response building.
- **Adding `actions` or `alert` inside `data`.** Both are envelope keys.
- **Adding a series without extending `labels`.** The chart renders with the new series truncated to the old label count.
- **Enabling alerting in code only.** The endpoint returning `alert` is half the job; the widget's alert toggle is the other half.
- **Swapping the auth method in a single deploy.** The new credential is not configured on the datasources yet, so every poll 401s until someone updates them by hand.
- **Editing the live dashboard in the app and leaving the setup file behind.** The next import then undoes the change.
