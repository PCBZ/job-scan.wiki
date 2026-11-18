# job-scan: python-jobspy as a parallel source

> Status: **shipped**, v0.1.20 to v0.2.4 ([#177](https://github.com/PCBZ/job-scan/issues/177), [#202](https://github.com/PCBZ/job-scan/issues/202)). This page started as the plan; it now describes what was built, and section 4 says where that differs from the plan.
>
> Scope: a second posting source next to the job-alert emails. Each source runs on its own and hands its postings to a **collect** function, which merges them and runs the rest of the pipeline. Neither source calls the other, and the Python app never reports back to the Node app.
>
> **Orange boxes with a thick border were new in this work**; a dashed orange frame is a new app or function. The blue PYTHON and green NODE tags show which runtime each app uses.

## 1. Where it sits in the system

![The apps and what they share](images/jobspy-system.svg)

The Python scanner is its own Function App because one Flex Consumption app cannot mix the Node and Python runtimes. It calls no model and needs no reply: it writes its postings and a message and is done. `collect` is a third function in the existing Node app, like `evalReport`, so it reuses the pipeline code and the app's identity.

## 2. How a day runs

![How a day runs](images/jobspy-day.svg)

Both timers fire at 15:00 UTC, and the two sources know nothing of each other. Each writes its file to the `postings` container and queues a message on `postings-ready`. `collect` runs once every expected source (`mail`, `jobspy`) has handed over. Until then it puts the message back with a 5-minute delay; after 60 minutes it runs with what is there, so a blocked or slow scrape cannot stop the day's report. A marker blob per set of files stops a second message from running the same day twice. A posting that arrives by email and by scrape is counted once at `dedupe` (same company and title fingerprint).

Scraped rows arrive unread: the board's title, company, location, salary and remote flag, plus the description cut to 6,000 characters. `collect` gates them on title and location first, then reads only the rows that are left with the model (one call each, for workplace, salary, requirements and skills), then runs the remaining gates, with location checked again now that the posting has been read (v0.2.4, [#205](https://github.com/PCBZ/job-scan/pull/205), [#206](https://github.com/PCBZ/job-scan/pull/206)).

## 3. What was built

| Part | New or changed | Notes |
|---|---|---|
| `jobspy-scanner/` Python Function App | **new** | Timer at 15:00 UTC. Scrapes one search per title × location, dedupes, caps at `max_postings`, maps rows to postings in code, writes `postings/jobspy`, sends its queue message. No model, no model keys. Logs counts and errors only, never post content, and its HTTP calls are not traced (the search URLs hold titles and locations) |
| `collect` function (Node, queue trigger) | **new** | Waits for the sources as in section 2, merges, then runs the pipeline from `dedupe` to `mark_seen` |
| Reading scraped rows in `collect` | **new** (v0.2.4) | `extract_postings` reads unread rows that passed the title and location gates; `screen_read` runs the remaining gates after. A failed read keeps the posting with no requirements and adds a warning |
| `postings` Blob container, `postings-ready` queue | **new** | One file per source per day; one message per finished source. Private, like the other containers |
| `daily` | changed | Stops after `validate`: writes `postings/mail` and sends its message |
| `[jobspy]` config table | **new** | `titles`, `locations` (replace `[profile]`'s for the scan only), `sites`, `results_wanted`, `hours_old`, `concurrency`, `max_postings`, `country_indeed`, `fetch_descriptions` |
| Source label | changed | `zip_recruiter` and `google` added |
| `short_no_mail` and `mark_seen` | changed | A day with no mail but jobspy rows goes on; `mark_seen` needs no mail payload |
| Tracing and the run record | changed | Each source has its own trace; `collect`'s links to them, and the run record lists every trace and the nodes in each that used tokens (v0.2.2), so the evaluation email counts the whole run |
| Evaluation email | changed | A Job boards table: per board, rows scraped, silent searches, read, dropped, screened out, picks ([#181](https://github.com/PCBZ/job-scan/issues/181)) |
| Terraform: Python Function App, identity, monitoring, container, queue | **new** | A copy of the Node module with `runtime_name = "python"`; written and validated here, applied by CD |
| CD workflow and smoke test | changed | Also deploys and checks the Python app and `collect` |

## 4. Where it differs from the plan

- **Waiting for sources** uses the queue itself, not a state row: `collect` re-queues the message with a delay until every source's file is in or the deadline passes, and a marker blob claims each set of files once. The deadline is 60 minutes.
- **Scraped rows are read by a model.** The plan mapped rows in code with no extraction. Requirements and skills are only in the description, so v0.2.0 to v0.2.3 had the scanner read every row with the model. v0.2.4 moved that read into `collect`, after the title and location gates, so a screened-out row costs nothing; on 2026-11-18 it read 50 of 208 scraped rows ([Cost Optimization, Round 10](Cost-Optimization#round-10-jobspy-rows-read-after-screening-v024-202)).
- **Both timers run at 15:00 UTC.** `collect`'s wait covers the scan's longer run.

## 5. Results and open points

- **Cost.** A mail-only day cost $0.03 (11-06). With jobspy a day costs $0.03–0.09, mostly judge, because about twice as many postings reach it. Per judged posting, v0.2.4 cost $0.00052 on its first day against v0.2.3's $0.00060 average.
- **Blocking.** On 11-18 LinkedIn returned 191 rows and Indeed 17, with one silent search. Datacenter IPs can be blocked or rate-limited, and some boards' terms forbid scraping. Each site is switchable in config, and the evaluation email counts silent searches per board. Fixed egress is the next step if a board stops answering.
- **Descriptions are long.** They are cut to 6,000 characters before the model reads them.

## 6. Why a queue and a marker, and when to change it

`collect` waits with a Storage Queue message per source and one marker blob per collected set. That is enough for two sources and adds no new service. The orchestration services were considered and not taken for now:

| Option | What it would give | Why not now |
|---|---|---|
| Service Bus | Topics, dead-letter queue, duplicate detection, ordering, delayed delivery | None of that is needed for "a source is done"; it is a new paid resource |
| Durable Functions | An orchestrator that starts tasks in parallel, waits for all with a timeout, and resumes after a crash | Fits "wait for all sources or a deadline", but only orchestrates functions within one runtime; the Node and Python apps would still talk through a queue. The Azure Functions plan already ruled it out for the run itself (a run takes minutes) |

**Upgrade path.** If more sources are added or the waiting rules get complicated (per-source deadlines, retries, partial results), move the collecting to Durable Functions: an orchestrator in the Node app that waits for one external event per source (the "source done" message) with a timer for the deadline. Each source's contract stays as it is: one file per source per day plus one message. Only `collect`'s waiting changes, not the sources and not the rest of the pipeline.

## 7. Out of scope

Proxies or fixed egress, and the Flex service tier.
