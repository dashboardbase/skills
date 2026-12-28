# Filters — `filters`, `filtered` and `filter[key]`

A dashboard can be filtered — by customer, plan, region, category, a toggle or a search — without anything being
configured in dashboardbase. One endpoint declares the filters in its normal response, dashboardbase draws the
controls, and the viewer's pick comes back to your endpoints as `filter[key]=value` query parameters. dashboardbase
never filters, stores or sees the underlying rows: **your endpoint decides what a filtered response contains.**

The user asked for "filters" without saying which? Start with `references/adding-features.md`: suggest two to four from
their data, and wait for the answer.

A filter is a view preference, not a permission. Anyone holding a share link can edit its URL, so never rely on a
filter to hide one customer's data from another.

The option list is public too: everyone who can open the board, share links and TVs included, receives every option's
`value` and `label`. Ask the user before listing customers, people or anything internal; a `search` filter lists nothing.

## 1. Declare the filters — `filters`

Add `filters` to the envelope of **one** widget's response, beside `data` (never inside it or inside a tab):

```json
{
  "title": "Top customers",
  "filters": [
    { "key": "plan", "type": "select", "label": "Plan", "allLabel": "All plans",
      "options": [{ "value": "starter", "label": "Starter" }, { "value": "pro", "label": "Pro" }, { "value": "enterprise", "label": "Enterprise" }] },
    { "key": "status", "type": "multiSelect", "label": "Status",
      "options": [{ "value": "open", "label": "Open" }, { "value": "pending", "label": "Pending" }] },
    { "key": "archived", "type": "toggle", "label": "Include archived" },
    { "key": "q", "type": "search", "label": "Search", "placeholder": "Customer or email" }
  ],
  "filtered": ["plan", "status", "archived", "q"],
  "data": { "columns": [], "rows": [] }
}
```

Each filter has:

| Field | |
| --- | --- |
| `key` | Required. 1–32 letters, digits, `_` or `-`. It is the name in `filter[key]`. |
| `type` | Required. One of `select`, `multiSelect`, `toggle`, or `search` — see the table below. |
| `label` | Required. What the control says ("Plan", "Include archived"), at most 40 characters. |
| `scope` | Optional. One of `dashboard` or `widget`; left out it is `dashboard`. See "Dashboard or widget" below. |
| `options` | `select` and `multiSelect` only, and required there: 1–500 `{ "value", "label" }`. A `value` may not contain a comma. |
| `allLabel` | `select` only: the first row of the picker, which clears it ("All customers"). |
| `placeholder` | `search` only: the hint inside the empty field. |

| `type` | The viewer sees | Your endpoint receives |
| --- | --- | --- |
| `select` | A picker; one option or "all" | `filter[plan]=pro` |
| `multiSelect` | The same picker with checkboxes | `filter[status]=open,pending` (comma-separated) |
| `toggle` | A chip that switches on and off | `filter[archived]=true`, or nothing when off |
| `search` | A search field | `filter[q]=acme` (applied after a short pause) |

Rules worth knowing:

- **At most 4 filters** per response, keys unique.
- **Send the full declaration on every response, filtered or not.** Build the option list from all the data, not the
  filtered rows — otherwise picking "Pro" would shrink the picker to one option.
- **No parameter means unfiltered.** There is no `default`: when `filter[plan]` is absent, return what you return
  today. A `multiSelect` with nothing ticked sends nothing.
- **One widget declares; every widget may read.** Put `filters` on the widget whose data the filter is about (the
  customer table declares `customer`). Two widgets declaring the same key is allowed — the first in reading order wins.

## 2. Read the pick — `filter[key]`

dashboardbase appends the viewer's picks to every endpoint on the board, next to `dateRange`:

```bash
curl "https://your-api.example.com/widgets/mrr?dateRange=SevenDays&filter[plan]=pro"
```

Most frameworks turn the brackets into an object for you:

| Framework | Read it as |
| --- | --- |
| Express (`qs`), Rails, PHP | `req.query.filter.plan` / `params[:filter][:plan]` / `$_GET['filter']['plan']` |
| ASP.NET minimal APIs | `[FromQuery(Name = "filter[plan]")] string? plan` |
| FastAPI | `Query(None, alias="filter[plan]")` |
| Django, Flask, anything else | `request.GET.get("filter[plan]")` |

Validate a value like any other input: compare it against the options you offer and treat anything else as no
filter. Values are at most 200 characters. A widget URL that already carries
`filter[x]` keeps it as that endpoint's default until the viewer picks `x`.

## 3. Say you applied it — `filtered`

Return the keys this response actually applied:

```json
{ "title": "MRR", "filtered": ["plan"], "data": { "header": { "title": "$55,720", "subtitle": "Pro plan" } } }
```

While a filter is active, a widget whose response does not list its key gets a small **Not filtered** tag, so an
all-customer total never sits under "Plan: Pro" unremarked. Read the filter in every endpoint on the board whose
number it changes, and echo it. Widgets it genuinely doesn't apply to (a clock, a status light) simply leave it out.

A filtered response should still add up: a filtered KPI is the sum of the filtered rows the table beside it shows.

## Dashboard or widget — `scope`

- **`dashboard`** (the default): the control sits in the dashboard's filter bar beside the date range — the input
  fields on a computer, one filter button on a phone — and **every** endpoint on the board receives the pick. Use it
  for anything that slices the whole board: customer, plan, region, category, environment.
- **`widget`**: for a filter that only makes sense for one widget — a table's status checkboxes, a feed's search.
  It is a filter button in that widget's own title bar, and the pick reloads **only that widget**: its endpoint
  receives the widget's own picks on top of the board's, and no other endpoint ever sees them. The board's filter
  bar leaves it out.

The wire format is the same for both, so moving a filter between scopes is a one-word change.

## Where filters apply

- The dashboard, its share link and custom domain, the preview, and the phone app. The pick is per viewer and is
  never saved; it lives in the page URL, so a link opens already filtered.
- **View data** and **point details** calls carry the same `filter[...]` parameters — return the filtered rows there
  too.
- **Not** on a TV (a TV loads the board unfiltered), in alert polling or in the weekly email: those call your
  endpoint with no `filter[...]` and expect the unfiltered answer.
