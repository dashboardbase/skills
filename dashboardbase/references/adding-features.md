# Adding filters, notifications, View data, links or a date range

> **Load this file when:** a dashboard already exists and the user asks for a feature without saying exactly what: "add notifications", "add filters", "add View data", "add links", "make the date range work", "what else can it do?". Also right after a new board goes live, to offer the best next step.

These turn a board people look at into one they use. All are changes to endpoints that already work, and none needs a new widget. The hard part is not the code but choosing what to add, and the user's data decides that. So: **look first, suggest, wait, then build.**

If the dashboardbase MCP server is connected, `suggest_features` lists the widgets that fit each feature and the tool that adds it. It can't read the code, so steps 1 to 3 still apply.

## 1. Look

1. Read `.dashboardbase/*.json`: every widget, its type and its endpoint. No setup file? Find the handlers that return the response envelope.
2. Open each handler and the tables or API calls behind it. Note what it already supports: it reads `dateRange`, returns `alert`, declares `filters`, sends `actions`, answers `view=data` or `view=point`.
3. Read the project's own definitions (`metrics.md`, a glossary, the README) for targets and limits.

## 2. Find what fits

| Feature | Fits | Look for | Skip it when |
| --- | --- | --- | --- |
| **Filters** | A column several endpoints share, with a handful of values: plan, region, status, category. A yes/no. A long list worth searching. | How many widgets could follow it. Three or more: the whole board. One: `"scope": "widget"` on that widget. | The column is on one side of the data only, so most widgets would say "Not filtered" |
| **Notifications** | A number somebody would act on: status, errors, churn, a quota, a payment that failed, a day with no orders | A target or limit in the code or docs, and recent values, so the threshold is not passed every day | Nobody would do anything about it |
| **View data** | A total people will ask "which ones?" about: orders behind revenue, customers behind MRR | 4 to 7 columns, the identifying one first, and whether the rows hold personal data | The widget has no records behind it: a clock, a text |
| **Point details** | A chart whose points are made of records: signups on a day, orders in a category | The columns somebody would want for one point | The points are readings, not records: a temperature, a score |
| **Links** | A number that lives in another system: payments in Stripe, deals in a CRM, orders in the store's admin | The SDK, API host or admin route behind the handler, and the page to open next | There is no page to act on, or it opens without signing in |
| **Date range** | Every widget whose number covers a period | Handlers that ignore `dateRange` | The number is "right now": a balance, open tickets |

## 3. Suggest, then stop

Send **one** message with two to four concrete suggestions, the one you recommend first. Each names the widgets and the exact values, threshold or columns, all taken from what you just read. Then **end your turn**. Change no file before the answer.

"Add filters":

> Your customers and invoices both have a plan and a country, so I suggest:
> 1. **Plan** (Starter, Pro, Enterprise) for the whole board: MRR, Signups and Customers follow it. *Recommended*
> 2. **Country** as a picker, same widgets.
> 3. **Search** on the Customers table only.
>
> Uptime can't follow any of them. Which should I add? "1" is fine as an answer.

"Add notifications":

> These are the numbers worth a message:
> 1. **Failed payments**: warn at 5 a day, critical at 15. Last month's average was 2. *Recommended*
> 2. **Churn**: warn above 5%, the limit in `metrics.md`.
>
> Which ones, and are those levels right?

- Never ask the open question ("which filters do you want?"): the user can't see what the data supports, and you can.
- Say when a threshold is your guess rather than the project's.
- When nothing fits, say so and why, instead of adding something weak.
- The user already named the widget and the rule ("tell me when churn passes 5%")? Skip this step and build it. The same goes for "just pick what's best".

## 4. Build

Load the feature's own reference and change only what was picked:

- Filters: `references/filters.md`
- Notifications: `references/alerting.md`
- View data: `references/data-view.md`. The rows behind one point of a chart are a separate request: `references/point-details.md`
- Links: `references/modifying-endpoints.md` → "Adding a link"
- Date range: `SKILL.md` → "Request: the `dateRange` query parameter"

Then run the validation loop in `SKILL.md`: once without any new parameter, which must return what it returned before, and once with it.

## 5. Say what the user still has to do

Filters, View data, point details, links and the date range work as soon as the code is deployed. **Notifications don't:** the user also turns them on for that widget (`references/alerting.md` → "Side 2"). Say so, and name the widget.
