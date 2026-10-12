# job-scan: Evaluation Plan

> Status: draft, pending review
> Scope: measure how well the daily workflow does its job, from mail to report, and catch regressions before a release ships them.
> Related: [[Azure Functions Plan|Azure-Functions-Plan]] §3 (agentic workflow), §4 (model split).

---

## 1. Goal

Answer three questions with numbers instead of impressions:

1. **Is it right?** Are the postings extracted correctly? Do the right ones reach the top picks? Are filtered postings filtered for the right reason, and suspicious mail flagged?
2. **Did a change help?** For a prompt edit, a model swap or a scoring tweak, compare before and after on the same inputs.
3. **Is it drifting?** When a job board changes its alert layout, extraction quality drops quietly. Notice it.

What exists today, and what's missing:

| Today | Gap |
|---|---|
| Runtime checks in the graph (`validate`, `verify_judgements`, `verify_explanations`): deterministic, each sends failures back to the model | They gate one run; they don't score quality across runs |
| Live evals per component (`npm run eval:extract`, `eval:judge`, `eval:jev`) on synthetic fixtures | No end-to-end eval, no ground truth for "should this be a top pick", no history |
| `daily: done {…}` per run, with tokens per node and `throttledMs`; Azure OpenAI platform metrics | No view of each model call's prompt and answer |

---

## 2. Approach: four phases, each useful on its own

| Phase | What | Needs Foundry | Cost |
|---|---|---|---|
| **1. Tracing** | OpenTelemetry spans for every graph node and model call, exported to the existing Application Insights | No | ≈ $0: well inside Log Analytics' 5 GB/month free ingestion |
| **2. Dataset + code evaluators** | A labelled dataset of mail days; a harness that runs the real workflow on it and scores the output with deterministic evaluators; a results file per run, compared with a baseline | No | Model tokens only: ≈ $1–2 per full dataset run |
| **3. Foundry evaluation** | Upload each harness run to Microsoft Foundry as an evaluation run, adding LLM-judge evaluators (Rubric, Groundedness) and comparison in the portal | Yes | Judge tokens at our model's price: ≈ $0.20–0.30 per run |
| **4. Scheduled + continuous** | A scheduled dataset run to detect drift, and sampled scoring of production runs, with an Azure Monitor alert below a threshold | Yes | ≈ < $1/month at a few samples a day |

Phases 1 and 2 don't depend on Foundry. Stopping after them still gives traces and a regression score.

---

## 3. Phase 1: tracing

- **Instrumentation**: the Azure Monitor OpenTelemetry distro for Node, with spans for:
  - the run (`daily`);
  - each LangGraph node, carrying its loop turn for repair rounds;
  - each model call: model, deployment, input and output tokens, latency, status (429s included), and the prompt and response.
- **Export**: to the existing Application Insights. Foundry's tracing view reads the same data, and the docs list LangGraph among the supported frameworks.
- **Privacy**: prompts carry real mail and resume text, and they stay in our own Application Insights. Retention follows the workspace (30 days by default).
- **To verify in a spike first**:
  - which instrumentation packages cover LangGraph.js and the `openai` SDK under the Functions Node worker;
  - whether host.json's OpenTelemetry mode is needed;
  - how large the traces are.
- **Done when**: one run's full call tree, with each model call's prompt and answer, can be opened in the portal.

---

## 4. Phase 2: dataset and code evaluators

### Dataset
A **case** is one mail day: the fetched messages, the resume variants and the config profile. Labels:

| Label | Per | Used by |
|---|---|---|
| Expected rows (title, company, location, salary, link) | message | extraction accuracy |
| `should_recommend`: yes / no / either | posting | top-pick precision and recall |
| Expected gate and reason, when filtered | posting | gate correctness |
| `suspicious`: kind, or none | message | suspicious precision and recall |

- **Synthetic cases** (vendor layouts, an injection, a fee scam; the existing fixtures grow into these) live in the repo and can run in CI.
- **Real cases** come from captured production runs, labelled by hand, and stay **private**: a private blob container, never the public repo.

### Harness
`npm run eval:workflow` runs the real graph, with the real model and fake effects (no delivery, no state writes), over every case. It writes a results file: every node's output, the evaluator scores, tokens, latency and repair counts.

### Evaluators (code, deterministic)
| Evaluator | Measures |
|---|---|
| Extraction accuracy | Field-level match against expected rows; row recall; misaligned-row rate per vendor |
| Gate correctness | Expected gate and reason vs the actual ones |
| Top-pick precision@N / recall | `should_recommend` labels vs the picks |
| Grounding | Every fit, gap and suspicious quote appears in its source (already enforced at runtime; scored here as a rate) |
| Suspicious precision / recall | Flags vs labels |
| Efficiency | Tokens, latency, repair rounds and 429s per case |

- **Comparison**: each run is diffed against a stored baseline, by score and by case.
- **Done when**: one command scores the dataset and says which cases got better or worse than the baseline.

---

## 5. Phase 3: Microsoft Foundry evaluation

- **Resource**: a Foundry resource and project. Ours is an Azure OpenAI account (`kind = "OpenAI"`); Foundry needs an AI Services resource with a project. It goes in `infra/bootstrap` with its role assignments, following the split in #81. **To verify**: azurerm's support for the Foundry resource and project, and whether the existing deployment can serve as the judge.
- **SDK**: `@azure/ai-projects` (JavaScript, 2.8.0) exposes evaluations, evaluators and schedules, so the harness can create runs without Python.
- **Evaluators**:
  - Phase 2's code evaluators, as custom evaluators (preview);
  - **Rubric** (LLM judge, weighted criteria), for explanation quality: specific, honest about gaps, no overclaiming;
  - **Groundedness**, for fit and gap text against the posting and resume;
  - **Indirect Attack (XPIA)**, on the injection cases only, occasionally: whether the model acted on instructions in mail.
- **Done when**: two harness runs can be compared side by side in the Foundry portal.

---

## 6. Phase 4: scheduled and continuous

- **Scheduled evaluation**: the dataset runs weekly, and a drop below the baseline raises an Azure Monitor alert.
- **Continuous evaluation**: a few production runs a day get the LLM-judge evaluators. Ground truth isn't available for those, so the code evaluators don't apply.
- **Optional release gate**: CD runs the synthetic cases and stops a release below a threshold.

---

## 7. Costs

Prices are list prices from the Azure Retail Prices API (USD, 2026-10).

| Item | Price |
|---|---|
| Foundry resource / project | No fixed fee; usage only |
| Tracing, monitoring dashboards | No Foundry charge; Application Insights / Log Analytics apply |
| Log Analytics ingestion (Canada Central) | First 5 GB/month free, then $2.76/GB; retention beyond the free period $0.12/GB/month |
| Quality evaluators (LLM judge) | Our deployment's tokens, no surcharge: gpt-5.4-mini Global Standard is $0.75 per 1M input, $0.075 cached, and $4.50 per 1M output |
| Safety / red-teaming evaluators | $0.02 per 1K input ($20/1M), $0.06 per 1K output ($60/1M) |

For scale, 2026-10-12's first full run (a backlog) used 1.69M input and 0.13M output tokens, ≈ $1.86.

---

## 8. Risks

| Risk | Mitigation |
|---|---|
| Labels take effort, and a small dataset misleads | Start with synthetic cases plus a handful of labelled real days; grow from runs that went wrong |
| LLM-judge scores are noisy | Prefer code evaluators; calibrate judge rubrics against a few hand-scored cases; read the judge's reasoning |
| Real mail in traces and datasets | Traces stay in our Application Insights; real cases stay in private storage, never the repo |
| Many Foundry evaluators are preview (no SLA) | Phases 1–2 don't depend on them |
| Model nondeterminism blurs comparisons | Run each case more than once when a change is close; compare distributions, not single runs |

---

## 9. Open questions

- **Dataset source**: synthetic only, or real days too? How many real days, labelled by whom?
- **`should_recommend`**: yes/no only, or also "either", for postings that are fine but not top-5?
- **Cadence**: run the dataset per release, weekly, or both?
- **Release gate**: should CD block a release on the synthetic score?
- **Stopping point**: phases 1–2 only, or through Foundry (3–4)?
