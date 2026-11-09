# job-scan: python-jobspy as a parallel source

> Status: draft, pending review
> Scope: add a second posting source next to the job-alert emails. python-jobspy scrapes Indeed, LinkedIn, Glassdoor, ZipRecruiter and Google and returns structured rows. In the same daily run it is its own branch, in parallel with the mail and resume branches.
> **Orange boxes with a thick border are new.** Everything else exists today.

## 1. Where it sits in the system

```mermaid
flowchart TB
  subgraph inputs [Inputs]
    direction LR
    gmail[(Gmail · IMAP<br/>job alerts)]
    github[(GitHub<br/>resume repo)]
    boards[(Job boards<br/>Indeed, LinkedIn, Glassdoor,<br/>ZipRecruiter, Google)]:::new
  end

  subgraph app [Azure Functions app · Node]
    direction LR
    daily["daily<br/>timer, 15:00 UTC"]
    adapter["fetch_jobspy<br/>HTTP client + row mapping"]:::new
    daily --> adapter
  end

  subgraph py [Azure Functions app · Python]:::newbox
    scan["jobspy-scanner<br/>HTTP trigger, python-jobspy"]:::new
  end

  subgraph apis [Model APIs]
    direction LR
    openai(["Azure OpenAI<br/>gpt-6-luna"])
    jev([Jev<br/>screen])
  end

  gmail --> daily
  github --> daily
  adapter -- "one call per title × location" --> scan
  boards --> scan
  scan -- "JSON rows" --> adapter
  daily --> openai
  daily --> jev

  classDef new fill:#fde68a,stroke:#d97706,stroke-width:3px,color:#111
  classDef newbox fill:#fffbeb,stroke:#d97706,stroke-width:2px,stroke-dasharray:5 3
```

The scanner is a separate Function App because one Flex Consumption app cannot mix the Node and Python runtimes. It holds no model keys and stores nothing: the Node app calls it and gets the rows back in the response.

## 2. Where it sits in the daily run

```mermaid
flowchart TB
  timer([timer, 15:00 UTC]) --> config[load config<br/>Blob, Key Vault]
  config --> fetch[fetch mail<br/>Gmail IMAP] & resumes[load resumes<br/>GitHub] & jobspy[fetch jobspy<br/>python-jobspy]:::new
  fetch --> extract[extract<br/>Azure OpenAI] --> validate[validate<br/>code]
  jobspy --> map[map rows to postings<br/>code, no model]:::new
  validate --> join((join)):::new
  map --> join
  join --> dedupe[dedupe<br/>Table Storage] --> gates[hard gates<br/>code] --> screen[screen<br/>Jev]
  screen & resumes --> judge[recall, judge, keep answers] --> rank[rank, explain] --> report[report, deliver, mark seen]

  classDef new fill:#fde68a,stroke:#d97706,stroke-width:3px,color:#111
```

The jobspy branch runs while the mail branch waits on its extract calls, so the scrape's time is hidden behind them. Both branches meet before `dedupe`, so a posting that arrives by email and by scrape is counted once (same company and title fingerprint).

## 3. What is new, what changes

| Part | New or changed | Notes |
|---|---|---|
| `jobspy-scanner/` Python Function App | **new** | HTTP trigger: one search in (title, location, sites, hours old), rows out. Logs counts and errors only, never post content |
| Terraform: Python Function App, identity, monitoring | **new** | Copy of the Node module with `runtime_name = "python"`; written and validated, applied by CD |
| Auth between the apps | **new** | Entra (managed identity); a function key in Key Vault if that is awkward on Flex |
| `fetch_jobspy` node and the join before `dedupe` | **new** | Fans out one call per title × location with a concurrency cap; a failed search yields no rows, never fails the run |
| Row mapping (`postings/jobspy.ts`) | **new** | Columns to `Posting` in code; no extract call, so no tokens |
| `[jobspy]` config table | **new** | Enabled, sites, results wanted, hours old, concurrency |
| Source label | changed | `ziprecruiter` and `google` added; the evaluation email's source breakdown shows them with no other change |
| `short_no_mail` and `mark_seen` | changed | A run with no mail but jobspy rows must go on; `mark_seen` must not need a mail payload |
| CD workflow and smoke test | changed | Also deploys and checks the Python app |

## 4. Risks

- **Blocking.** Azure datacenter IPs are blocked or rate-limited by Indeed, LinkedIn and Glassdoor, and some sites' terms forbid scraping. Each site is switchable in config; zero rows is a warning. Fixed egress (NAT or proxy) is the next step if it is bad, and is not in this plan.
- **Judge cost.** Scraped descriptions are long, so the judge's input per posting may grow. Checked on the first run against the current $0.03 a day.
- **Run time.** Python cold start plus the scrape, kept inside the 25-minute run budget by call timeouts and the concurrency cap.

## 5. Out of scope

Proxies or fixed egress, changes to extract, the Flex service tier.
