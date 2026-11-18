# job-scan: python-jobspy as a parallel source

> Status: draft, pending review
>
> Scope: add a second posting source next to the job-alert emails. Each source runs on its own and hands its postings to a new **collect** function, which merges them and runs the rest of the pipeline. Neither source calls the other, and the Python app never reports back to the Node app.
>
> **Orange boxes with a thick border are new**; a dashed orange frame is a new app or function. Everything else exists today. The blue PYTHON and green NODE tags show which runtime each app uses.

## 1. Where it sits in the system

![The apps and what they share](images/jobspy-system.svg)

The Python scanner is its own Function App because one Flex Consumption app cannot mix the Node and Python runtimes. It holds no model keys and needs no reply: it writes its postings and a message and is done. `collect` is a third function in the existing Node app, like `evalReport`, so it reuses the pipeline code and the app's identity.

## 2. How a day runs

![How a day runs](images/jobspy-day.svg)

The two sources run at the same time and know nothing of each other. `collect` waits until every enabled source has posted its message, or until a deadline, and then runs with what is there, so a blocked or slow scrape cannot stop the day's report. A posting that arrives by email and by scrape is counted once at `dedupe` (same company and title fingerprint).

## 3. What is new, what changes

| Part | New or changed | Notes |
|---|---|---|
| `jobspy-scanner/` Python Function App | **new** | Timer. Scrapes one search per title × location, maps rows to postings, writes `postings/jobspy`, sends its queue message. Logs counts and errors only, never post content |
| `collect` function (Node, queue trigger) | **new** | Reads every source's file, merges, then runs the existing pipeline from `dedupe` to `report` |
| `postings` Blob container, `postings-ready` queue | **new** | One file per source per day; one message per finished source. Private, like the other containers |
| Deadline | **new** | If a source never reports, `collect` still runs once the deadline passes (a second timer, or a delayed queue message) |
| `daily` | changed | Stops after `validate`: writes `postings/mail` and sends its message instead of continuing |
| Row mapping (`postings/jobspy.ts`) | **new** | Columns to `Posting` in code; no extract call, so no tokens. Python or Node, decided when built |
| Terraform: Python Function App, identity, monitoring, container, queue | **new** | Copy of the Node module with `runtime_name = "python"`; written and validated, applied by CD |
| `[jobspy]` config table | **new** | Enabled, sites, results wanted, hours old |
| Source label | changed | `ziprecruiter` and `google` added; the evaluation email's source breakdown shows them with no other change |
| `short_no_mail` and `mark_seen` | changed | A day with no mail but jobspy rows must go on; `mark_seen` must not need a mail payload |
| CD workflow and smoke test | changed | Also deploys and checks the Python app and `collect` |

## 4. Risks and open points

- **The run now spans two functions.** The evaluation email and the run record expect one run; they must be written by `collect`, with the mail source's counts read from its file.
- **Waiting for sources.** The rule "all sources in, or the deadline" needs a small state row per day (which sources reported); the deadline time is a decision still open. It is kept simple on purpose for two sources; see section 5 for when to upgrade to Durable Functions.
- **Blocking.** Azure datacenter IPs are blocked or rate-limited by Indeed, LinkedIn and Glassdoor, and some sites' terms forbid scraping. Each site is switchable in config; zero rows is a warning. Fixed egress is the next step if it is bad, and is not in this plan.
- **Judge cost.** Scraped descriptions are long, so the judge's input per posting may grow. Checked on the first run against the current $0.03 a day.

## 5. Why a queue and a state row, and when to change it

`collect` waits with a Storage Queue message per source and one small state row per day. That is enough for two sources and adds no new service. The orchestration services were considered and not taken for now:

| Option | What it would give | Why not now |
|---|---|---|
| Service Bus | Topics, dead-letter queue, duplicate detection, ordering, delayed delivery | None of that is needed for "a source is done"; it is a new paid resource |
| Durable Functions | An orchestrator that starts tasks in parallel, waits for all with a timeout, and resumes after a crash | Fits "wait for all sources or a deadline", but only orchestrates functions within one runtime; the Node and Python apps would still talk through a queue. The Azure Functions plan already ruled it out for the run itself (a run takes minutes) |

**Upgrade path.** If more sources are added (more than the two now) or the waiting rules get complicated (per-source deadlines, retries, partial results), move the collecting to Durable Functions: a Durable orchestrator in the Node app that waits for one external event per source (the "source done" message) with a timer for the deadline. Each source's contract stays as it is: one file per source per day plus one message. Only `collect`'s waiting logic changes, not the sources and not the rest of the pipeline.

## 6. Out of scope

Proxies or fixed egress, changes to extract, the Flex service tier.
