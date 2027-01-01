---
name: dashboardbase
description: Use when designing or creating a dashboardbase dashboard end-to-end (widgets and layout, with or without an account), or building, wiring or debugging an endpoint dashboardbase polls for a widget (ActivityFeed, BarChart, Breakdown, Clock, Cohort, ContributionsGrid, Countdown, DonutChart, Funnel, GaugeChart, Image, KPI, LineChart, List, PieChart, ProgressList, Radar, Rings, Sankey, Scatter, Status, Table, Text, Treemap, Uptime, WorldMap), writing a setup file or setup link, configuring or changing authentication, or sending events/notifications. Use it too when changing a live endpoint or board (add filters, notifications/alerts, View data, a date range, action links, a badge, another series). Covers the full workflow (design from a recipe or the project's data, build endpoints, write the setup file, validate, hand over), the response envelope, JSON schemas per widget, authentication (Ed25519 signature), hosting and a go-live checklist.
license: Proprietary. Free to use; not open source. Terms at https://github.com/dashboardbase/skills/blob/main/LICENSE
metadata:
  source-repo: dashboardbase-api
  generated-at: "2027-01-01T09:09:43Z"
  api-version: "1.0.0"
  spec-version: "1.0"
---

# dashboardbase Developer Skill

This skill teaches you to design a dashboardbase dashboard — which widgets, in which layout — to build the HTTP endpoints whose JSON responses dashboardbase renders as those widgets, and to hand the result over as a setup file the user uploads or a setup link they click.

## Mental model

dashboardbase periodically polls each widget's configured HTTPS endpoint at the dashboard's `refreshInterval` (one of `1m`, `5m`, `10m`, `30m`). Your endpoint returns JSON in a fixed envelope; dashboardbase parses it and renders the widget. There is no streaming and no callback — your endpoint is just a regular `GET` that returns the current snapshot of data.

## Creating a dashboard end-to-end

When the task is a whole dashboard (not a single widget), follow this workflow. **It has two stops where you end your turn and wait for the user's answer:**

- **Stop 1, before any code:** your first reply is the proposal and a question. Reading the project is fine; creating or changing a file, by any tool or shell command, is not. This holds when the request already names every widget: the user still hasn't seen the types, the layout, the definitions you picked or what the project has no data for.
- **Stop 2, before uploading:** never `POST` a setup file to `/tools/v1/setup-links`, on any host, or call `create_setup_link`, until the user has asked for a link. Finishing the build is not a yes, and neither is the yes to the proposal.

Skip a stop only when the user has already answered it in words ("just build it, don't ask", "give me a link").

1. **Design the dashboard first — propose, don't interview.** A request like "make me a dashboard" gets a concrete proposal, not a list of questions. Work out what the product is and who will read the board, then:
   - **A domain is recognisable** (SaaS, a store, an API or backend, an app, a client report, an office TV) → load `references/dashboard-recipes.md` and start from the matching recipe: a finished widget list with a layout that already fills the board.
   - **No recipe fits** → design from the project itself. Read the models, the billing or analytics integration, the admin pages and existing reports, list what can actually be counted, and pick a widget for each (step 2).
   - **Use the project's own definitions.** Look for where it says how it counts — a `metrics.md`, a glossary, the README or docs — and read that file from top to bottom, not only the part about your metric. The general rules decide what "last 30 days" means, which time zone a day is in and which accounts never count (internal, test, demo). They win over the defaults in this skill.
   - **Aim for one screen:** a row of 3–6 headline numbers, one main chart, one or two supporting widgets — 5 to 8 widgets in total. A board that needs scrolling, or a ninth widget, is usually two dashboards.
   - **Only show what the project can feed.** A widget whose number you would have to invent is left out or swapped, never faked.

   Show the user the proposal as a short list — title · widget type · what it shows — name the recipe or layout, ask whether to build it, and **end your turn there** (stop 1). Build when they say yes.
2. **Choose widgets.** Pick one widget type per *thing being shown* — not one per number. Several numbers describing the same data belong in one widget's `headers` strip above it (up to 6 blocks including `header`), so "pageviews per day, plus totals for pages, users and organizations" is **one** LineChart, not a LineChart and three KPI tiles. Reach for a second widget when the second thing has its own shape — a list, a breakdown, a status — not when it is another number about the first.

   Match the widget to the question the data answers:

   | The data answers… | Use | Rather than |
   | --- | --- | --- |
   | "What is the number right now?" | **KPI** — add `trend` for its recent shape, `progress` for a goal | A chart with one point |
   | "How is it changing over time?" (7+ points) | **LineChart** — stacked for parts of a total, `stackedPercent` for the mix | A BarChart of 30 daily bars |
   | "How do a few categories or periods compare?" | **BarChart** — stacked for parts of a total | A pie with more than 6 slices |
   | "How is one total split?" (2–6 parts) | **DonutChart** or **PieChart** | Either, for values that don't sum to a whole |
   | "How is one total split?" (6–40 parts) | **Treemap** — real amounts; tiles sized and shaded for you | A donut with 15 slices |
   | "What is using it up?" — parts of a quota, a budget, a context window, a disk | **Breakdown** — raw amounts and a `max`; one split bar over a list with every share | A DonutChart, which has no room for what is left |
   | "How do two measures relate? Who is the outlier?" | **Scatter** — `size` on each point makes it a bubble chart | A Table of pairs nobody can compare |
   | "How does one profile score across 3–8 dimensions?" | **Radar** — a second series is the dashed reference | A BarChart with one bar per dimension in different units |
   | "How many of each signup cohort stay?" | **Cohort** — real counts, first value the cohort size | A LineChart per cohort |
   | "Where does the volume go between stages?" | **Sankey** — `from`, `to`, `value` per flow; stages are laid out for you | A Table of from/to pairs |
   | "What just happened?" — signups, payments, deploys as they happen | **ActivityFeed** — emoji, sentence, ISO `time`, newest first; webhook events slide in live | A Table sorted by date |
   | "Where are they?" — offices, regions, customers, orders on a map | **WorldMap** — one pin per place with `lat`/`lng` and a `subtitle`; colour and `pulse` the one that matters | A Table of cities with no sense of where they are |
   | "Where do people drop off?" — ordered steps one group passes through | **Funnel** — real counts per stage; the conversions are worked out | A BarChart of step counts with no conversion |
   | "How close to a limit or a goal?" | **GaugeChart** for one, **Rings** for 2–4 goals each against its own target, **ProgressList** for more | One KPI per goal |
   | "Which ones?" — rows with a few attributes, a top 10 | **Table** | A chart with 10 unlabelled series |
   | "What's next / what just happened?" — reminders, activity, people, an agenda | **List** — a title and detail per row, led by a date, picture or icon | A Table whose columns don't line up |
   | "Is it OK?" | **Status** — one indicator per widget | A KPI showing the word "Up" |
   | "How active, day by day, over months?" | **ContributionsGrid** | A 365-point line |
   | A date to count down to, the time, a notice, a picture | **Countdown**, **Clock**, **Text**, **Image** | — |
   | "Has each service been up?" — a status page with history | **Uptime** | A Status per service |

   Every widget's setup-file `type` and reference file is in "Widget index" below.

<details>
<summary><b>One widget or four? — a worked example</b></summary>

> "Line chart of pageviews per day, also summarize total pages, total users, total organizations"

That is one LineChart. The series is pageviews per day; the three totals are the header strip:

```json
{
  "title": "Traffic",
  "data": {
    "header": { "title": "12,480", "subtitle": "Pageviews", "badge": { "text": "+8%", "icon": "ArrowUp", "color": "Success" } },
    "headers": [
      { "title": "1,284", "subtitle": "Total pages" },
      { "title": "318", "subtitle": "Total users" },
      { "title": "96", "subtitle": "Total organizations" }
    ],
    "labels": ["2026-05-15", "2026-05-16"],
    "datasets": [{ "label": "Pageviews", "data": [{ "value": 1840 }, { "value": 1610 }] }]
  }
}
```

One endpoint, one widget, one slot on the grid — instead of four endpoints and four tiles.

</details>

3. **Pick a layout, then make it fill the board.** A recipe already carries its layout. Otherwise load `references/layouts.md`, choose from "Choosing a layout" and copy each slot's `position` / `size` into the setup file — don't invent grid values, and put a widget only in a slot at least its minimum size. Then apply that file's "Composition rules": every row spans all 12 columns, the board is 6 rows tall, and no slot is left empty — an unused slot is a hole in the finished dashboard, so widen its neighbours instead. If no layout covers the mix, extend the closest one per "When no layout fits". Name the layout you picked when handing over (e.g. "arranged as *Spotlight*") so the user knows what to expect and can ask for a different arrangement.
4. **Choose an endpoint layout, then build or plan each endpoint.** Default to **one endpoint per widget** — dedicated endpoints can back the same widget on several dashboards, keep each handler to one response shape, and make wiring a single obvious step. Switch to **one shared endpoint** taking `?widget=<slug>` when the project is a single serverless function or one handler file, or when the user asks for it. Ask which they want when the project doesn't make it obvious, and load `references/endpoint-layout.md` before implementing the shared layout.
   - Endpoints already exist → wire them with mapping State A (existing widgets) or State B (new widgets); see `references/setup-files.md`.
   - You're building them now → implement them in the chosen layout using each widget's `references/<widget>.md`, then map with State B.
   - The endpoints run on the developer's machine and aren't deployed yet → don't fall back to a stand-alone HTML page: expose them through ngrok and build the real board on that URL, then switch it to the deployed URL later. See `references/local-development.md`.
   - Endpoints can't be built yet → describe each widget with a State C `plan` mapping; the setup file still imports as the finished layout, each widget described, to implement later.
   - The endpoint can be built but its data source can't be reached yet → offer the user a choice: wait, or return realistic sample data in the right shape now (hardcoded, with a `TODO` naming the real source) so the dashboard is connected and looks finished today. Only on their say-so, and say at handover exactly which widgets show sample numbers — never pass them off as real.
5. **Write the setup file** per `references/setup-files.md` and save it as `.dashboardbase/<dashboard-slug>.json` in the repo — named after the dashboard, never a generic `dashboard.json`. Write it as part of the build, as soon as the endpoint paths are settled; only the handover in step 7 waits for live endpoints. If that path already exists and describes a different dashboard, pick a distinct slug rather than overwriting it — two near-identical file names in one directory is the failure mode to avoid. That directory is also the first thing to read when you join an existing project: an existing setup file gives you the `baseUrl` and the path convention outright.
6. **Validate before handing over.**
   - **If the `validate_widget_response` and `validate_setup_file` tools are available** (the dashboardbase MCP server is installed), use them — they check against the live contract, so they cannot drift from what the platform accepts. Pass `validate_widget_response` the **full response envelope** (`title` / `icon` / `hint` / `color` / `actions` / `data` or `tabs` / `alert`), not just `data`. No account or API key is needed.
   - **Otherwise call the public validators those tools use** — no account, no key, and they catch rules a JSON Schema cannot express. Each response, with `widgetType` as in "Widget index":

     ```bash
     curl -sS -X POST https://api.dashboardbase.com/tools/v1/validate/widget-response \
     -H 'Content-Type: application/json' \
     -d "{\"widgetType\":\"KPI\",\"response\":$(curl -sS -H "$AUTH" http://localhost:3000/widgets/mrr)}"
     ```

     The setup file, sent as it is: `curl -sS -X POST https://api.dashboardbase.com/tools/v1/validate/setup-file -H 'Content-Type: application/json' --data @.dashboardbase/<slug>.json`. Both answer `{ "valid": true, "errors": [] }`. The limit is 60 calls a minute; on a `429`, wait a minute.
   - **Offline**, validate `data` against `assets/schemas/<widget>.json` and the setup file against `assets/setup-file.schema.json`, and say at handover that the live check was not run.

   Then run the validation loop below.
7. **Hand it over — a dashboard is not delivered until the user knows how to open it.** There are two routes and the choice is the user's — **never upload their config without being asked to**. If they already said which they want ("give me a link", "I'll upload it myself"), do that. Otherwise finish the build, ask this and **end your turn** (stop 2):

   > The dashboard config is saved at `.dashboardbase/<slug>.json`. I can upload it and give you a link — you click it, see a preview and import it — or you can upload the file in dashboardbase yourself. Shall I create the link?

   **Route 1 — a setup link they click.** If the `create_setup_link` tool is available (the dashboardbase MCP server), call it with the file — it posts it and hands back the link with what to tell the user. Otherwise `POST` the file as the raw body to `https://api.dashboardbase.com/tools/v1/setup-links` — no account, no API key, no org ID, and no `{"content": …}` wrapper. You get back `id`, `url` (e.g. `https://app.dashboardbase.com/i/V1v3rZ8Qk2mN4pR6tY8uWx`) and `expiresAt`.

   **Route 2 — they upload the file.** Nothing to post. Tell them where the file is and what to do with it: sign in at app.dashboardbase.com, press **Import config** on the home page, then drop `.dashboardbase/<slug>.json` onto the box, press **Upload file**, or paste its contents. The file never leaves their machine through you.

   **Endpoints not deployed yet?** Say so before the link or the file — see "Endpoints that are not deployed yet" below.

   **Either way, say what happens next** — a bare link or a bare path is not a handover. In your own words:

   - **Clicking the link is safe.** It opens a preview — the dashboard's name, its widgets and the hosts they pull from. Nothing is created until they press **Import to a workspace**.
   - **No account is needed to look, and none is needed yet.** Pressing Import asks them to sign in or sign up; a first-time user creates a workspace and is brought straight back to the import with the file already loaded.
   - **The import takes it from there:** credentials if the endpoints need any (entered there, never in the file), a test call to every endpoint, then **Import**. The dashboard opens in the editor with every widget placed; **Publish** makes it live.
   - **The link expires in 48 hours** and works more than once, so it can be forwarded to teammates. It is a handover, not storage — the file stays in the repo and a fresh link is one call away.
   - **The link is the only thing protecting the file:** anyone holding the URL can read it. Send it directly rather than pasting it into a public issue or channel.

   If the POST comes back `400` with `reason: "credentials_detected"`, the file carries something credential-shaped — a `headers` object, an `apiKey`, a `user:password@host` base URL, a `?api_key=…` parameter, or a pasted provider key. The response lists the offending fields. **Remove them and re-post; do not try to work around the check.**

   Full request/response, limits and failure cases: `references/setup-files.md` → "How to load your setup file into dashboardbase".

   **Then offer a line for the README**, and add it only on a yes: `references/setup-files.md` → "A line for the README".

## No dashboardbase account yet

Nothing in this skill needs an account until the moment of import, so never stop to ask for one. Without it you can still design the board, build and validate every endpoint, write the setup file and create the setup link; the user signs up when they press Import (a free trial, no card needed). Three things change:

- **Authenticate with the Endpoint Secret, not request signing.** The signing key only exists once there is a workspace, so there is nothing to verify against yet. Write the verifier to read `DASHBOARDBASE_ENDPOINT_SECRET` from the environment and fail closed while it is unset (`references/authentication.md` → "Endpoint Secret"). Use an API key header instead only when the user asks for one, or the project's other widget endpoints already check one: it is one more value they have to make up and enter during the import. An app whose own endpoints need a sign-in is not such a case.
- **Tell the user the one step that remains after signing up:** copy the Endpoint Secret from **Workspace → Secrets** (app.dashboardbase.com/workspace) into the endpoint's environment and redeploy. Until then the import still goes through, but the widgets show an authentication error — say so, so it does not look broken.
- **Let them see the result before signing up.** Paste any endpoint response into app.dashboardbase.com/validate — it needs no account, and its Preview tab renders the JSON as the real widget.

Endpoints cannot be built yet either? Hand over a plan-only setup file (State C, see `references/dashboard-recipes.md` → "A recipe as a setup file"): it imports as the finished layout with each widget described, ready to be wired later.

## Endpoints that are not deployed yet

The usual state when you have just written them: `baseUrl` is the production host, and the code is only in the working tree. The setup file is still right and still imports, but every widget shows an error until the endpoints answer. Give the user the steps in this order, and name the ones that apply:

1. **Deploy** the code to the `baseUrl` host. With request signing, the origin in the verifier must be that same host, or every widget returns `401`.
2. **Import** the link or the file, then **Publish**.

With **no account yet**, the secret only exists after the import, so the order is: import (the endpoint check fails, and that does not block it) → copy the Endpoint Secret from **Workspace → Secrets** → set it as `DASHBOARDBASE_ENDPOINT_SECRET` and deploy → check the widgets fill in → **Publish**.

To show something **before** deploying: run the endpoints through a tunnel (`references/local-development.md`) for the whole live board, or paste one response at a time into app.dashboardbase.com/validate.

## Changing an endpoint that is already live

Not every task is a new dashboard. Adding a header or badge, an action link, a different colour, another bar or line, another table column, an alert, other data, a fix for wrong numbers, or another way of authenticating to an endpoint that is already being polled is the same contract, approached from the other end: find the smallest change, keep the rest of the payload intact, and know whether anything outside the code has to change too.

Load `references/modifying-endpoints.md` — it maps each kind of ask to the part of the payload it touches, lists what is safe to change on a live endpoint, and says when the setup file has to be updated and re-imported. For an auth change specifically, load `references/authentication.md` → "Changing or adding an authentication method on a live endpoint".

**A broad ask gets suggestions, not a guess.** "Add notifications" or "add filters" names a feature but not what to add. Load `references/adding-features.md`, read the endpoints and their data, propose two to four concrete choices with your recommendation first, and **end your turn** before changing a file.

Worth knowing without loading anything:

- **Adding alerting is half code, half configuration.** Returning `alert` in the envelope does nothing until the user enables alerts on that widget in the dashboard editor, and the dashboard is published. Always say so when you hand the change over. See `references/alerting.md`.
- **Changing how an endpoint authenticates is code *and* configuration, in that order.** Deploy the endpoint accepting both the old and the new credential, update the credential on every datasource pointing at it, and only then drop the old one. Reverse that order and every widget on the endpoint 401s. Request signing and the Endpoint Secret are the exceptions with nothing to configure — both are already sent on every request. See `references/authentication.md`.
- **View data is code only.** The widget's ⋮ menu calls the same endpoint with `view=data&page&pageSize&search&audience` and expects a paginated Table back; leave the normal response untouched. See `references/data-view.md`.
- **Point details is code only, and separate from View data.** A chart's tooltip calls the same endpoint with `view=point&label&series…` and expects a paginated Table with `"view": "point"` back. Supporting `view=data` does not cover it. See `references/point-details.md`.
- **Filters are code only.** Add `filters` to one widget's response and the dashboard grows a filter bar; read `filter[key]` in every endpoint whose number it changes and echo it in `filtered`. Nothing to configure in dashboardbase. See `references/filters.md`.
- **A payload-only change needs no re-import.** Anything inside `title`, `icon`, `hint`, `color`, `actions`, `data`, `tabs`, `filters`, `filtered` or `alert` is picked up on the next poll. Only a new endpoint, a changed URL, or a new or retyped widget means updating `.dashboardbase/<slug>.json` and importing it again.

## Response envelope (always true)

Every widget endpoint returns this shape:

```json
{
  "title": "Optional widget title",
  "actions": [
    { "title": "View Details", "type": "link", "url": "https://example.com/details" }
  ],
  "data": {},
  "alert": { "active": true, "level": "critical", "message": "Error rate above the 5% threshold" }
}
```

- `title` (optional string) overrides the widget title configured in dashboardbase. **Always send it for a widget your setup file creates:** the file has no field for a title, so without it the card is named after the endpoint's path.
- `icon`, `hint` and `color` (optional) add an icon before the title, an (i) after it, and a fill for the whole card. **Leave all three out unless the user asks for them** — they are not part of the default look. Their values and rules are in `references/custom-styling.md`.
- `actions` (optional array) renders link actions in the widget header. `type` is currently always `"link"`. `url` must be an absolute `https://` URL.
- `data` (required unless `tabs` is sent) is the widget-type-specific payload — see `references/<widget>.md` for each widget's exact shape.
- `tabs` (optional array, at most 3) gives one widget several views of its data, switched from a small control in the card's top-right corner. Each tab is `{ "id": "pages", "label": "Pages", "data": { … } }`: `data` is exactly the widget type's normal `data`, `label` is at most 16 characters, and `id` is optional (it defaults to the tab's position) but keeps a viewer's pick across refreshes, so send a stable one. When `tabs` is present, `data` is ignored. Only `data` varies per tab: `title`, `icon`, `hint`, `color`, `actions` and `alert` stay on the widget. Every tab is computed on every poll, so keep them cheap. A TV rotates through the tabs; the weekly email lists each tab's headline. Use tabs for one breakdown seen several ways (Pages / Referrers / Countries), a metric switch (Revenue / Orders / AOV) or a window of the chart's own (7d / 30d / 90d) — not for unrelated numbers, which belong in their own widgets. View data and point details calls carry `tab=<id>` so the rows match the open tab.

```json
{
  "title": "Top sources",
  "tabs": [
    { "id": "pages", "label": "Pages", "data": { "columns": [], "rows": [] } },
    { "id": "referrers", "label": "Referrers", "data": { "columns": [], "rows": [] } }
  ]
}
```
- `filters` (optional array, at most 4) declares controls the viewer can filter by — a `select`, `multiSelect`, `toggle` or `search` — drawn in the dashboard's filter bar, or with `"scope": "widget"` as a filter button on this widget that reloads only it. The pick comes back to your endpoints as `filter[key]=value`. Send it on every response, filtered or not. See `references/filters.md`.
- `filtered` (optional array of keys) says which of the received `filter[...]` values this response applied, e.g. `["plan"]`. While a filter is active, a widget that doesn't list it is tagged **Not filtered**.
- `alert` (optional object) renders an alert banner on the widget and feeds alert notifications. Shape: `active` (boolean — `true` shows the banner, `false` clears it), `level` (one of `info`, `success`, `warning`, or `critical` — note these are lowercase, unlike the styling enums), and `message` (string; truncated beyond 200 characters). Works the same on every widget type.

These keys (with `tabs`, `filters` and `filtered`) are the only ones allowed at the envelope level; `additionalProperties: false` applies to the `data` payload (see gotcha 2 below).

## Request: the `dateRange` query parameter

dashboardbase appends a `?dateRange=<value>` query parameter to your endpoint URL whenever the dashboard has a date range selector active. If you ignore it, your endpoint returns the same data regardless of what the user picks — silent footgun.

Supported values: `Today`, `SevenDays`, `ThirtyDays`, `SixtyDays`, or `NinetyDays`.

Not every widget has a period: **Clock**, **Countdown** and **Image** have no time window and no `header`, so their endpoints take no `dateRange`, and their payload carries no headline, badge or date semantics — ignore the parameter if it arrives. Everywhere else, your endpoint should map these values to a time window (e.g. `SevenDays` → "last 7 days, ending now") and filter the underlying data accordingly. `Today` means the current calendar day. If the parameter is absent, return your sensible default (typically `ThirtyDays`, the same on every widget of the board). Echo the selected window in the widget's `header.subtitle` (e.g. `"Last 7 days"`) so viewers can see which range is applied.

```bash
curl "https://your-api.example.com/widgets/revenue?dateRange=SevenDays"
```

See `references/hosting-and-http.md` for the exact window each value means, the comparison period, and caching.

## Request: the `filter[key]` query parameters

When a widget on the board declares `filters`, dashboardbase appends the viewer's picks to every endpoint as `filter[<key>]=<value>` — `filter[plan]=pro`, `filter[status]=open,pending`, `filter[archived]=true`. No parameter means unfiltered: return what you return today. Read the ones your number depends on, narrow the data, and echo the keys you applied in `filtered`.

```bash
curl "https://your-api.example.com/widgets/mrr?dateRange=SevenDays&filter[plan]=pro"
```

A filter is a view preference, not access control — anyone with a share link can edit the URL. See `references/filters.md` for the declaration, each control type, `scope`, and how to read the brackets in your framework.

## Make it look good

**Every board starts in dashboardbase's own look** — the one its SaaS and E-commerce example boards have: near-black cards, plain titles, white numbers, white and grey charts. Build that without asking and without offering alternatives; the user can restyle any widget afterwards.

- **Plain titles.** No envelope `icon`, no `hint`, no card `color`, and no `emoji` on feed rows. What a number counts belongs in a precise title or the subtitle (`"Paid orders"`, `"Last 30 days"`).
- **Short titles.** 1 to 3 words, about 20 characters, look best. Name the metric and leave the period to the subtitle: `"Net revenue"`, not `"Net revenue this month"`. Longer is fine when a short one would be unclear or the same as another widget's, and a title the user chose stays as it is.
- **No colour on data.** Leave `color` out of datasets, slices, bars, rings, gauges, pins and areas: they then render white, and further series step down through greys by themselves.
- **Colour only says good or bad.** `Success` / `Danger` on a change badge — by whether the change is *good*, so rising churn is `Danger` with `ArrowUp` — and the status a Status widget shows. A good or bad value colours nothing else: not its number, bar, slice, dial or row. Never a hue (`Blue`, `Green`, `Orange`…) for decoration or to tell series apart.
- **One shape per KPI row.** Title, number, badge, subtitle, and a white sparkline on each: `"trend": { "values": [...], "color": "Light" }`. Send that `"Light"`: it is the one place where leaving `color` out does not give white, because the line then takes the badge's colour.

Only when the user asks for colour, icons, explanations or another look, load `references/custom-styling.md`. Within the default look:

- **Always include `header` on KPI, LineChart and BarChart** (`title` + `subtitle` + `badge`), even though the schema marks it optional on the charts: `title` = the headline aggregate for the period, `subtitle` = what the badge compares with (`"vs previous 7 days"`), `badge` = the colored trend (`{ "text": "+8%", "icon": "ArrowUp", "color": "Success" }`). A plotted series without a headline and a period is the single biggest cause of a dashboard looking unfinished. On every other widget a `header` is genuinely optional — a pie, gauge, table or status tile reads fine without one, so add it only when there is a headline worth showing. Clock, Countdown and Image have no `header` at all in their contract; adding one there fails `additionalProperties: false`.
- **Reach for `headers` before you reach for another widget.** Every widget that takes a `header` also takes `headers` — an array of the same block, rendered as an equal-width strip above the content. `header` merges in front of it, so `header` plus `headers` may total at most **6**. Four numbers above one line chart is one endpoint and one widget, not four KPI tiles and four endpoints; it is usually the right shape when the numbers describe the same thing the chart plots. On a phone the strip wraps to two per row and the widget grows taller to fit.
- **A gauge says its number once.** The dial shows the value, so never repeat it in `header.title`. One line of context is enough, in `header.subtitle` or in `label` under the value: the target (`"Goal 99.5%"`), the period or the maximum (`"of 200 GB"`).
- **Money carries its currency** (`"$9,097"`, `"kr 9.097"`). Look for it in the project — the payment provider, price formatting, existing pages — and if it is nowhere, ask.
- **Short subtitles.** `header.subtitle` is 2 to 4 words, about 20 characters, and says one thing: beside a badge the comparison (`"vs previous 30 days"`), otherwise the period (`"Last 30 days"`) or what the number counts (`"Total users"`). Never two of them (`"Last 30 days, vs the 30 before"`), and never how the number is calculated (`"vs the 30 install days before"`): tell the user that when you hand the work over.
- **`subtitle` is plain text.** The change goes in `badge` with `ArrowUp` / `ArrowDown` (or `Star` on a rating such as `4.86`).
- **Echo the active date range in `header.subtitle`** when handling `?dateRange=` (`"vs previous 7 days"` beside a badge, otherwise `"Last 7 days"`) — it shows users their filter is applied.
- **Keep axis labels on, and short.** LineChart and BarChart show the category labels by default; they stay level and thin themselves to fit, so a 30- or 90-day daily series reads fine. Send short labels (`"Sep 9"`, `"Mon"`, `"Jan"`), not timestamps. `ticksX: false` is for a sparkline-style tile with no room for an axis; `ticksY: true` adds value labels to the left.
- **Leave the chart's look to the defaults.** A LineChart is filled, drawn with straight segments, shows dots only on a short series and carries faint value gridlines without being asked; a BarChart carries the same gridlines. `fill`, `smooth`, `points` and `grid` exist to opt out (or into curves) — omit them unless the developer asks for a different look.
- **Durations read the way people say them:** the two largest units, `"3h 40m"`, `"2d 4h"`, `"12m"`, `"45s"`, and `"+1h 22m"` in a badge. Never `"13,200 s"`, `"208.0 min"` or `"2.50 h"`; under a second is `"182ms"`, and a total of hours worked stays in hours (`"164 h"`). They go whole in `title`, not split into `header.unit`. Numeric fields (`value`, `trend`) stay plain numbers in one unit that suits their size, with that unit in `postfix` where the field has one.
- **Keep the number clean and the details quiet.** Put a unit in `header.unit` (`"files"`, `"GB"`, `"USD"`, `"/10"`, `"of 5,000,000"`) rather than in the title — it is drawn smaller and muted beside the value. A KPI whose total splits into parts (Online / Offline, storage by file type) sends `segments` — 2–6 `{ "label", "value", "color" }` parts drawn as one split bar with a legend of shares; give that tile a height of 2, since a one-row tile has to squeeze the bar in beside the number — and a KPI tracking a goal can draw its `progress` as a row of segmented ticks with `"shape": "Meter"`. In a Table, a cell's `subtitle` adds a muted second line (an email under a name, a price under a product), and a status column reads calmest as `badge.fill: "Dot"`.
- **Lead with a row of KPI tiles**, three or four across the top as in the recipes, and one large chart under them.
- **Say what a bar counts.** A `progress` (KPI goal, ProgressList row, table cell) shows its percentage unless `display` gives the endpoint's own figure — `"4,000"` reviews beside a ratings bar, `"57 projects"`. A `marker: { "value": 75, "label": "Benchmark 75%" }` draws a tick across the bar for the number it is measured against (a benchmark, last period, a target), on the bar's own scale.
- **Give a row its own actions.** A Table row ends in a ⋮ menu when one of its cells carries `actions` — the same `{ "title", "type": "link", "url" }` list the widget's own menu takes (at most 6, one cell per row): open the order, refund it, view the customer.
- **Give a KPI its recent shape with `trend`** when the endpoint has the readings anyway: the recent values, oldest first, ending with the headline value. A Table cell takes the same `trend`. It is drawn where the tile has room and left out where it doesn't — never move a number into a chart to get one.
- **Show a goal or a baseline as data, not decoration.** A goal, quota, budget or SLA goes in `target: { "value": 50000, "label": "Q3 goal" }` on a LineChart or BarChart — one labelled line the axis always stretches to include. A previous period on a LineChart is an extra dataset with `"style": "Comparison"` (a dashed grey line behind the current one, compared in the tooltip). Send either only when the goal asks for it; never fake one with a flat or duplicate series.
- **Stack parts of a total; put a rate on its own axis.** When BarChart or LineChart series are parts of one whole in the same unit (MRR by plan, visitors by channel), send `"stacked": true` and the total in `header.title`; on a LineChart, `"stackedPercent": true` shows each part's share of 100% instead — still send the real values. When the goal pairs a volume with a rate (signups and conversion, orders and AOV), keep the volume as bars and send the rate as a dataset with `"type": "Line"` and `"axis": "Right"`, its unit in each value's `postfix`. Never stack rates or mixed units, and never plot a percentage on the same axis as counts.
- **Add link `actions`** so a widget clicks through to the underlying tool (Stripe, your admin, a runbook).
- **Design for the big screen too.** A dashboard can be shown on a wall-mounted TV (paired as a display device) and viewed from across a room. Nothing extra to build — a TV renders the same widget endpoints — but the styling above is exactly what makes it read at a distance: large headline numbers, clear badges, and an echoed date range beat dense tables and tiny labels on a 55" screen.

Each widget reference's "Header" section shows the exact shape.

## When to load which reference

Load only what the current task needs — these files are progressive disclosure, not preloaded.

| Trigger | File |
|---|---|
| Creating a **complete dashboard** from scratch | Follow "Creating a dashboard end-to-end" above, with `references/dashboard-recipes.md` for what goes on it and `references/setup-files.md` for the setup file |
| **Deciding what goes on a dashboard** — the user named a domain, or only said "a dashboard" | `references/dashboard-recipes.md` |
| The user has **no dashboardbase account** yet | "No dashboardbase account yet" above |
| Building an endpoint for **a widget** | Its file in "Widget index" below |
| **Placing widgets** — a layout, a widget's minimum size, how much fits in a tile | `references/layouts.md` |
| Writing a **setup file** (declarative dashboard config) | `references/setup-files.md` (and `assets/setup-file.schema.json` for full schema) |
| **Handing a finished dashboard to the user** — a setup link they click, or the file they upload | `references/setup-files.md` → "How to load your setup file into dashboardbase" |
| Deciding between **one endpoint per widget** and **one shared endpoint** (`?widget=`) | `references/endpoint-layout.md` |
| Choosing, changing or adding **authentication** — a new method, a second method alongside it, or a rotation | `references/authentication.md` |
| **The user asks for colour, icons, an (i) explanation or a look other than the default** | `references/custom-styling.md` |
| **Changing an endpoint that is already live** — adding a header or a header strip, badge, action link, colour, another series or column, or changing or fixing its data | `references/modifying-endpoints.md` |
| A **broad ask** to add filters, notifications, View data, links or a date range, or "what else can it do?" | `references/adding-features.md` |
| Adding **alerting** to a widget, or an alert that isn't firing | `references/alerting.md` |
| Adding **View data** (`?view=data`, the paginated table of rows behind a widget) | `references/data-view.md` |
| Adding **filters** — a customer, plan, region or status picker, a toggle or a search the viewer filters the board (or one widget) by | `references/filters.md` |
| Adding **point details** (`?view=point`, the rows behind one reading of a chart, opened from its tooltip) | `references/point-details.md` |
| Pushing **events / notifications / sounds** to a dashboard, or wiring an event webhook into an existing codebase | `references/events.md` |
| The project lives in an **app builder** — Lovable, Bolt, Replit, v0 or Base44: where the endpoint goes, what makes it live, and handing the setup file over without a terminal | `references/app-builders.md` |
| Endpoints running on **localhost** — a live board through **ngrok** before deploying, a widget on an ngrok URL that stopped loading, or moving the board onto the deployed URL | `references/local-development.md` |
| Production **hosting** / TLS / status codes / latency | `references/hosting-and-http.md` |
| Endpoint returns 200 but widget is broken — **debugging** | `references/gotchas.md` |
| Shipping to **production** | `references/go-live-checklist.md` |
| **First-time** users wanting an extended walkthrough | `references/quickstart.md` |

### Widget index

| Widget | Setup-file `type` | Reference |
| --- | --- | --- |
| ActivityFeed | `feed` | `references/activity-feed.md` |
| BarChart | `bar` | `references/bar-chart.md` |
| Breakdown | `breakdown` | `references/breakdown.md` |
| Clock | `clock` | `references/clock.md` |
| Cohort | `cohort` | `references/cohort.md` |
| ContributionsGrid | `contributions` | `references/contributions-grid.md` |
| Countdown | `countdown` | `references/countdown.md` |
| DonutChart | `donut` | `references/donut-chart.md` |
| Funnel | `funnel` | `references/funnel.md` |
| GaugeChart | `gauge` | `references/gauge-chart.md` |
| Image | `image` | `references/image.md` |
| KPI | `kpi` | `references/kpi.md` |
| LineChart | `line` | `references/line-chart.md` |
| List | `list` | `references/list.md` |
| PieChart | `pie` | `references/pie-chart.md` |
| ProgressList | `progress` | `references/progress-list.md` |
| Radar | `radar` | `references/radar.md` |
| Rings | `rings` | `references/rings.md` |
| Sankey | `sankey` | `references/sankey.md` |
| Scatter | `scatter` | `references/scatter.md` |
| Status | `status` | `references/status.md` |
| Table | `table` | `references/table.md` |
| Text | `text` | `references/text.md` |
| Treemap | `treemap` | `references/treemap.md` |
| Uptime | `uptime` | `references/uptime.md` |
| WorldMap | `map` | `references/world-map.md` |

## Always-true rules (no need to read anything to apply these)

- **HTTPS only.** Endpoints must be reachable over `https://` with a valid certificate.
- **Respond within 10 seconds.** A slower attempt is a failure. Transient failures are retried 3 times with backoff, so one poll of a struggling endpoint is 4 requests over ~50 seconds — budget rate limits accordingly (`references/hosting-and-http.md`).
- **`200 OK` with a JSON body is the only success.** There is no "empty" or "unchanged" outcome: `204 No Content` and `304 Not Modified` both render the widget in an error state, redirects are never followed, and any `4xx` / `5xx` errors too. When you have nothing to show, say so inside a `200` — see gotcha 8 in `references/gotchas.md`.
- **Refresh intervals** are limited to `1m`, `5m`, `10m`, `30m`.
- **Enums are case-sensitive.** Use `"Success"`, not `"success"`. See the styling table below. (The one lowercase enum is the envelope's `alert.level`: `"critical"`, not `"Critical"`.)
- **`additionalProperties: false`.** Extra fields not in the schema cause render failures. Strip them before responding.
- **Idempotent `GET`.** The same request should yield the same data (modulo time). Do not mutate state.
- **Query strings in a widget URL are preserved.** `dateRange` and any `filter[...]` picks are appended to whatever URL you configure, so a widget wired to `?widget=mrr` is polled as `?widget=mrr&dateRange=SevenDays&filter[plan]=pro`. Read all of them.
- **Know what the widget exposes.** Before settling on an auth method, state in one line what the endpoint actually returns. A widget serving personal data — names, email addresses, customer records — or anything else the project would not publish deserves a deliberate decision rather than the default, so call it out to the user; the project's own `SECURITY.md` may describe the feed as aggregate-only.
- **An existing convention beats the recommended default.** Where the project already checks a particular auth header on its other widget endpoints, or already uses a route prefix or folder layout, reuse it and ask "reuse X?" rather than offering the menu below.
- **Alerting needs a toggle you cannot set from code.** An `alert` in the envelope renders and feeds notifications only once the user enables alerts on that widget in the dashboard editor, on a published dashboard. Returning `alert` is never enough on its own — tell the user to switch it on.
- **Recommended auth:** verify the Ed25519 signature. dashboardbase signs every request with your workspace's key and sends `x-dashboardbase-timestamp` and `x-dashboardbase-signature` — you verify against a public key committed to the repo, so there is no secret to hold and nothing to configure on the datasource. **Get the key before writing the verifier:** a generated plan or issue already carries it; otherwise ask the user to paste it from **Workspace → Secrets → Signing Key** (app.dashboardbase.com/workspace), and normalise what arrives per `references/authentication.md` → "Accepting a pasted key" — never scaffold around a placeholder. Prefer the Endpoint Secret instead if one environment variable suits you better; implement exactly one. API key and basic auth still work and are sent in addition. See `references/authentication.md`.

## Validation loop — before declaring done

1. `curl` the endpoint and confirm it returns `200` with a JSON body, in under 10 seconds.
2. Validate the **full response body** with `validate_widget_response` or the public validator in step 6 above.
   Do it for the default, for every `dateRange` value, and for a period with **no data** — an empty list, map or table is the response most likely to be invalid, and "Today" is empty every morning (gotcha 8 says what to send).
3. Confirm it renders: open the widget in dashboardbase, or — before the dashboard is imported, or with no account — paste the response into app.dashboardbase.com/validate and look at its Preview tab. If it doesn't, load `references/gotchas.md`.
4. Confirm the configured `refreshInterval` is realistic given upstream rate limits.

## Top 5 gotchas (full list: `references/gotchas.md`)

1. **Enum casing.** `"color": "success"` is invalid — use `"Success"`.
2. **Extra fields fail silently.** `additionalProperties: false` applies to the `data` payload — an unrecognised key inside `data` turns the render off. Strip them. The envelope level allows exactly `title`, `icon`, `hint`, `color`, `actions`, `data`, `tabs`, `filters`, `filtered`, and `alert`; a tab allows exactly `id`, `label` and `data`.
3. **Action URLs must be absolute HTTPS.** Relative URLs and `http://` are rejected.
4. **`datasets` is always an array.** Even single-series charts use `"datasets": [{ ... }]`. Multi-series is just multiple entries — see each chart widget's "Multiple series" section.
5. **`null` ≠ missing.** Most optional fields should be omitted rather than set to `null`. Returning `"color": null` may render differently from omitting `color`.

## Styling enums (authoritative — these are the only valid values)

| Used for | Values |
| --- | --- |
| `color` — badges, datasets, indicators | `Success`, `Warning`, `Danger`, `Blue`, `Green`, `Red`, `Yellow`, `Orange`, `Light`, `Dark`, `Gray`, `Gray1`, `Gray3`, or `Gray4` |
| `align` — text alignment | `Left`, `Center`, or `Right` |
| `size` — text and icon size | `S`, `M`, `L`, or `XL` |
| `icon` — on a badge or value | `ArrowUp`, `ArrowDown`, or `Star` |
| `fill` — badge fill style | `Solid`, `Clear`, `Outline`, or `Dot` |
| `actions[].type` | `link` |
| `alert.level` — **lowercase**, unlike the rest | `info`, `success`, `warning`, or `critical` |

---

*Skill generated at `2027-01-01T09:09:43Z` from the dashboardbase API contract.*
