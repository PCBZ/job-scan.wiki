# job-scan: Evaluation Plan

> Status: draft, pending review
> Scope: score the daily workflow's output, compare versions on the same inputs, and notice when quality drops.
> Related: [[Azure Functions Plan|Azure-Functions-Plan]] §3 (agentic workflow), §4 (model split).
> Tracking: [M6 · Evaluation](https://github.com/PCBZ/job-scan/milestone/6); spike [#96](https://github.com/PCBZ/job-scan/issues/96).

---

## 1. Goal and limits

### What this plan measures
Whether the output is **faithful, well-formed, stable and efficient**:
- **Faithful**: no field, quote or number that isn't in its source.
- **Well-formed**: rows stay aligned, links match their posting, there are no duplicates, and every filtered posting carries a reason.
- **Stable**: the same input gives the same picks.
- **Efficient**: tokens, latency, repair rounds and 429s.

### What it can't measure
- **Correctness of recommendations**: "should this posting have been a top pick?" needs labels, and there's no labelled dataset. The only labelled data is the synthetic extraction and suspicious-mail fixtures in the repo.
- **Subjective quality** ("is this explanation good?"): LLM-as-judge is out of scope by decision.

### What exists today
| Today | Gap |
|---|---|
| Runtime checks in the graph (`validate`, `verify_judgements`, `verify_explanations`). They gate one run: a failure goes back to the model, and what still fails is dropped or reported | Their results aren't kept, so first-pass quality and repair cost are invisible across runs |
| Component live evals on synthetic fixtures (`eval:extract`, `eval:judge`, `eval:jev`) | No evaluation of real runs, and no comparison between versions |
| `daily: done {…}`: tokens per node and `throttledMs`. Azure OpenAI platform metrics: tokens, requests, 429s | No per-call view of prompts and answers |

The runtime checks are gates, so re-running them on the final output always passes. The signal is in **what happened during the run**, not in the output that survived.

---

## 2. Features in this milestone

| # | Feature | Approach | Built with | Phase | Issue |
|---|---|---|---|---|---|
| 1 | **Run records**: each run's postings, filtered postings, picks and run metrics, kept for evaluation | The app writes one JSONL file per run to a private container, deleted after 90 days | TypeScript (app), Terraform (container, lifecycle rule) | 1 | [#97](https://github.com/PCBZ/job-scan/issues/97) |
| 2 | **Quality checks the runtime doesn't make**: fields copied verbatim, link matches title, no duplicates, every filter has a reason | Computed at the end of each run and stored in the run record | TypeScript (app) | 1 | [#98](https://github.com/PCBZ/job-scan/issues/98) |
| 3 | **Online quality metrics**: first-pass problems per check and vendor, repair rounds, dropped and unresolved rows, 429s | Logged in the `daily: done` line from the runtime checks' existing results | TypeScript (app) | 1 | [#99](https://github.com/PCBZ/job-scan/issues/99) |
| 4 | **Alerts** on a quality drop, e.g. a job board's layout change | Azure Monitor log alert rules on those metrics | Terraform | 1 | [#100](https://github.com/PCBZ/job-scan/issues/100) |
| 5 | **Tracing**: every node and model call, with prompts and answers | OpenTelemetry to the existing Application Insights, viewed there or in Foundry | TypeScript (app), OTel packages | 2 | [#101](https://github.com/PCBZ/job-scan/issues/101) |
| 6 | **Offline evaluation**: score stored runs, per item and in aggregate | Foundry code-based evaluators (`grade()` → 0–1), registered and run by a script | Python (`grade()` only), TypeScript (`@azure/ai-projects` script), Terraform (Foundry resource, project) | 3 | [#102](https://github.com/PCBZ/job-scan/issues/102) |
| 7 | **Version comparison** before and after a prompt, model or scoring change | Replay stored inputs through both versions, then evaluate both in Foundry | TypeScript (replay + script), Foundry | 3 | [#103](https://github.com/PCBZ/job-scan/issues/103) |
| 8 | **Stability**: the same input gives the same picks | Replay an input twice; an evaluator scores top-pick overlap | Python (`grade()`), TypeScript (replay) | 3 | [#104](https://github.com/PCBZ/job-scan/issues/104) |
| 9 | **Weekly drift check** on the past week's runs | Scheduled run of `eval:foundry` | GitHub Actions (or a Foundry schedule, per the spike) | 4 | [#105](https://github.com/PCBZ/job-scan/issues/105) |

Out of scope: correctness of recommendations (needs labels), and subjective quality (LLM-as-judge).

---

## 3. Architecture

```mermaid
flowchart LR
  APP["Daily run<br/>(Function App, TypeScript)"]
  RR[("Run records<br/>(Blob)")]
  AI["Application Insights<br/>traces · metrics"]
  AL["Alerts"]
  SC["eval:foundry<br/>(TypeScript script)"]
  FD["Microsoft Foundry<br/>Python evaluators · runs · compare"]
  TRG["GitHub Actions / operator"]

  APP --> RR
  APP --> AI --> AL
  TRG --> SC
  RR --> SC --> FD
```

**Two loops:**
- **Every run (online)**: the app writes its quality metrics to Application Insights, and alert rules fire on a drop. Nothing here depends on Foundry.
- **On demand or weekly (offline)**: `eval:foundry` scores stored run records with code-based evaluators in Foundry, and the portal compares runs before and after a change.

**Languages:**
- **Python**: only the `grade()` functions, because Foundry runs them in its own sandbox (Python only, no network, a fixed set of packages).
- **TypeScript**: everything else. That covers the run records, the metrics, registering evaluators (each `.py` file is submitted as `code_text`), uploading datasets and starting runs.

---

## 4. Run records (app, TypeScript)

At the end of each run, the app writes one JSONL file to a new **private** container, `run-records/<day>.jsonl`. Each line is a record of one kind:

| Record | Fields | Used by |
|---|---|---|
| `posting` | vendor, message id, the extracted fields, the message's cleaned text and links | verbatim fields, link/title, duplicates |
| `filtered` | posting, gate, reason | filter reasons |
| `pick` | posting, score, variant, fit and gap quotes, the chosen resume's text | quote checks, stability |
| `run` | first-pass problems per check and per vendor, repair rounds per loop, dropped rows, unresolved problems, tokens, latency, 429s, `throttledMs` | run-metric evaluators |

- **Privacy**: records hold real mail and resume text. They stay in our storage account and in our Foundry project, both in our subscription, and never in the repo.
- **Retention**: a storage lifecycle rule deletes records after 90 days, matching the seen-message retention.
- **The `run` record's metrics** also go to Application Insights in the `daily: done` line, for the online loop.

New checks that the runtime doesn't make, computed in TypeScript and also stored per record:
- **Verbatim fields**: salary, location and posted age appear in the message text.
- **Link/title**: the chosen link's text matches the posting's title.
- **Duplicates**: no posting fingerprint repeats within a run.
- **Filter reasons**: every filtered posting has a non-empty reason that fits its gate.

---

## 5. Foundry evaluation (offline)

### Evaluators (`functions/evaluators/*.py`)
One `grade(sample, item) -> float` per file, rules only:

| Evaluator | Item | Score |
|---|---|---|
| `verbatim_fields` | `posting` | Share of non-empty fields found verbatim in the message |
| `link_matches_title` | `posting` | 1 if the link text matches the title, else 0 |
| `filter_reason` | `filtered` | 1 if the reason is non-empty and fits the gate |
| `first_pass` | `run` | 1 − first-pass problems ÷ rows, per check |
| `repair_cost` | `run` | Decreases with repair rounds and repair tokens |
| `stability` | a pair of runs on the same input | Overlap of the top picks (Jaccard) |

### Running it
`npm run eval:foundry -- <records…>`:
1. registers or updates the evaluators from the `.py` files;
2. uploads the chosen run records as a dataset;
3. starts an evaluation run and prints the portal link.

- **Comparing versions**: replay stored inputs through two versions (before and after a prompt, model or scoring change), record both, and evaluate both. The portal shows them side by side.
- **Schedule**: a weekly GitHub Actions job evaluates the past week's records. A Foundry schedule (`beta.schedules`) is the alternative, to be checked in the spike.

---

## 6. Tracing

- **What**: OpenTelemetry spans for the run, each LangGraph node (with its repair turn) and each model call. A model call's span carries the deployment, tokens, latency, status and the prompt and answer.
- **Where**: exported to the existing Application Insights and viewed there or in Foundry's tracing view. Prompts stay in our workspace (30-day default retention).
- **Done when**: one run's call tree, with every model call's prompt and answer, opens in the portal.

---

## 7. Online quality metrics and alerts

From the `run` record, each run logs metrics such as:
- the misaligned-row rate per vendor;
- first-pass problem rate per check;
- repair rounds;
- dropped and unresolved counts;
- 429s.

Azure Monitor alert rules in Terraform fire on thresholds. For example, Glassdoor's misaligned rows above 20%, or any unresolved problem two days running, catches a job board's layout change the day it happens.

---

## 8. Infrastructure

| Piece | Where | Notes |
|---|---|---|
| `run-records` container + 90-day lifecycle rule | main stack (storage) | The app's identity already has Blob Data Owner on the group |
| Foundry resource + project | **to decide in the spike**: bootstrap or main | Today's model sits in an Azure OpenAI account (`kind = "OpenAI"`); Foundry needs an AI Services resource with a project. Either new, or an in-place upgrade in the portal, which isn't Terraform-managed |
| Roles for the operator and CI on the project | bootstrap | Following #81: CD grants no roles |
| Alert rules | main stack | Need an action group, for example email |
| Tracing exporter | app | No new resource |

---

## 9. Costs

| Item | Cost |
|---|---|
| Foundry resource / project | No fixed fee |
| Code-based evaluators | No model calls. Foundry still asks for a `deployment_name` to orchestrate the run |
| Tracing | No Foundry charge. Log Analytics gives 5 GB/month free, then $2.76/GB (Canada Central); one run's prompts and answers are ≈ 7 MB |
| Run records | A few MB a month in Blob storage |
| Replays for version comparison | Model tokens: ≈ $1–2 for a backlog-sized day at gpt-5.4-mini prices ($0.75 per 1M input, $4.50 per 1M output) |

Prices are list prices from the Azure Retail Prices API (USD, 2026-10).

---

## 10. Spike before building

Verify, without committing code, and write the results back here:
1. **Terraform**: azurerm's support for a Foundry resource and project, and whether the existing gpt-5.4-mini deployment can serve as `deployment_name`.
2. **JS SDK**: `@azure/ai-projects` can create a code-based evaluator (`definition.type = "code"`, `code_text`), upload a dataset and start a run. If it can't, the orchestration script falls back to Python, and the `grade()` files don't change.
3. **Region**: Canada Central supports evaluation runs.
4. **Tracing**: which OpenTelemetry instrumentation covers LangGraph.js and the `openai` SDK in the Functions Node worker.

---

## 11. Phases

| Phase | Delivers | Depends on |
|---|---|---|
| 0. Spike ([#96](https://github.com/PCBZ/job-scan/issues/96)) | Section 10's answers | — |
| 1. Run records + online metrics + alerts | Daily quality signal and alerts, with no Foundry needed | — |
| 2. Tracing | Per-call prompts and answers in the portal | Spike 4 |
| 3. Foundry evaluators + `eval:foundry` | Offline scoring and version comparison in the portal | Spikes 1–3, phase 1 |
| 4. Weekly schedule | Drift check on the past week's records | Phase 3 |

---

## 12. Risks

| Risk | Mitigation |
|---|---|
| Metrics without labels miss "wrong but well-formed" picks | Accept for now. A few minutes a week marking report picks useful or not would build a small labelled set later |
| Foundry custom evaluators and schedules are preview (no SLA) | The online loop (phase 1) doesn't depend on Foundry |
| Model nondeterminism blurs comparisons | Replay each input more than once when a change is close; compare distributions |
| Real mail and resumes in run records | Private container, 90-day lifecycle, our subscription only; never the repo |
| Python and TypeScript drift on shared rules | Rules live in TypeScript; the Python `grade()` functions only turn stored results into scores, except the few rules that read text directly, like `verbatim_fields` |

---

## 13. Open questions

- **Labels later?** Mark each report's picks useful or not, to measure correctness eventually.
- **Alert thresholds**: which metrics, and what values?
- **Schedule**: GitHub Actions or a Foundry schedule?
- **Foundry resource**: new, or upgrade the existing Azure OpenAI account?
