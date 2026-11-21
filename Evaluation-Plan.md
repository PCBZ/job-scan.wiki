# job-scan: Evaluation Plan

> Status: spike done ([#96](https://github.com/PCBZ/job-scan/issues/96)); offline evaluation moved from Foundry to TypeScript in GitHub Actions (§10)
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
| 4 | ~~**Alerts** on a quality drop~~: not planned, not worth the cost (about $0.50 per rule per month); the counts stay queryable in Application Insights | — | — | — | [#100](https://github.com/PCBZ/job-scan/issues/100) (closed) |
| 5 | **Tracing**: every node and model call, with prompts and answers | Hand-written OpenTelemetry spans around `ModelClient` and each graph node, exported to the existing Application Insights | TypeScript (app), `@azure/monitor-opentelemetry` | 2 | [#101](https://github.com/PCBZ/job-scan/issues/101) |
| 6 | **Offline evaluation**: score stored runs, per item and in aggregate | TypeScript evaluators (`score(item) → 0–1`) run by `npm run eval:runs` in a new **Evaluate** GitHub Actions workflow; results go to the job summary and an artifact | TypeScript (evaluators, script), GitHub Actions, Terraform (bootstrap: the workflow's identity and its read role) | 3 | [#102](https://github.com/PCBZ/job-scan/issues/102) |
| 7 | **Version comparison** before and after a prompt, model or scoring change | Replay stored inputs through both versions, then `eval:runs` scores both and prints the difference | TypeScript (replay + script) | 3 | [#103](https://github.com/PCBZ/job-scan/issues/103) |
| 8 | **Stability**: the same input gives the same picks | Replay an input twice; an evaluator scores top-pick overlap | TypeScript (evaluator, replay) | 3 | [#104](https://github.com/PCBZ/job-scan/issues/104) |
| 9 | **Weekly drift check** on the past week's runs | A weekly `schedule` trigger on the Evaluate workflow | GitHub Actions | 4 | [#105](https://github.com/PCBZ/job-scan/issues/105) |

Out of scope: correctness of recommendations (needs labels), and subjective quality (LLM-as-judge).

---

## 3. Architecture

```mermaid
flowchart LR
  APP["Daily run<br/>(Function App, TypeScript)"]
  RR[("Run records<br/>(Blob)")]
  AI["Application Insights<br/>traces · metrics"]
  EV["Evaluate workflow<br/>(GitHub Actions, eval:runs)"]
  OUT["Job summary<br/>+ results artifact"]
  TRG["weekly schedule / manual run"]

  APP --> RR
  APP --> AI
  TRG --> EV
  RR --> EV --> OUT
```

**Two loops:**
- **Every run (online)**: the app writes the runtime checks' counts to Application Insights, where they can be queried. No alerts: #100 was dropped as not worth its cost.
- **On demand or weekly (offline)**: the Evaluate workflow runs `eval:runs`, which scores stored run records and writes the scores, and any comparison between two sets of runs, to the job summary and an artifact.

**One language:** everything is TypeScript. The evaluators are deterministic rules, so they need neither a model nor a sandbox, and they share code with the runtime checks instead of copying them into Python (see §10 for why Foundry was dropped).

---

## 4. Run records (app, TypeScript)

At the end of each run, the app writes one JSONL file to a new **private** container, `run-records/<day>.jsonl`. Each line is a record of one kind:

| Record | Fields | Used by |
|---|---|---|
| `posting` | vendor, message id, the extracted fields, the message's cleaned text and links | verbatim fields, link/title, duplicates |
| `filtered` | posting, gate, reason | filter reasons |
| `pick` | posting, score, variant, fit and gap quotes, the chosen resume's text | quote checks, stability |
| `run` | first-pass problems per check and per vendor, repair rounds per loop, dropped rows, unresolved problems, tokens, latency, 429s, `throttledMs` | run-metric evaluators |

- **Privacy**: records hold real mail and resume text. They stay in our storage account, in our subscription, and never in the repo. The Evaluate workflow reads them on a runner but publishes only ids and numbers: the repo is public, so its job summaries, logs and artifacts can be read by anyone.
- **Retention**: a storage lifecycle rule deletes records after 90 days, matching the seen-message retention.
- **The `run` record's metrics** also go to Application Insights in the `daily: done` line, for the online loop.

New checks that the runtime doesn't make, computed in TypeScript and also stored per record:
- **Verbatim fields**: salary, location and posted age appear in the message text.
- **Link/title**: the chosen link's text matches the posting's title.
- **Duplicates**: no posting fingerprint repeats within a run.
- **Filter reasons**: every filtered posting has a non-empty reason that fits its gate.

---

## 5. Offline evaluation (TypeScript, GitHub Actions)

### Evaluators (`functions/src/eval/runs/*.ts`)
One `score(item) → number` (0–1) per evaluator, rules only:

| Evaluator | Item | Score |
|---|---|---|
| `verbatim_fields` | `posting` | Share of non-empty fields found verbatim in the message |
| `link_matches_title` | `posting` | 1 if the link text matches the title, else 0 |
| `filter_reason` | `filtered` | 1 if the reason is non-empty and fits the gate |
| `first_pass` | `run` | 1 − first-pass problems ÷ rows, per check |
| `repair_cost` | `run` | Decreases with repair rounds and repair tokens |
| `stability` | a pair of runs on the same input | Overlap of the top picks (Jaccard) |

### Running it
`npm run eval:runs -- <records…> [--against <records…>]`:
1. reads the chosen run records from Blob (or local files);
2. scores every item, then aggregates per evaluator, per vendor and per run;
3. prints a Markdown table and writes `results.json`; with `--against`, adds each score's change.

### The Evaluate workflow (`.github/workflows/eval.yml`)
- **Triggers**: `workflow_dispatch` (choose the runs, or two sets to compare) and a weekly `schedule` over the past seven days' records.
- **Auth**: OIDC into its own federated credential, which gives read-only access to the run-records container. It has no other roles, and CD's identity stays tag-only.
- **Output**: the Markdown table in the job summary, and `results.json` as an artifact (90-day retention), so weeks can be compared. Both carry only evaluator names, vendors, run and item ids, and scores, never record text: the repo is public, so anyone can read them. A test fails if an output row holds a string field other than those.
- **Cost**: no model calls; GitHub-hosted minutes only.

- **Comparing versions**: replay stored inputs through two versions (before and after a prompt, model or scoring change), record both, then run the workflow with `--against`.

---

## 6. Tracing

- **What**: OpenTelemetry spans for the run, each LangGraph node (with its repair turn) and each model call. A model call's span carries the deployment, tokens, latency, status and the prompt and answer.
- **How**: hand-written spans in `ModelClient` and around each node, exported by `@azure/monitor-opentelemetry`. Every model call already passes through `ModelClient`, so this is a few lines. Auto-instrumentation was ruled out in the spike: `@opentelemetry/instrumentation-openai` only patches openai `<7` (we use 7.28), and require-hook patching under ESM in the Functions worker can't be relied on.
- **Where**: exported to the existing Application Insights and viewed there. Prompts stay in our workspace (30-day default retention).
- **Done when**: one run's call tree, with every model call's prompt and answer, opens in the portal.

---

## 7. Online quality metrics

Each run's `daily: done` line carries ([#99](https://github.com/PCBZ/job-scan/issues/99)):
- rows extracted and dropped per vendor (their ratio is the misalignment rate);
- per loop: repairs, first-pass problems and unresolved problems;
- 429s, the SDK's retries included.

No alert rules (#100 was dropped as not worth its cost). The counts are in each run's `daily: done` line in Application Insights, to query when something looks off.

---

## 8. Infrastructure

| Piece | Where | Notes |
|---|---|---|
| `run-records` container + 90-day lifecycle rule | main stack (storage) | The app's identity already has Blob Data Owner on the group |
| Foundry resource + project | main stack (done in v0.1.5, [#106](https://github.com/PCBZ/job-scan/pull/106)) | The model account was upgraded in place to AIServices with project `job-scan-eval`. Not used by this plan after the spike; whether to keep it is an open question |
| The Evaluate workflow's identity: federated credential + Blob Data Reader on run records | bootstrap | Following #81: CD grants no roles. The operator's Foundry User role (#107) was only for the spike |
| Tracing exporter | app | No new resource |

---

## 9. Costs

| Item | Cost |
|---|---|
| Foundry resource / project | No fixed fee; unused |
| Offline evaluation | No model calls; GitHub Actions minutes |
| Tracing | Log Analytics gives 5 GB/month free, then $2.76/GB (Canada Central); one run's prompts and answers are ≈ 7 MB |
| Run records | A few MB a month in Blob storage |
| Replays for version comparison | Model tokens: ≈ $1–2 for a backlog-sized day at gpt-5.4-mini prices ($0.75 per 1M input, $4.50 per 1M output) |

Prices are list prices from the Azure Retail Prices API (USD, 2026-10).

---

## 10. Spike results ([#96](https://github.com/PCBZ/job-scan/issues/96), 2026-10-13)

1. **Terraform**: azurerm 5.8 changes an account's `kind` between `OpenAI` and `AIServices` in place, and `azurerm_cognitive_account_project` creates a project (`project_management_enabled` needs a system-assigned identity). Applied in v0.1.5: deployment, endpoint and roles unchanged. The built-in role once called Azure AI User is now **Foundry User**.
2. **JS SDK**: `@azure/ai-projects` 2.8.0 creates a code-based evaluator, creates an eval, runs it over inline JSONL, lists the output items and cleans up. It pins openai `^6`, so it couldn't share a package with the app (openai 7.28).
3. **Region**: Canada Central accepts batch evaluation runs, **but the code-evaluator sandbox never graded a row**. Every item returned "An error occurred during grading" after about 120 s, the sandbox's per-call limit. This happened for our evaluator and for Microsoft's own sample, with the documented `continuous` metric and `deployment_name` / numeric `pass_threshold` parameters. Other quirks: the JS sample declares `pass_threshold` with the wrong type, and a just-created evaluator can 404 for about 10 s.
4. **Tracing**: hand-written spans (§6). `@arizeai/openinference-instrumentation-openai` (openai `^7`) and `-langchain` (`@langchain/core ^1`) exist, but they depend on require hooks.
5. **Schedule**: GitHub Actions. Foundry's `beta.schedules` (Cron or Recurrence, `EvaluationScheduleTask`) only reruns an existing eval and can't gather the week's records first.

**Decision**: offline evaluation is TypeScript in a GitHub Actions workflow (§5). Because the evaluators are deterministic rules, Foundry added a Python copy of them, a separate package and a preview service, and gave nothing back except its portal view.

---

## 11. Phases

| Phase | Delivers | Depends on |
|---|---|---|
| 0. Spike ([#96](https://github.com/PCBZ/job-scan/issues/96)) | Section 10's answers (done) | — |
| 1. Run records + online metrics | Daily quality signal in the run records and logs | — |
| 2. Tracing | Per-call prompts and answers in Application Insights | — |
| 3. Evaluators + `eval:runs` + Evaluate workflow | Offline scoring and version comparison | Phase 1 |
| 4. Weekly schedule | Drift check on the past week's records | Phase 3 |

---

## 12. Risks

| Risk | Mitigation |
|---|---|
| Metrics without labels miss "wrong but well-formed" picks | Accept for now. A few minutes a week marking report picks useful or not would build a small labelled set later |
| Model nondeterminism blurs comparisons | Replay each input more than once when a change is close; compare distributions |
| Real mail and resumes in run records | Private container, 90-day lifecycle, our subscription only; never the repo |
| Record text leaking through the public repo's Actions output | `eval:runs` emits ids and scores only, enforced by a test; it never logs record content |

---

## 13. Open questions

- **Labels later?** Mark each report's picks useful or not, to measure correctness eventually.
- **Foundry project**: keep `job-scan-eval` (free, unused) for a later retry, or remove it and the operator's Foundry User role?

---

## Update, 2026-11-21: where to see a run's traces

The plan above is kept as written. Since v0.2.6 ([#207](https://github.com/PCBZ/job-scan/issues/207), [#208](https://github.com/PCBZ/job-scan/pull/208), [#209](https://github.com/PCBZ/job-scan/pull/209)), the traces can be opened in two places. Both read the same Application Insights data, kept for 30 days. Spans carry timings, tokens and status, never a prompt or an answer (OpenInference runs with inputs and outputs hidden, as the repo is public).

**Before the first look**: the bootstrap apply that gives you Log Analytics Reader (`terraform -chdir=infra/bootstrap apply`). Without it, both views show no data or an authorization error.

### In Microsoft Foundry: the Traces view

1. Open [ai.azure.com](https://ai.azure.com) with the **New Foundry** toggle on.
2. Open the project **`job-scan-eval`** (on the account `job-scan-openai-…` in `job-scan-rg`).
3. Go to **Build › Agents**, then the **Traces** tab at the top. Some portal versions list it under **Observability › Traces** instead.
4. Filter or search for the agent **`job-scan`**. A day shows as three traces: `daily run`, `jobspy run` and `collect run`.
5. Select a trace to step through its spans: the `node <name>` spans, and the model calls under them.

The connection lives on the Foundry account, not the project (azurerm has no project-level connection). If the view still offers **Connect**, the project doesn't read account connections, and #207's fallback applies: a project-level connection through `azapi`. If it is connected but no run is listed, the agent attributes (`gen_ai.agent.name` `job-scan`, a fixed UUID as `gen_ai.agent.id`) aren't the ones it keys on. The first run that carries them is 2026-11-22 at 15:00 UTC.

### In the Azure portal: Application Insights

The same spans, without the agent grouping:

1. Open the Application Insights resource **`job-scan-insights`** in `job-scan-rg`.
2. **Investigate › Search** (Transaction search): pick a `daily run`, `jobspy run` or `collect run` entry to open its end-to-end transaction, a timeline of every span. `collect run`'s links to the two source runs are listed on its details.
3. **Monitoring › Logs**, for queries. The evaluation email's latency table comes from the same table:

```kusto
AppDependencies
| where TimeGenerated > ago(2d)
| where Name in ("daily run", "jobspy run", "collect run")
| project TimeGenerated, Name, OperationId, DurationMs, Success
| order by TimeGenerated desc
```

Paste an `OperationId` into `AppDependencies | where OperationId == "<id>"` to list one run's node and model-call spans.
