# job-scan: Cost Optimization

> What the daily run spends on Azure OpenAI (gpt-5.4-mini) and Jev, what changed it, and what's next. Figures are estimates at list prices from each run's record; the evaluation email after each run ([#127](https://github.com/PCBZ/job-scan/issues/127)) shows the same numbers daily.

## Result: $1.69 → $0.28 a day (−84%)

![Daily run cost by part, by run](images/cost-by-part.svg)

| | 10-13 · v0.1.6 | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 |
|---|---|---|---|---|
| Cost a day | $1.69 | $0.78 | $0.55 | $0.28 |
| Against 10-13 | — | −54% | −68% | −84% |

Three rounds, each read off the evaluation email after its release. Judge input and output, almost all of the first run's cost, are now $0.12 together; **extraction ($0.14, half the run)** is the largest part left.

![Judge cost per judged posting, by run](images/judge-cost-per-posting.svg)

| | 10-13 · v0.1.6 | 10-14 · v0.1.7 | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 |
|---|---|---|---|---|---|
| Judge, per judged posting | $0.0138 | $0.0112 | $0.0053 | $0.0069 | $0.0022 |
| Against 10-13 | — | −19% | −62% | −50% | −84% |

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

## Next

- **Extraction** is now half the run ($0.14, $0.08 of it output). Its shared prefix is about 925 tokens, under Azure's 1,024 for caching, so the lever is a shorter answer.
- **The 13 evidence misses left**: 6 not in the resume, 7 paraphrased.

Not taken, and why:
- **A pre-rank that judges only the top K**: it never shows what it drops.
- **A smaller model** for extraction or thin postings: left for a later round.
- **Lower reasoning effort**: measured, the default already spends 0 reasoning tokens.

A change should cut cost without raising first-pass problems, emptying the top picks, or filtering postings that should reach judge.

<sub>Prices per 1M tokens: gpt-5.4-mini $0.75 input, $0.075 cached, $4.50 output (Azure Retail Prices API, 2026-10); Jev $0.042 input, output free (secondary sources). The TPM wait (757 s on 10-15) is summed over four concurrent calls, so it exceeds the 6 m 39 s run; cached tokens still count towards TPM.</sub>
