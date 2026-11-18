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

## Update, 2026-11-18: what shipped

The plan above is kept as written. It shipped in v0.1.20 to v0.2.4 ([#177](https://github.com/PCBZ/job-scan/issues/177), [#202](https://github.com/PCBZ/job-scan/issues/202)); this section records where the build differs from it.

| Plan | What shipped |
|---|---|
| The scanner's timer fires a few hours before `daily` | Both timers fire at 15:00 UTC; `collect`'s wait covers the scan's longer run |
| `collect` waits with a state row per day; the deadline is open | No state row: `collect` re-queues the message with a 5-minute delay until every expected source (`mail`, `jobspy`) has handed over, and runs with what is there after 60 minutes. A marker blob per set of files stops the same day running twice |
| Rows are mapped to postings in code, with no extract call | Requirements and skills are only in the description, so scraped rows are read by the model. Until v0.2.3 the scanner read every row; from v0.2.4 the scanner calls no model and hands rows over unread (description cut to 6,000 characters), and `collect` reads only the rows left after the title and location gates, then runs the remaining gates with location checked again ([#205](https://github.com/PCBZ/job-scan/pull/205), [#206](https://github.com/PCBZ/job-scan/pull/206)) |
| `[jobspy]`: enabled, sites, results wanted, hours old | `titles`, `locations` (for the scan only), `sites`, `results_wanted`, `hours_old`, `concurrency`, `max_postings`, `country_indeed`, `fetch_descriptions` |
| Per-site scrape failures in the email, as a follow-up | Shipped: a Job boards table with rows scraped, silent searches, read, dropped, screened out and picks per board ([#181](https://github.com/PCBZ/job-scan/issues/181)) |
| The run spans two functions; the record must cover both | Each source has its own trace; `collect`'s links to them, and the run record lists every trace, so the evaluation email counts the whole run (v0.2.2) |

![collect as shipped in v0.2.4](images/jobspy-collect-shipped.svg)

![How collect waits for the sources](images/jobspy-collect-waiting.svg)

**Results** (first v0.2.4 run, 2026-11-18):

![Scraped rows the model reads, before and after v0.2.4](images/jobspy-rows-read.svg)

![Cost per judged posting, v0.2.0 to v0.2.4](images/cost-per-judged-v0.2.svg)
- The model read 50 of the 208 scraped rows (LinkedIn 191, Indeed 17); before v0.2.4 it would have read all 208.
- A day with jobspy costs $0.03–0.09, against $0.03 for a mail-only day (11-06), mostly judge, because about twice as many postings reach it. Per judged posting, v0.2.4 cost $0.00052 against v0.2.3's $0.00060 average. See [Cost Optimization, Round 10](Cost-Optimization).
- Blocking: one Indeed search came back empty on 11-18. Fixed egress is still the next step if a board stops answering.
