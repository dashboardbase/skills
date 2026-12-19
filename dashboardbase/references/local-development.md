# Local development with ngrok

> **Load this file when:** the endpoints run on the developer's machine (`localhost`) and the user wants a live dashboard before deploying, a widget on an ngrok URL stopped loading, or it is time to move a board from ngrok to the deployed API.

dashboardbase polls every endpoint from its own servers, so `http://localhost:3000` is unreachable — and private-network URLs are refused. **ngrok** gives your local server a public HTTPS URL that a widget can point at like any other. It is the tunnel dashboardbase supports: a datasource on an ngrok domain is recognised and marked as temporary, so it is one step to move onto the real URL later.

Don't write a stand-alone HTML dashboard to preview local data. Tunnel the endpoints and build the real board — it is the same board that goes live, with only the base URL changing.

## Step 1 — Start the tunnel

```bash
ngrok http 3000
```

Copy the `https://` forwarding URL ngrok prints, e.g. `https://abc123.ngrok-free.app`. That is the **base URL** — each widget's endpoint is that plus its path (`https://abc123.ngrok-free.app/widgets/mrr`).

**A free ngrok URL changes every time ngrok restarts.** Every ngrok account includes one static domain; use it so the board keeps working across restarts:

```bash
ngrok http 3000 --url=your-name.ngrok-free.app
```

## Step 2 — Make authentication work through the tunnel

Request signing covers the URL dashboardbase called, so while you develop that is the ngrok URL. Read your origin from the environment instead of hardcoding it, and set it per environment:

```bash
# .env.local
DASHBOARDBASE_ORIGIN=https://abc123.ngrok-free.app
```

```js
const ORIGIN = process.env.DASHBOARDBASE_ORIGIN; // never the inbound Host header
```

If the ngrok URL changes and the origin doesn't, every signature check fails — silently, as a `401`. The Endpoint Secret (`x-dashboardbase-secret`) does not depend on the URL at all, which makes it the simpler choice for a first local session. See `references/authentication.md`.

## Step 3 — Point the dashboard at the tunnel

- **Setup file:** set `baseUrl` to the ngrok URL and keep each mapping's path relative (`/widgets/mrr`). Import it as usual — see `references/setup-files.md`.
- **By hand:** paste the full ngrok URL of each endpoint into the widget's datasource in the editor.

What dashboardbase does with an ngrok URL:

- Each datasource on it carries an **ngrok** marker in the editor's **⋮ → Datasources**, with a banner offering the switch to a live URL.
- It sends `ngrok-skip-browser-warning: true` on every call, so ngrok's free-plan warning page never replaces your JSON.
- When a widget on ngrok fails, its error says the tunnel is the likely cause — ngrok stopped, or the laptop asleep — and offers the switch.

## Step 4 — Switch to the live URL

When the endpoints are deployed, the board moves in one step. In the dashboard editor, open **⋮ → Datasources** and press **Switch to live URL** in the ngrok banner:

1. **Current base URL** — the part of the ngrok URLs to replace. It starts as the tunnel's origin (`https://abc123.ngrok-free.app`); there is a chip per tunnel you used. Extend it with a path when the local server has a prefix the live API doesn't (below).
2. **Live base URL** — what replaces it, e.g. `https://api.example.com`. It may carry a path prefix of its own.
3. **Endpoints** — every datasource under the current base URL is listed with its new URL. Check them; edit any row whose live path is not simply the rebased one.
4. **Switch** moves them all at once — and every saved login under the same base URL — across every dashboard in the workspace. Each keeps the rest of its path and its query string.

The same switch moves a board from one ngrok URL to the next after a restart: enter the new ngrok URL as the live base URL.

### When the paths differ between local and live

Keep local and live paths identical where you can — then the switch is only a new origin, and nothing else changes. When they can't be:

| Local (ngrok) | Live | Current base URL → live base URL |
|---|---|---|
| `https://abc123.ngrok-free.app/widgets/mrr` | `https://api.example.com/widgets/mrr` | `https://abc123.ngrok-free.app` → `https://api.example.com` |
| `https://abc123.ngrok-free.app/widgets/mrr` | `https://api.example.com/dashboard/widgets/mrr` | `https://abc123.ngrok-free.app` → `https://api.example.com/dashboard` |
| `https://abc123.ngrok-free.app/api/widgets/mrr` | `https://api.example.com/widgets/mrr` | `https://abc123.ngrok-free.app/api` → `https://api.example.com` |
| `https://abc123.ngrok-free.app/api/widgets/mrr` | `https://mrr.example.com/v2/mrr` | the closest prefix, then edit that row's new URL |

Signing follows the URL dashboardbase calls, and that changes with the paths:

- The signed message is `METHOD|origin + path|timestamp`, where the path is the one **dashboardbase requested**. If a gateway or platform routes `https://api.example.com/dashboard/widgets/mrr` to a handler that sees `/widgets/mrr`, the stripped prefix belongs in the origin: `DASHBOARDBASE_ORIGIN=https://api.example.com/dashboard`. Otherwise the check fails with a silent `401` after the switch, though it passed over ngrok.
- Do the same locally if the local server sits behind a prefix the tunnel strips.

Then finish the move outside dashboardbase:

- Set `DASHBOARDBASE_ORIGIN` to the deployed origin (with any stripped prefix) in production.
- Update `.dashboardbase/<slug>.json`: `baseUrl` to the live base URL, and each mapping's path where the live path differs, so a re-import does not bring the ngrok URLs back.

## Handing over a board that runs on ngrok

Say so explicitly when you hand it over: the widgets only load while the developer's machine is awake and ngrok is running, and the board needs the switch above before anyone else relies on it. A setup link to an ngrok `baseUrl` works for a demo, not for production.
