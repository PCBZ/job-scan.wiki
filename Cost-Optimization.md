# job-scan: Cost Optimization

> What the daily run spends on Azure OpenAI (gpt-5.4-mini and gpt-5.4-nano) and Jev, what changed it, and what's next. Figures are estimates at list prices from each run's record; the evaluation email after each run ([#127](https://github.com/PCBZ/job-scan/issues/127)) shows the same numbers daily.

## Result: $1.69 → $0.14 a day (−92%)

![Daily run cost by part, by run](images/cost-by-part.svg)

| | 10-13 · v0.1.6 | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 | 10-18 · v0.1.12 | 10-19 · v0.1.12 |
|---|---|---|---|---|---|---|
| Cost a day | $1.69 | $0.78 | $0.55 | $0.28 | $0.20 | $0.14 |
| Against 10-13 | — | −54% | −68% | −84% | −88% | −92% |

Four rounds, each read off the evaluation email after its release. The judge, on gpt-5.4-mini, is now $0.09 of the $0.14; extraction, once half the run, is $0.03. A day's mail varies (201 to 272 postings), so the per-posting charts below are the fairer comparison.

![Judge cost per judged posting, by run](images/judge-cost-per-posting.svg)

| | 10-13 · v0.1.6 | 10-14 · v0.1.7 | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 | 10-18 · v0.1.12 | 10-19 · v0.1.12 |
|---|---|---|---|---|---|---|---|
| Judge, per judged posting | $0.0138 | $0.0112 | $0.0053 | $0.0069 | $0.0022 | $0.0021 | $0.0018 |
| Against 10-13 | — | −19% | −62% | −50% | −84% | −85% | −87% |

## Round 1: cache, fewer repairs, Jev's gates

| Change | Release | Measured |
|---|---|---|
| [#112](https://github.com/PCBZ/job-scan/issues/112) Clear gaps on postings with no requirements, instead of repairing them | v0.1.7 | Judge first-pass problems 289 → 65 |
| [#115](https://github.com/PCBZ/job-scan/issues/115) Shared prompt prefix first, so Azure caches it | v0.1.8 | 83% of the judge's input cached |
| [#118](https://github.com/PCBZ/job-scan/issues/118) Jev screens the gates before judge | v0.1.8 | 21 postings skip judge, at $0.002 of Jev |

$1.69 → $0.78 (2026-10-15, v0.1.9).

## Round 2: A1 and B1 ([#136](https://github.com/PCBZ/job-scan/issues/136))

| Step | Sub-issue | How | Measured (2026-10-16, v0.1.10) |
|---|---|---|---|
| **A1** · Jev title screen | [#137](https://github.com/PCBZ/job-scan/issues/137), PR [#139](https://github.com/PCBZ/job-scan/pull/139) | A `title` gate asks Jev whether the role is near `target_titles`; plainly unrelated postings skip judge | 51 filtered on title; judged 118 → 58, about $0.32 a day less, at $0.003 of Jev |
| **B1** · Shorter evidence | [#138](https://github.com/PCBZ/job-scan/issues/138), PR [#141](https://github.com/PCBZ/job-scan/pull/141) | The judge quotes a 3–15 word phrase; code restores the whole line; location and signal drop their reasons | Output per call fell, but evidence misses rose 50 → 68 and each is a full repair call |

$0.78 → $0.55. The judge's cost per judged posting rose ($0.0053 → $0.0069): A1 left only relevant postings, which need more evidence, and the misses cost repairs.

## Round 3: why evidence missed, and one resume

![Judge first-pass evidence misses, by cause](images/evidence-misses.svg)

| | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 |
|---|---|---|---|
| Evidence misses | 50 | 68 | 13 |
| Against the run before | — | +36% | −81% |

Each of 2026-10-16's misses, classified locally against the resume text the run used (counts only): **two thirds quoted another resume variant**. With five variants in one prompt, the judge often quoted variant B's wording under variant A. That was already true with whole lines (45 of 50 on 10-15); B1 added the punctuation and paraphrase misses.

| Change | Release | Measured (2026-10-17, v0.1.11) |
|---|---|---|
| [#146](https://github.com/PCBZ/job-scan/issues/146), PR [#147](https://github.com/PCBZ/job-scan/pull/147) Evidence matches on words, ignoring punctuation | v0.1.11 | Punctuation misses 9 → 0 |
| One resume variant, `General/Resume.tex` (config) | v0.1.11 | Misses from another variant 46 → 0; judge input per call 8.2K → 3.4K tokens, output 465 → 130 |

$0.55 → $0.28. Judge first-pass problems 83 → 21, none unresolved; the run took 1m 31s, down from 4m 51s.

## Round 4: extraction on gpt-5.4-nano ([#148](https://github.com/PCBZ/job-scan/issues/148))

![Extraction cost per 1,000 postings, by run](images/extraction-per-1000.svg)

| | 10-13 · v0.1.6 | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 | 10-18 · v0.1.12 | 10-19 · v0.1.12 |
|---|---|---|---|---|---|---|
| Model | mini | mini | mini | mini | nano | nano |
| Extraction, per 1,000 postings | $0.52 | $0.53 | $0.51 | $0.52 | $0.15 | $0.16 |
| Against 10-13 | — | +2% | −2% | 0% | −71% | −69% |

Extraction copies fields from short, cleaned alert text into a fixed schema, and code checks every row against its message, so it doesn't need the judge's model. Its price per posting had not moved since the first run; moving it to gpt-5.4-nano cut it by about 70%, as the list prices ($0.20 / $1.25 per 1M input / output, against mini's $0.75 / $4.50) predicted. Judge and explain stay on mini, which code can't check: their levels move the ranking.

| Change | Release | Measured (2026-10-18 and 10-19, v0.1.12) |
|---|---|---|
| [#148](https://github.com/PCBZ/job-scan/issues/148), PR [#149](https://github.com/PCBZ/job-scan/pull/149) Extraction on gpt-5.4-nano: its own deployment on the model's default version (`gpt-5.4-nano-2026-03-17` answered both days); judge stays pinned | v0.1.12 | Extraction $0.14 → $0.03–0.04 a day |
| Evaluation prices read from the Azure Retail Prices API on each report, Jev's from config; the cost table has a row per model | v0.1.12 | The footer names each source; no price is written in code |

$0.28 → $0.14. What it cost in quality:

| | 10-17 (mini) | 10-18 (nano) | 10-19 (nano) |
|---|---|---|---|
| Extract first-pass problems | 1 | 4 | 8 |
| Unresolved, dropped rows | 0, 0 | 0, 0 | 0, 0 |
| Top picks | 5 | 5 | 3 |

Nine of the 12 extract problems are Glassdoor rows where the company still carries its rating ("3.7 ★"), which the prompt says to drop; nano sometimes keeps it. Code catches it, and one repair round fixes every row, on 10-19 four extra calls (under half a cent). The three picks on 10-19 are one day on a thinner mailbox (201 postings against 272), to watch rather than a finding.

## Next

- **The day now costs $0.14, about $4 a month.** The judge is two thirds of it. Its prompt cache hits 65%; warming the cache before the parallel calls could save a cent or two a day, so further cost work returns little.
- **Strip a company's rating in code**, which a rule can do exactly, instead of repairing it with the model: it would remove most of nano's extra extract problems.

Not taken, and why:
- **A pre-rank that judges only the top K**: it never shows what it drops.
- **A smaller model for judge**: its levels move the ranking and code can't check them.
- **Lower reasoning effort**: measured, the default already spends 0 reasoning tokens.
- **An extraction cache**: its shared prefix is about 925 tokens, under Azure's 1,024.
- **Parsing the alerts in code instead of extracting with a model**: Glassdoor, Indeed and LinkedIn use fixed templates, but the cleaned text has lost their structure, so it would mean keeping the HTML and writing a parser per vendor, with the model as fallback. It would save about $0.03 more a day.

A change should cut cost without raising first-pass problems, emptying the top picks, or filtering postings that should reach judge.

<sub>Prices per 1M tokens: gpt-5.4-mini $0.75 input, $0.075 cached, $4.50 output; gpt-5.4-nano $0.20, $0.02, $1.25 (Azure Retail Prices API, 2026-10; the evaluation email reads them from it on each report); Jev $0.042 input, output free (secondary sources, set in config). The figures above price each run's tokens at these. The TPM wait (757 s on 10-15) is summed over four concurrent calls, so it exceeds the 6 m 39 s run; cached tokens still count towards TPM.</sub>
