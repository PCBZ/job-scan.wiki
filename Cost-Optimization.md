# job-scan: Cost Optimization

> What the daily run spends on Azure OpenAI (gpt-5.4-mini) and Jev, what changed it, and what's next. Figures are estimates at list prices from each run's record; the evaluation email after each run ([#127](https://github.com/PCBZ/job-scan/issues/127)) shows the same numbers daily.

## Result: $1.69 → $0.78 a day (−54%)

![Daily run cost by part, before and after](images/cost-by-part.svg)

The judge's full-price input almost disappeared: most of it is now cached, and fewer postings and repairs reach it. Its **output ($0.41, 52% of the run)** is now the largest cost. Extraction grew with the mail: 250 postings, up from 169.

![Judge cost per judged posting by run](images/judge-cost-per-posting.svg)

| Change | Release | Measured |
|---|---|---|
| [#112](https://github.com/PCBZ/job-scan/issues/112) Clear gaps on postings with no requirements, instead of repairing them | v0.1.7 | Judge first-pass problems 289 → 65 |
| [#115](https://github.com/PCBZ/job-scan/issues/115) Shared prompt prefix first, so Azure caches it | v0.1.8 | 83% of the judge's input cached |
| [#118](https://github.com/PCBZ/job-scan/issues/118) Jev screens the gates before judge | v0.1.8 | 21 postings skip judge, at $0.002 of Jev |

## Round 2: A1 and B1 ([#136](https://github.com/PCBZ/job-scan/issues/136))

![Round 2: estimated saving a day](images/round-2-saving.svg)

| Step | Sub-issue | How | Status |
|---|---|---|---|
| **A1** · Jev title screen | [#137](https://github.com/PCBZ/job-scan/issues/137) | A `title` gate in screen asks Jev whether the role is near `target_titles`; plainly unrelated postings skip judge | PR [#139](https://github.com/PCBZ/job-scan/pull/139). On 2026-10-15's 250 postings it filtered 69, all unrelated, and none of the last three runs' 15 top picks |
| **B1** · Shorter evidence | [#138](https://github.com/PCBZ/job-scan/issues/138) | The judge quotes the shortest verbatim phrase (3–15 words) instead of a whole resume line, and code restores the full line; the unused location and signal reasons go | To measure first on about 20 real postings: a synthetic sample saved only 11%, and one short phrase was paraphrased |

Not taken, and why:
- **A pre-rank that judges only the top K**: it never shows what it drops.
- **A smaller model** for extraction or thin postings: left for a later round.
- **Lower reasoning effort**: measured, the default already spends 0 reasoning tokens.
- **An extraction cache**: its shared prefix is about 925 tokens, under Azure's 1,024.

A change should cut cost without raising first-pass problems, emptying the top picks, or filtering postings that should reach judge.

<sub>Prices per 1M tokens: gpt-5.4-mini $0.75 input, $0.075 cached, $4.50 output (Azure Retail Prices API, 2026-10); Jev $0.042 input, output free (secondary sources). The TPM wait (757 s on 10-15) is summed over four concurrent calls, so it exceeds the 6 m 39 s run; cached tokens still count towards TPM.</sub>
