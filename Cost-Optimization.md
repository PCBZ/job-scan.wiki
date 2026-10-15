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

## Next

![Next steps: estimated saving a day](images/next-steps-saving.svg)

1. **Jev title-relevance screen**: score each title against `target_titles` before judge. Titles like "CNC Machinist" are judged today, only to score 0–15.
2. **Trim the judge's answer**: drop fields nothing reads, about 765 output tokens per posting today.
3. **Smaller model for extraction**: gpt-5.4-nano, if `eval:extract` holds up. Extraction can't use the cache: its shared prefix is about 925 tokens, under Azure's 1,024.
4. **Snap near-miss quotes** to the closest real resume line, instead of a repair.

A change should cut cost without raising first-pass problems, emptying the top picks, or filtering postings that should reach judge.

<sub>Prices per 1M tokens: gpt-5.4-mini $0.75 input, $0.075 cached, $4.50 output (Azure Retail Prices API, 2026-10); Jev $0.042 input, output free (secondary sources). The TPM wait (757 s on 10-15) is summed over four concurrent calls, so it exceeds the 6 m 39 s run; cached tokens still count towards TPM.</sub>
