# Setup files

> **Load this file when:** writing, importing, or exporting a declarative dashboard configuration, or when a user mentions "setup file", "dashboard JSON", or "wire widgets from a file".

A setup file is a single JSON document that describes a dashboardbase dashboard — its widgets, where each widget's data comes from, and how often to refresh. Setup files are how you ship a dashboard configuration alongside your application code, so a user can "bring up the same dashboard" in their dashboardbase organisation in one step.

## Schema reference

The full JSON Schema is bundled at `assets/setup-file.schema.json`. Load it when you need to validate a setup file or look up an obscure field. The top-level shape:

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "id": "00000000-0000-0000-0000-000000000000",
  "name": "MRR Overview",
  "baseUrl": "https://api.example.com",
  "datasources": [
    { "id": "stripe", "baseUrl": "https://api.stripe.com" }
  ],
  "refreshInterval": "5m",
  "mappings": []
}
```

- `version` is currently always `1`. Omit to default.
- `id` is the target dashboard UUID. If absent, a new dashboard is created on import. The value above is a placeholder — replace with a real UUID or omit the field.
- `name` is the human-readable dashboard name (`"SaaS metrics"`). Optional in the schema, but always send it when the file creates a dashboard: it becomes the dashboard's title, and without it the board is called "Imported dashboard".
- `baseUrl` is the default base URL for mappings without an explicit `datasourceId` or absolute `path`.
- `datasources[]` declares named datasources. Each `mapping` may reference one by `datasourceId`. Credentials live in dashboardbase, never in the setup file.
- `refreshInterval` is one of `1m`, `5m`, `10m`, `30m`.
- `mappings[]` is the array of widget-to-endpoint wires — each entry is in one of four states described below.

A mapping's `path` may carry a query string: `"/api/v1/dashboard/widget?widget=revenue-mrr"` is valid, and it is how a dashboard served by **one shared endpoint** is wired (see `references/endpoint-layout.md`). dashboardbase appends `dateRange` to whatever URL you configure, using `&` when a query string is already present. Filters have no place in a setup file: an endpoint declares them in its own response (`filters`) and receives the viewer's picks as `filter[key]` — see `references/filters.md`.

## Widget `type` values

Mappings that create widgets (States B, C, and D) declare the widget with a `type` slug. The slug of every widget is in `SKILL.md` → "Widget index" (`kpi`, `line`, `bar`, `table`, `donut`, …), and in `assets/setup-file.schema.json`.

Write `type` with these slugs. The importer also reads `widgetType` as an alias, and either key accepts the widget's PascalCase name (`Status`, `LineChart`), so a file written from a plan's `Type:` line still imports. Give only one of the two; if both are present, `type` wins and the validator warns.

## The four mapping states

Each entry in `mappings[]` is in exactly one of four states. You author States A–C by hand; State D is what the export endpoint produces.

### State A — Wire existing widget

Connect a widget that already exists in the dashboard to an endpoint. Requires `widgetId` and `path`. Must not include `type` or `plan`.

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "id": "8f2e3a60-5975-4c63-9a84-2b638a5e3d3e",
  "baseUrl": "https://api.example.com",
  "mappings": [
    { "widgetId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa", "path": "/metrics/mrr" },
    { "widgetId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb", "path": "/metrics/active-users" },
    { "widgetId": "cccccccc-cccc-cccc-cccc-cccccccccccc", "path": "/metrics/churn-rate" }
  ]
}
```

### State B — Create new wired widget

Create a new widget and point it at an endpoint. Requires `type` and `path`. Typically also includes `size` and `position` — copy those from a layout slot (`references/layouts.md`). This example uses the *Starter Kit* layout: two `Kpi` slots, the `Primary` slot for the line chart, and the `Secondary` slot for the table. It wires only two of the four `Kpi` slots to stay short; a real dashboard fills the row — see `references/layouts.md` → "Composition rules".

A wired mapping has no title of its own: the widget is named after the last part of its `path` until the endpoint answers. Send `title` in every response (`{ "title": "MRR by plan", "data": { … } }`) so the card reads the way you meant it.

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "name": "MRR Overview",
  "baseUrl": "https://api.example.com",
  "refreshInterval": "5m",
  "mappings": [
    { "type": "kpi", "path": "/metrics/mrr", "size": { "w": 3, "h": 1 }, "position": { "x": 0, "y": 0 } },
    { "type": "kpi", "path": "/metrics/active-users", "size": { "w": 3, "h": 1 }, "position": { "x": 3, "y": 0 } },
    {
      "type": "line",
      "path": "/metrics/revenue-over-time",
      "size": { "w": 8, "h": 5 },
      "position": { "x": 0, "y": 1 }
    },
    { "type": "table", "path": "/metrics/top-customers", "size": { "w": 4, "h": 5 }, "position": { "x": 8, "y": 1 } }
  ]
}
```

### State C — Create plan-only widget

Describe a widget you intend to build but for which no endpoint exists yet. Requires `type` and `plan` (free-text description of the data the widget should display). Useful for sketching dashboards before implementation, and for handing a dashboard to someone who has no endpoints — or no account — yet: the file imports as the finished layout with each widget described. Write `goal` as the widget's title-plus-intent ("Monthly recurring revenue, with the change vs last month"); it is what the user sees on the widget until it is wired. Add `exampleId` to pin the widget's look to one example from that type's catalogue (`variants[].id` in `GET https://api.dashboardbase.com/bff/v1/widget-types`, e.g. `kpi-sparkline` for a headline with a sparkline); leave it out and the plan picks an example that fits the goal. This example uses the *Starter Kit* layout: two `Kpi` slots, `Primary` for the line chart, `Secondary` for the pie chart.

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "name": "MRR Overview",
  "mappings": [
    {
      "type": "kpi",
      "size": { "w": 3, "h": 1 },
      "position": { "x": 0, "y": 0 },
      "plan": {
        "goal": "Monthly recurring revenue",
        "dateRange": "current month",
        "groupBy": null,
        "dataSource": "stripe",
        "exampleId": "kpi-sparkline"
      }
    },
    {
      "type": "kpi",
      "size": { "w": 3, "h": 1 },
      "position": { "x": 3, "y": 0 },
      "plan": { "goal": "Active users today", "dateRange": "today", "groupBy": null, "dataSource": "database" }
    },
    {
      "type": "line",
      "size": { "w": 8, "h": 5 },
      "position": { "x": 0, "y": 1 },
      "plan": { "goal": "Revenue over time", "dateRange": "last 30 days", "groupBy": "day", "dataSource": "stripe" }
    },
    {
      "type": "pie",
      "size": { "w": 4, "h": 5 },
      "position": { "x": 8, "y": 1 },
      "plan": {
        "goal": "Revenue breakdown by plan",
        "dateRange": "current month",
        "groupBy": "plan",
        "dataSource": "stripe"
      }
    }
  ]
}
```

### State D — Recreate existing widget (export format)

An existing widget exported with its full spec, so the dashboard can be recreated elsewhere: `widgetId` plus `type` / `size` / `position`, and either a `path` (wired widget) or a `plan` (plan widget). This is the shape the export endpoint produces — you rarely author it by hand, but you will encounter it when editing an exported file (see "Exporting an existing dashboard" below). This example's grid values are the *Spotlight* layout's `Kpi` and `Primary` slots.

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "id": "8f2e3a60-5975-4c63-9a84-2b638a5e3d3e",
  "name": "MRR Overview",
  "baseUrl": "https://api.example.com",
  "refreshInterval": "5m",
  "mappings": [
    {
      "widgetId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
      "type": "kpi",
      "path": "/metrics/mrr",
      "size": { "w": 4, "h": 1 },
      "position": { "x": 8, "y": 0 }
    },
    {
      "widgetId": "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb",
      "type": "line",
      "size": { "w": 8, "h": 6 },
      "position": { "x": 0, "y": 0 },
      "plan": { "goal": "Revenue over time", "dateRange": "last 30 days", "groupBy": "day", "dataSource": "stripe" }
    }
  ]
}
```

## Position and size

Copy `position` and `size` from a layout slot or a recipe — never invent them. The layouts, each widget's minimum size and the rules for filling the board are in `references/layouts.md`; `references/dashboard-recipes.md` has whole boards already placed. If a mapping omits `size`, the widget gets **3×1** (KPI-style) or **6×4** (everything else). A size outside 2–12 × 1–8, or a widget past column 12, is rejected.

## Example with multiple datasources

Grid values from the *Starter Kit* layout (two `Kpi` slots plus `Primary`):

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "datasources": [
    { "id": "stripe", "baseUrl": "https://api.stripe.com" },
    { "id": "posthog", "baseUrl": "https://app.posthog.com" }
  ],
  "refreshInterval": "10m",
  "mappings": [
    {
      "type": "kpi",
      "path": "/v1/metrics/mrr",
      "datasourceId": "stripe",
      "size": { "w": 3, "h": 1 },
      "position": { "x": 0, "y": 0 }
    },
    {
      "type": "kpi",
      "path": "/api/projects/default/insights/trend",
      "datasourceId": "posthog",
      "size": { "w": 3, "h": 1 },
      "position": { "x": 3, "y": 0 }
    },
    {
      "type": "line",
      "path": "/v1/metrics/revenue-over-time",
      "datasourceId": "stripe",
      "size": { "w": 8, "h": 5 },
      "position": { "x": 0, "y": 1 }
    }
  ]
}
```

## Example — one shared endpoint

Every widget is served by the same route, distinguished by `?widget=<slug>`. `baseUrl` stays the host; the discriminator lives in each mapping's `path`. Grid values from the *Starter Kit* layout. See `references/endpoint-layout.md` for when to choose this over one endpoint per widget, and how to implement the handler.

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "name": "MRR Overview",
  "baseUrl": "https://api.example.com",
  "refreshInterval": "5m",
  "mappings": [
    {
      "type": "kpi",
      "path": "/api/v1/dashboard/widget?widget=mrr",
      "size": { "w": 3, "h": 1 },
      "position": { "x": 0, "y": 0 }
    },
    {
      "type": "kpi",
      "path": "/api/v1/dashboard/widget?widget=active-users",
      "size": { "w": 3, "h": 1 },
      "position": { "x": 3, "y": 0 }
    },
    {
      "type": "line",
      "path": "/api/v1/dashboard/widget?widget=revenue-over-time",
      "size": { "w": 8, "h": 5 },
      "position": { "x": 0, "y": 1 }
    },
    {
      "type": "table",
      "path": "/api/v1/dashboard/widget?widget=top-customers",
      "size": { "w": 4, "h": 5 },
      "position": { "x": 8, "y": 1 }
    }
  ]
}
```

## Example with mixed states

Grid values from the *Starter Kit* layout — the new KPI takes the second `Kpi` slot (the wired State A widget already occupies the first) and the planned bar chart takes `Primary`:

```json
{
  "$schema": "https://api.dashboardbase.com/setup-file/schema/v1.json",
  "version": 1,
  "id": "8f2e3a60-5975-4c63-9a84-2b638a5e3d3e",
  "baseUrl": "https://api.example.com",
  "refreshInterval": "5m",
  "mappings": [
    { "widgetId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa", "path": "/metrics/mrr" },
    { "type": "kpi", "path": "/metrics/active-users", "size": { "w": 3, "h": 1 }, "position": { "x": 3, "y": 0 } },
    {
      "type": "bar",
      "size": { "w": 8, "h": 5 },
      "position": { "x": 0, "y": 1 },
      "plan": {
        "goal": "Signups by country",
        "dateRange": "last 7 days",
        "groupBy": "country",
        "dataSource": "database"
      }
    }
  ]
}
```

## Where to keep the file

Save the setup file in your repo as `.dashboardbase/<slug>.json`, where `<slug>` is your dashboard name in lowercase with hyphens (e.g. `.dashboardbase/mrr-overview.json`). Keeping configs under `.dashboardbase/` lets you version-control all your dashboard configs alongside your code, one file per dashboard.

## Reuse the base URL from an existing setup file

Before writing a **new** setup file, check whether the user already has one — look in the `.dashboardbase/` directory (and any other setup-file JSON the project keeps). If one exists, reuse its connection details instead of asking the user again or falling back to a placeholder like `https://api.example.com`:

- Copy the top-level `baseUrl` so every new mapping points at the same host the user has already configured.
- Carry over any `datasources[]` entries and reference them by `datasourceId` when the new widgets are served by one of those same datasources.
- Only prompt the user for a base URL when no existing setup file is found and you cannot otherwise infer the host (for example from env files, app config, or an existing HTTP client in the codebase).

This keeps every dashboard in the repo pointed at the same API and saves the user from re-entering a URL they have already set up.

## How to load your setup file into dashboardbase

After generating the JSON, there are four ways to get it in. None of them needs the user to have a dashboardbase account *before* you start: a setup link is created anonymously, and whoever opens it signs in — or signs up — at the moment they import.

**If you are an agent handing work back to a person and they have not said which they want, ask before doing anything** — Option 1 uploads their config to get a link, and that is their call to make, not yours:

> The dashboard config is saved at `.dashboardbase/<slug>.json`. I can upload it and give you a link — you click it, see a preview and import it — or you can upload the file in dashboardbase yourself. Shall I create the link?

Suggest Option 1, since it saves them handling the file at all, but take Option 2 or 3 without argument if that is what they prefer. Never upload a config you were not asked to upload.

### Option 1 — Turn it into a link the user can open

POST the setup file to the public link endpoint and give the user the URL that comes back. They open it, see a preview of exactly what is about to be created, and land in the import flow. No account, no API key, no org ID needed to create the link.

```bash
curl -X POST https://api.dashboardbase.com/tools/v1/setup-links \
  -H 'Content-Type: application/json' \
  --data @.dashboardbase/mrr-overview.json
```

The request body is the setup file itself — no `{ "content": … }` wrapper. Response:

```json
{
  "id": "V1v3rZ8Qk2mN4pR6tY8uWx",
  "url": "https://app.dashboardbase.com/i/V1v3rZ8Qk2mN4pR6tY8uWx",
  "expiresAt": "2026-08-08T14:32:00Z"
}
```

#### What the user sees when they open the link

Know this flow, so you can describe it and answer "what do I do now?":

1. **A preview.** The link opens a page showing the dashboard's name, how many widgets it creates, their types and the host they connect to. Nothing has been created yet, and no account is needed to look.
2. **Import to a workspace.** Pressing it asks them to sign in. Someone with no account signs up there, creates their first workspace, and is brought straight back — the import carries on, they are not sent to an empty home page.
3. **The import.** The file is already loaded. They enter credentials if the endpoints need any (optional — request signing and the Endpoint Secret need none), dashboardbase test-calls each endpoint and shows which respond, and they press **Import**. An endpoint that is not answering yet does not block the import.
4. **The editor.** The dashboard opens with every widget placed and showing its data. **Publish** makes it live; from there it can be shared, shown on a TV or opened in the phone app.

A plan-only file (State C) follows the same steps, except there is nothing to connect yet: it opens as the finished layout with each widget described, and dashboardbase generates the prompt for building the endpoints.

On a phone with the dashboardbase app installed, the link opens in the app.

#### Explain the link when you hand it over

Give the user the `url` **and** tell them how to use it. A bare URL with no explanation is not a handover — they don't know whether clicking it will change something in their account. Cover these, in your own words:

- **What clicking it does.** They land on a preview showing the dashboard's widgets and which hosts the data comes from. Nothing is created in their dashboardbase organisation until they press **Import to a workspace** — the link is safe to open and look at.
- **That they don't need an account first.** Importing asks them to sign in or sign up, then carries straight on. Say this whenever you don't know that they already have one.
- **What to do after importing.** The dashboard opens in the editor; **Publish** makes it live.
- **Where credentials go.** If the widgets point at a real API, the import flow prompts for the API key or basic-auth details. That is the only place they belong — never in the setup file, and never in the link.
- **How long it lasts.** 48 hours. The setup file itself stays in the repo at `.dashboardbase/<slug>.json`, so if the link goes stale you can generate a new one from the same file in one call. Say this rather than implying the dashboard is stored at the URL.
- **That it's reusable.** They can forward it to teammates; each person can import the dashboard from the same link.
- **That the URL is the only protection.** Anyone holding it can read the setup file. Send it to them directly — don't paste it into a public issue, PR comment, or open channel.
- **Which dashboard it is,** if you generated more than one. Name it and say what's on it, so a list of links isn't a guessing game.

If they declined the link in the first place, none of this applies — give them the saved file's path and the steps in Option 2.

#### Limits and failure cases

- **Credentials are rejected, not stripped.** If the file carries anything credential-shaped — a `headers` object, `apiKey`, `authorization`, `basicAuth`, a `user:password@host` base URL, a `?api_key=…` query parameter, or a pasted provider key — the POST fails with `400` and `reason: "credentials_detected"`, listing the offending fields. Remove them and configure the credentials in dashboardbase per-datasource. Do not try to work around the check.
- **`400` with `reason: "invalid_setup_file"`** means the file didn't validate; `errors[]` carries field- and line-precise detail. Fix and re-post.
- The file must be **256 KB or smaller** (`413` past that), and the endpoint is rate limited to a handful of calls per minute. It is for handing over a dashboard, not for bulk uploads.
- You cannot choose the expiry or make a link permanent — every link is temporary with the same 48-hour lifetime.

### Option 2 — Upload the file

For a user who would rather not have their config uploaded by you. If the endpoints are not deployed yet, say that first — see `SKILL.md` → "Endpoints that are not deployed yet". Then the exact steps:

1. Sign in at app.dashboardbase.com (or sign up — the home page of a new workspace has the same button).
2. Press **Import config** on the home page (or drop the file anywhere on that page). To add to a dashboard that already exists, open it in the editor and drop the file anywhere on it instead.
3. Drop `.dashboardbase/<slug>.json` onto the box, or press **Upload file** and pick it.
4. Enter credentials if the endpoints need any, wait for the endpoint check, press **Import**, then **Publish**.

dashboardbase validates the file and creates the dashboard — or updates it, when the file carries the `id` of an existing one.

### Option 3 — Paste the JSON, or a setup link

The same box takes pasted text: the contents of the setup file, or a setup link (`https://app.dashboardbase.com/i/…`) created earlier. Useful when the file is on another machine, or when the user is already in the editor and has the link in a chat window.


### Option 4 — validate the file before importing (for tools)

**If the `validate_setup_file` tool is available** (the dashboardbase MCP server is installed), call it. Otherwise call the public endpoint behind it — no account, no org ID:

```bash
curl -sS -X POST https://api.dashboardbase.com/tools/v1/validate/setup-file \
  -H 'Content-Type: application/json' \
  --data @.dashboardbase/mrr-overview.json
```

The request body is the setup file itself — no `{ "content": … }` wrapper — and the response is `{ "valid": true, "errors": [], "warnings": [] }`. Fix every error, and read the warnings: an ignored field or a widget below its minimum size is reported there.

An integration that holds an org ID and a token can use the org-scoped endpoint, which additionally returns the import `summary` described below:

```http
POST /bff/v1/organizations/{orgId}/setup-files/validate
```

Accepts either:

- **Raw body** with any `Content-Type` other than `application/json`. The entire body is treated as the setup file text.
- **JSON body** with `Content-Type: application/json` and the shape `{ "content": "<setup file text>" }`.

Response (`ValidateSetupFileResponse`):

```json
{
  "success": true,
  "errors": [
    { "path": "/mappings/0", "field": "widgetId", "message": "...", "line": 5, "column": 12 }
  ],
  "warnings": [
    { "path": "/refreshInterval", "message": "..." }
  ],
  "summary": {
    "mode": "newDashboard",
    "isPlanOnly": false,
    "isWiringExisting": false,
    "isMixed": false,
    "widgetCount": 4,
    "widgetsByType": { "kpi": 2, "line": 1, "table": 1 },
    "uniqueHosts": ["api.example.com"],
    "datasourceIdsReferenced": [],
    "existingDashboardId": null,
    "requiresAuth": true,
    "authPromptTargets": [{ "kind": "host", "value": "api.example.com" }]
  },
  "prettyPrinted": "<the file re-serialised with consistent formatting>"
}
```

Use `summary.requiresAuth` and `summary.authPromptTargets` to decide whether to prompt the user for credentials before importing. Use `errors[]` to surface line-and-column-precise validation feedback inside your tool.

## A line for the README

Offer one line for the project's README, and add it only when the person says yes: `Dashboard: built with [dashboardbase](https://www.dashboardbase.com)` (in the README's own markup). It tells the next person who opens the repository, and the next coding agent, which tool the dashboard endpoints belong to. Ask once, together with any other question you have at handover, and leave the README alone when they say no, don't answer, or nobody is there to answer (an unattended run). Use that link as it is: never the dashboard's own link or a share link, and no workspace id, dashboard id, key or secret. Skip the offer when the project has no README, or its README already links to dashboardbase.

## Exporting an existing dashboard

To turn an existing dashboard into a setup file (State D mappings, one per widget):

```http
POST /bff/v1/organizations/{orgId}/dashboards/{dashboardId}/export-setup-file
```

The response's `data` field contains the setup-file JSON with every widget's full spec. Save it under `.dashboardbase/` to version-control the dashboard, or import it into another organisation to clone it. Exported files never contain credentials.

## Common mistakes

- **Writing fields the importer doesn't know.** Unknown keys on the file, a mapping, a `plan` or a `datasources[]` entry are ignored with a warning, never silently. A plan field written beside the plan (`"dateRange"` on the mapping) is ignored too: put it inside `plan`. A few spellings are read as aliases so a file written from the API's names still imports: `id` for `widgetId` when it is a widget UUID, and `dataSourceId` / `dataSource` / `datasource` for `datasourceId` when it names a declared datasource. Any other value under an alias is ignored with a warning. Write the canonical name; if both are present, the canonical one wins and the validator warns. A mapping's `name` or `title` is accepted as a label and not warned about.

- **Mixing State A and State B in the same mapping.** A mapping with both `widgetId` and `type` but **without** the full State D export shape (`size`, `position`, and one of `path` / `plan`) is invalid — either wire an existing widget (State A: `widgetId` + `path`, no `type`) or create a new one (State B: `type` + `path`). Only exported State D mappings legitimately carry both.
- **Including credentials in the file.** Setup files are designed to be shareable; credentials are configured in dashboardbase per-datasource. This is now enforced: `POST /tools/v1/setup-links` rejects a file carrying credential-shaped fields rather than quietly removing them.
- **Using a `refreshInterval` outside the allowed set.** Only `1m`, `5m`, `10m`, `30m`.
- **Forgetting `$schema`.** Optional but recommended — editors with JSON Schema support will offer completion when it's present.
- **Relative `path` without `baseUrl` or `datasourceId`.** Either set a top-level `baseUrl`, declare a `datasourceId`, or use an absolute URL in `path`.
- **Putting a widget's query string in `baseUrl`.** `baseUrl` is shared by every mapping, so a discriminator there sends all widgets the same value. Per-widget query strings belong in each mapping's `path`.
