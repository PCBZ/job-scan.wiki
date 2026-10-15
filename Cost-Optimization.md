# job-scan: Cost Optimization

> Status: results to v0.1.9; next steps proposed
> Scope: what the daily run spends on Azure OpenAI (gpt-5.4-mini) and Jev, what changed it, and what could lower it next.
> Source: each run's record in `run-records`, priced at list prices. Costs are **estimates**: Azure's bill arrives a day or more later. Since v0.1.9 the evaluation email after each run shows the same figures.
> Related: [[Evaluation Plan|Evaluation-Plan]], milestone [M6 · Evaluation](https://github.com/PCBZ/job-scan/milestone/6).

---

## 1. Result

**$1.69 → $0.78 a day (−54%)**, with as many emails to read and more postings extracted.

| Run | Release | Emails | Extracted | Judged | Filtered | Judge first-pass problems | Judge cost | Judge cost per judged posting | **Run cost** |
|---|---|---|---|---|---|---|---|---|---|
| 2026-10-13 | v0.1.6 (baseline) | 22 | 169 | 115 | 10 | 289 | $1.59 | $0.0138 | **$1.69** |
| 2026-10-14 | v0.1.7 | 39 | 237 | 140 | 16 | 65 | $1.56 | $0.0112 | **$1.71** |
| 2026-10-15 | v0.1.9 | 39 | 250 | 118 | 39 | 57 | $0.63 | **$0.0053** | **$0.78** |

Per judged posting, judging costs **62% less** than at the baseline. At this rate a month comes to about **$23**, down from about $51.

Prices: gpt-5.4-mini, Global Standard, per 1M tokens: $0.75 input, $0.075 cached input, $4.50 output (Azure Retail Prices API, 2026-10). Jev: $0.042 per 1M input, output free (secondary sources; TypeSafe publishes no pricing page).

---

## 2. What changed it

| Change | Issue / PR | Release | Effect |
|---|---|---|---|
| **Fewer judge repairs**: on a posting with no requirements, gaps are cleared instead of repaired. 85% of postings list none, so the model took gaps from the title or invented them, and each was rejected and the whole prompt resent | [#112](https://github.com/PCBZ/job-scan/issues/112) / [#113](https://github.com/PCBZ/job-scan/pull/113) | v0.1.7 | First-pass problems **289 → 65**; judge cost per posting −19% |
| **Prompt caching**: the judge prompt puts what every call shares (profile, resumes) first and the posting last, so Azure's automatic cache serves the shared prefix at a tenth of the input price | [#115](https://github.com/PCBZ/job-scan/issues/115) / [#116](https://github.com/PCBZ/job-scan/pull/116) | v0.1.8 | **83%** of the judge's input cached |
| **Jev screens the gates before judge**: location, seniority, keyword and sponsorship are yes/no questions for Jev, and a screened-out posting skips judge. The judge no longer answers gates, so its prompt and answer shrink | [#118](https://github.com/PCBZ/job-scan/issues/118): [#120](https://github.com/PCBZ/job-scan/issues/120), [#121](https://github.com/PCBZ/job-scan/issues/121), [#122](https://github.com/PCBZ/job-scan/issues/122) / [#126](https://github.com/PCBZ/job-scan/pull/126) | v0.1.8 | 21 postings screened out before judge (all location) at **$0.002** of Jev; judge output 112K → 90K |

How the problems were found: by reading the run records, not by a labelled set. The first record's judge problems, grouped by kind, pointed straight at #112 ([[Evaluation Plan|Evaluation-Plan]] §10).

---

## 3. Where the money goes now (2026-10-15, $0.78)

| Node | Input (cached) | Output | Cost | Share |
|---|---|---|---|---|
| judge | 1.20M (1.00M, 83%) | 90K | $0.631 | 81% |
| └ output | | 90K × $4.50/1M | **$0.406** | **52%** |
| └ input, uncached | 199K × $0.75/1M | | $0.149 | 19% |
| └ input, cached | 1.00M × $0.075/1M | | $0.075 | 10% |
| extract_postings | 77K (none cached) | 17K | $0.133 | 17% |
| explain | 10K | 0.8K | $0.012 | 2% |
| screen (Jev) | 58K | — | $0.002 | ~0% |

- **The judge's output is now the largest item**: about 765 tokens per posting, for three resume variants × three dimensions (level, evidence quote, gap), plus location, signal and unknowns.
- **Judging postings that plainly don't fit** still costs: titles like "Hearing Instrument Practitioner" or "CNC Machinist" are judged, then score 0–15.
- **70% of postings (176 of 250) list no requirements**, so most judgements rest on the title and place alone. Rank caps them at 70.
- **Extraction isn't cached**: its shared prefix (system prompt and schema, about 925 tokens) is under the 1,024 tokens Azure needs before it caches.
- **Time**: the run took 6 m 39 s. Its 757 s of TPM wait is summed over four concurrent calls, not wall time. Cached tokens still count towards the TPM budget, so caching cut cost but not the wait.

---

## 4. Next steps (proposed)

| # | Step | How | Estimated saving a day | Risk |
|---|---|---|---|---|
| 1 | **Jev title-relevance screen** | A Jev Score of each title against `target_titles` before judge; below a conservative threshold, filter with `title unrelated (Jev 0.9)` | Judge calls −30–40%: **$0.20–0.25** | A threshold set too high filters good postings; the report's Filtered-out list is the feedback |
| 2 | **Trim the judge's answer** | Drop the fields neither the report nor explain reads (e.g. the location and signal reasons), and cap unknowns | Judge output −20–30%: **$0.08–0.12** | Check every field's readers first |
| 3 | **Fewer judge repairs** | Snap a near-miss evidence quote to the closest real resume line in code (fuzzy match, with a similarity floor), instead of resending the prompt | **$0.03–0.05**, and faster | A loose floor matches the wrong line |
| 4 | **A smaller model for extraction** | Try gpt-5.4-nano on `eval:extract` first; switch only if first-pass problems don't rise | **$0.08–0.10**, pending nano's price | More misaligned rows |

Together these would take a day to roughly **$0.35–0.45**, about **$11–14 a month**. Step 1 first: it saves the most, and screen and Jev are already in place.

---

## 5. How to check a change

Each run's evaluation email ([#127](https://github.com/PCBZ/job-scan/issues/127)) has the run's tokens, cache share, estimated cost, judge first-pass problems, what Jev screened out, and a trend of the recent runs. A change should lower the cost without:

- raising first-pass problems;
- emptying the top picks;
- filtering postings that should have reached judge.
