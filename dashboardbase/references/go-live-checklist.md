# Go-live checklist

> **Load this file when:** preparing a dashboardbase widget endpoint for production, before pointing real users at it.

Walk through this list before declaring the integration ready.

## Endpoint hosting

- [ ] Endpoint is reachable over `https://` (not `http://`) with a valid certificate.
- [ ] DNS is stable; the hostname will not change.
- [ ] No private-network or `localhost` URLs.
- [ ] No ngrok URLs left: the editor's **⋮ → Datasources** shows no **ngrok** marker, and `baseUrl` in `.dashboardbase/<slug>.json` is the deployed host (`references/local-development.md` → "Switch to the live URL").
- [ ] Endpoint responds in under 2 seconds p95, well under the 10-second hard timeout.

## Response correctness

- [ ] Response JSON validates against the widget's schema — via the `validate_widget_response` tool if it is available (pass the full response body), otherwise via `POST https://api.dashboardbase.com/tools/v1/validate/widget-response`.
- [ ] That holds for every `dateRange` value, and for a period or a database with no data in it.
- [ ] Every number follows the project's own definitions, where it has them: the period, the time zone and the accounts that never count.
- [ ] No extra fields outside the schema (`additionalProperties: false` will reject them).
- [ ] All enum values use exact case (`Success`, not `success`).
- [ ] Action URLs are absolute `https://`.
- [ ] Sort order is deterministic across polls.
- [ ] Non-finite numbers (`NaN`, `Infinity`) are converted before serialisation.

## Authentication

- [ ] Auth is enforced (recommended: verify the Ed25519 signature — see `references/authentication.md`).
- [ ] Exactly one mechanism is verified — the signature or the Endpoint Secret, not both.
- [ ] If verifying the signature: "Validate signature verification" in the datasource editor reports **verifying**. Signature failures are silent `401`s, so this is the only way to know before go-live.
- [ ] If verifying the signature: the committed public key matches the current one at `/keys/<workspace-id>.pem`, the clock-skew tolerance is at least 120 seconds, and `x-dashboardbase-signature-previous` is accepted so a rotation does not 401 the endpoint.
- [ ] If verifying the signature: the canonical message uses **your own configured origin**, not the inbound `Host` header.
- [ ] If verifying the signature: **no endpoint authorizes on a query parameter** — the query string is not covered by the signature.
- [ ] If one endpoint serves more than one workspace: the key is selected by the `x-dashboardbase-workspace` header, not by trying every trusted key in turn.
- [ ] If verifying the Endpoint Secret instead: both `x-dashboardbase-secret` and `x-dashboardbase-secret-previous` are accepted, and the value is stored in a secret manager or environment variable (`DASHBOARDBASE_ENDPOINT_SECRET`), not in committed config.
- [ ] If verifying the Endpoint Secret or an API key: with that variable unset, the endpoint returns `401`, not data.
- [ ] Endpoint returns `401` (not `302` redirect) on bad credentials.
- [ ] An unauthenticated request to the endpoint returns `401`, not data — confirm with the datasource "Test" in the editor.
- [ ] Key rotation procedure is documented.
- [ ] If the auth method changed or a method was added: every datasource pointing at this endpoint was updated and re-tested, not just the first one.
- [ ] Acceptance of the previous credential was removed only after those datasources were confirmed working.

## Refresh interval

- [ ] Configured `refreshInterval` (`1m` / `5m` / `10m` / `30m`) is realistic given upstream cost.
- [ ] Account for fan-out: how many dashboards point at this endpoint × poll rate ≤ upstream rate limit.
- [ ] Server-side cache in place if the underlying query is expensive.

## Reliability

- [ ] Endpoint has monitoring: latency, error rate, request volume.
- [ ] Alerting is wired for sustained `5xx` or response time over 2 seconds.
- [ ] Endpoint behaves predictably under load: rate limiting allows dashboardbase's poll rate.
- [ ] Database queries supporting this endpoint use indexed columns and are not expected to slow down with scale.

## Setup file

- [ ] If publishing a dashboard via setup file: the file validates — via the `validate_setup_file` tool if it is available (no org ID and no credentials needed), otherwise via `POST https://api.dashboardbase.com/tools/v1/validate/setup-file`.
- [ ] `refreshInterval` in the setup file matches upstream rate limits.
- [ ] Datasource baseUrls in the setup file are correct.
- [ ] No credentials in the setup file.

## Alerts (if used)

- [ ] The endpoint raises `alert` on the threshold **and clears it** when the metric is healthy.
- [ ] `alert.level` is lowercase, and `active` / `level` / `message` are all present.
- [ ] The message carries the observed value and the threshold, not just "high".
- [ ] Alerts are enabled on the widget in the dashboard editor — the endpoint alone does nothing.
- [ ] The dashboard is published; drafts are not polled for alerts.
- [ ] The people who should hear about it have alert notifications switched on.

## Events (if used)

- [ ] Webhook secret is stored in a secret manager.
- [ ] Sender is server-side only (never client-side).
- [ ] Deduplication is in place if the trigger source can retry.

## Documentation handover

- [ ] An operator can read your integration doc and answer: where is the endpoint, where is the secret, how do I rotate it, how do I know it's healthy, who's paged when it isn't.
