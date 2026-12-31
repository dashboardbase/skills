# App builders: Lovable, Bolt, Replit, v0, Base44

> **Load this file when:** the project lives in an AI app builder (Lovable, Bolt, Replit, v0, Base44) rather than in a repository with a terminal — you are that builder's agent, or the user says the app was built in one.

The contract is the same as anywhere else: one read-only `GET` endpoint per widget (or one shared endpoint taking `?widget=<slug>`), verified with request signing. What differs is **where the code goes, what makes it live, which platform default blocks dashboardbase, and how the setup file gets to dashboardbase** when you have no shell.

The person is often not a developer. Decide what the project already answers, ask only what it cannot, and explain each step in plain words.

## What holds on every builder

- **dashboardbase calls the endpoint from its own servers**, never from a browser. No CORS setup, and nothing that needs a signed-in app user: the platform's own login in front of the endpoint turns every poll into a 401 or a login page.
- **Use the live, public address**, never a preview, editor or sandbox URL. Those change, sleep or sit behind a login.
- **Request signing is the default and needs no secret.** The verification key is a public key: paste it into the code as a constant. Build the signed message from the endpoint's **public address held as a constant**, never from the incoming request's host or scheme — behind these platforms' proxies the request often shows `http`, an internal host, or a path with a prefix removed (see `references/authentication.md`).
- **A real secret** (the Endpoint Secret, an API key for an upstream service) goes in the platform's secrets, never in code, never in the setup file, and never through the chat.
- **Say what makes it live.** These projects have a Publish or Deploy step instead of branches and pull requests. Name the button, and say when a change needs it pressed again.
- **Never say you ran, validated or tested something you could not.**

## Handing over the setup file without a shell

Lovable, Bolt and Base44 give you no terminal, so you cannot `curl` the validator or create a setup link, and a `.dashboardbase/` folder is out of the person's sight. Then:

1. Don't save the setup file in the project.
2. Print the whole final file in the chat as a `json` code block, with the base URL and paths you actually built.
3. Tell the person to copy it and paste it into dashboardbase: in the dashboard editor, **Generate AI prompt → "Paste or drop the output"**, or the import dialog for a new dashboard. dashboardbase calls every endpoint in it before connecting anything, so a mistake shows up there.
4. With request signing there is nothing else to enter. An API key or basic-auth password is entered in that same window.

Replit's agent and v0's sandbox have a shell: there, save the file under `.dashboardbase/`, validate it and offer a setup link as `references/setup-files.md` describes.

If the dashboardbase MCP tools are connected in the builder, use `import_setup_file` instead of the paste, with `allowUnreachable: true` while the endpoints aren't live yet.

## Lovable

Lovable projects come in two kinds. Look first and say which one this is.

**A project with `supabase/functions/` (React + Vite)** gets a Supabase Edge Function:

- One function for every widget, `supabase/functions/dashboardbase/index.ts` (Deno), answering `?widget=<slug>`. Base URL `https://<project-ref>.supabase.co/functions/v1`, path `/dashboardbase?widget=<slug>`. `<project-ref>` is `project_id` in `supabase/config.toml`, or in the Supabase URL the app already uses.
- **Turn JWT verification off for this function only** (`[functions.dashboardbase] verify_jwt = false` in `supabase/config.toml`). dashboardbase sends no Supabase JWT, so with it on Supabase answers 401 before your code runs. Add a code comment that the platform check is off on purpose and the signature check in the handler protects the endpoint.
- **The signed address has a prefix the function never sees.** dashboardbase signs `https://<project-ref>.supabase.co/functions/v1/dashboardbase`; inside the function the path is only `/dashboardbase`. Use `https://<project-ref>.supabase.co/functions/v1` as the origin and the path after it.
- Read the data with the service role key from the function's environment (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`): row-level security hides every row from an anonymous caller. Never expose that key to the frontend.
- **Supabase returns at most 1,000 rows per query and gives no error.** Count and sum in the database (`rpc`, `count: "exact"`) or page with `.range()`.
- Deploy the function yourself. It is live from then on; the Publish button publishes the site, not the function.

**A TanStack Start project (`src/routes/` with server routes, no `supabase/functions/`)** gets a server route in the app:

- One route at `/api/dashboardbase`, under `src/routes/api/`, written the way the project's other server routes are, with a `GET` handler answering `?widget=<slug>`. Base URL: the published address (`https://<name>.lovable.app` or the custom domain), path `/api/dashboardbase?widget=<slug>`.
- **It is live only after the person presses Publish**, and again after every change.
- It runs on Cloudflare Workers: read secrets inside the handler, not at the top of the file.
- The signed origin is the published address. If that changes (a renamed subdomain, a custom domain), the constant in the code and the base URL in dashboardbase change together.

Both runtimes verify Ed25519 with Web Crypto. You can call a deployed Edge Function with Lovable's function-testing tool: called without the dashboardbase headers it must answer with **your** 401. A 401 about a missing JWT comes from Supabase and means `verify_jwt` is still on.

## Bolt

- A project on Bolt Cloud's database (or its own Supabase) gets a **server function** — Bolt's name for a Supabase Edge Function, in `supabase/functions/<name>/index.ts`. Everything under Lovable's Edge Function applies: JWT verification off for this function, the `/functions/v1` prefix in the signed address, the service role key, the 1,000-row limit.
- **Deploy the server function yourself**, and again after every change. Publishing the site does not deploy it. Code waiting in a drafts folder is not live until the person approves it.
- The base URL is the function's own address, `https://<project-ref>.supabase.co/functions/v1`, not the site's `*.bolt.host` address.
- Secrets go in the Secrets tab under the project's database settings.
- A Next.js project gets a route handler instead (see v0).

## Replit

- Add the routes to the server the app already runs (Express, Flask, FastAPI, Next.js). A frontend-only app needs a small server first.
- **Publish as Autoscale or Reserved VM**: a Static deployment has no server. **Access must be Public**: any other setting puts a Replit sign-in in front of every request.
- Use the published address (`https://<name>.replit.app` or the custom domain), never the workspace's `.replit.dev` URL. Changes are live after publishing again.
- **The published app reads the production database; the workspace reads the development one.** Numbers seen while testing are development data.
- A secret must also be among the published app's secrets, and takes effect after publishing again.
- Behind Replit's proxy the server sees plain `http`, so take the signed origin from configuration.
- Python needs a package to verify Ed25519 (`cryptography` or `PyNaCl`); Node's built-in `crypto` does it.

## v0

- A Next.js app on Vercel: one App Router route handler per widget (`app/api/…/route.ts` exporting `GET`), on the Node.js runtime, where `node:crypto` verifies Ed25519.
- The handler must run on every request: send `Cache-Control: no-store`, and add `export const dynamic = "force-dynamic"` unless the project turns on `cacheComponents`, where Next.js rejects that export.
- **Nothing is live until the person presses Publish** (on a GitHub-connected project that merges a pull request). Use the production domain: preview deployments sit behind Vercel's sign-in and the sandbox URL disappears with the sandbox.
- A 401 or a sign-in page your code did not send means Vercel's Deployment Protection covers production too.
- Environment variables are set on the project for Production and apply after publishing again.

## Base44

- A backend function where the app's functions already live (`base44/functions/<name>/entry.ts`; `functions/<name>.js` in an older app), as a `Deno.serve` handler that answers `GET`, using web-standard APIs only. Backend functions must be enabled on the app. Use one shared function with `?widget=<slug>`.
- It answers on `https://<app>.base44.app/functions/<name>` — on that address even when the app has a custom domain, and only once the app is published. Base URL `https://<app>.base44.app/functions`, path `/<name>?widget=<slug>`.
- Build the signed message from that public address as a constant: `req.url` inside the function can carry an internal host.
- Read entities with the service role (`createClientFromRequest(req)`, then `base44.asServiceRole.entities`): there is no signed-in user.
- **A list is cut off without an error.** Pass an explicit `limit` and page through, or count and sum with the entity's `aggregate` where the SDK has it.
- Read a secret inside the handler. At the top of the file it can be empty.
- Base44's security check reports that anyone can run the function. That is expected; the signature check protects it. Tell the person.

## When a widget stays empty after publishing

| What dashboardbase shows | Usual cause on a builder |
| --- | --- |
| 401 from every widget, code never runs | The platform's own check answered: Supabase JWT verification still on, a non-public Replit app, Vercel Deployment Protection |
| 401 from your own check | The signed origin in the code isn't the public address dashboardbase calls (missing `/functions/v1`, `http` instead of `https`, an old subdomain) |
| 404 or a web page instead of JSON | The change isn't live (Publish not pressed, function not deployed), or the URL is the preview's |
| A number that is too low or zero | Row-level security hiding rows, a list cut at its row limit, or the development database on Replit |
