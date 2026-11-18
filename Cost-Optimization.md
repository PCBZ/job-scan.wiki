# job-scan: Cost Optimization

> What the daily run spends on Azure OpenAI (gpt-6-luna; before v0.1.19 gpt-5.6-luna and gpt-5.4-nano) and Jev, what changed it, and what's next. Figures are estimates at list prices from each run's record; the evaluation email after each run ([#127](https://github.com/PCBZ/job-scan/issues/127)) shows the same numbers daily.

## Result: $1.69 → $0.03 a day (−98%)

![Daily run cost by part, by run](images/cost-by-part.svg)

| | 10-13 · v0.1.6 | 10-15 · v0.1.9 | 10-16 · v0.1.10 | 10-17 · v0.1.11 | 10-18 · v0.1.12 | 10-19 · v0.1.12 |
|---|---|---|---|---|---|---|
| Cost a day | $1.69 | $0.78 | $0.55 | $0.28 | $0.20 | $0.14 |
| Against 10-13 | — | −54% | −68% | −84% | −88% | −92% |

Ten rounds, each read off the evaluation email after its release. The first chart and table stop at 10-19, after round 4; the chart after the second table carries on to 11-06 (rounds 5 to 9, which are below), and the mail-only day cost $0.03 on 11-06: everything runs on one gpt-6-luna deployment ($0.02) plus Jev ($0.003). A day's mail varies (201 to 288 postings), so the per-posting charts are the fairer comparison. From v0.2.0 a second source, python-jobspy, scrapes job boards and about doubles the postings judged, so a day now costs $0.03–0.09 depending on how many reach judge; Round 10 reads it per judged posting.

| | 10-19 · v0.1.12 | 10-20 · v0.1.12 | 10-21 · v0.1.12 | 10-22 · v0.1.12 | 10-24 · v0.1.13 | 10-25 · v0.1.15 | 10-26 · v0.1.15 |
|---|---|---|---|---|---|---|---|
| Postings in | 201 | n/a | 271 | 273 | 288 | 279 | 249 |
| Cost a day | $0.14 | $0.16 | $0.18 | $0.19 | $0.19 | $0.11 | $0.11 |
| Against 10-13 | −92% | −91% | −89% | −89% | −89% | −93% | −93% |

![Daily run cost since 10-19, by setup](images/cost-since-10-19.svg)

After 10-19 the day drifted up to $0.19 as the mail grew (201 postings on 10-19, 271–273 from 10-21): on 10-21, extraction on nano was $0.04 and judge plus explain on mini $0.13. Round 6 is what brought it down.

### By release

A release is the unit that changed something, so this reads each one's days together (a day's mail varies, a release's average evens it out).

| Release | Days | Cost a day | Against the release before | Judged | Judge first-pass problems | Judge cached share | What it changed |
|---|---|---|---|---|---|---|---|
| v0.1.6 | 10-13 | $1.69 | — | n/a | 289 | n/a | The first run |
| v0.1.9 | 10-15 | $0.78 | −54% | 118 | 57 | 83% | Round 1 |
| v0.1.10 | 10-16 | $0.55 | −29% | 58 | 83 | 79% | Round 2 |
| v0.1.11 | 10-17 | $0.28 | −49% | 53 | 21 | 65% | Round 3 |
| v0.1.12 | 10-18 to 10-22 (5) | $0.17 | −39% | 49–69 | 8–17 (average 13) | 56–65% | Round 4: extraction on nano |
| v0.1.13 | 10-23, 10-24 | $0.19–0.20 | +12% | 61 | 33, 40 | 56–57% | Round 5: judge answers kept in Cosmos DB; the mail grew and its first day only filled the cache |
| v0.1.15 | 10-25 to 10-27 (3) | $0.12 | −40% | 51–60 | 2–5 | 5–10% | Round 6: judge and explain on gpt-5.6-luna |
| v0.1.16 | 10-28 | $0.11 | −8% | 60 | 5 | 94% | Round 7: explicit prompt-cache breakpoint; cache writes and reasoning tokens in the email |
| v0.1.17 | 10-29 | $0.08 | −27% | 74 (8 reused) | 6 | 93% | Round 8: `reasoning_effort` none on luna |
| v0.1.18 | 10-31 to 11-05 (6) | $0.06–0.07 | no change intended | 51–64 | 1–5 | 90–96% | A gpt-6-luna deployment added, not called yet; its days are v0.1.17's settings on a varying mailbox |
| v0.1.19 | 11-06 | $0.03 | −57% | 50 (18 reused) | 1 | 92% | Round 9: extract, judge and explain on gpt-6-luna |
| v0.2.0 | 11-12 | $0.04 | not comparable | 88 | 25 | 90% | python-jobspy as a second posting source; the scanner's own extraction not yet in the email |
| v0.2.1 | 11-13 | $0.03 | not comparable | 78 | 15 | 89% | The jobspy scan's own search locations; scanner still not counted |
| v0.2.2 | 11-14 | $0.09 | first day with the scanner counted | 119 | 24 | 90% | One evaluation across a run's traces |
| v0.2.3 | 11-15 to 11-17 (3) | $0.03–0.07 | — | 62–107 | 8–39 | 88–90% | Scanner extraction without reasoning or stray cache writes |
| v0.2.4 | 11-18 | $0.06 | −13% per judged posting | 116 (10 reused) | 24 | 92% | Round 10: jobspy rows read after screening |

v0.1.6's 289 is the figure Round 1 starts from; v0.1.7 and v0.1.8 have no row of their own, as 10-15 was the first full day after both.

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

## Round 5: the judge's answers kept in Cosmos DB ([#150](https://github.com/PCBZ/job-scan/issues/150), [#151](https://github.com/PCBZ/job-scan/pull/151))

A posting that comes back in a later run (a repeat, or one the judge has already seen with the same resumes and profile) reuses its earlier judgement instead of paying for another call. The key is a hash of the exact request, minus the posting's age, so a changed resume or profile asks again.

| | 10-23 · v0.1.13 | 10-24 · v0.1.13 | 10-25 · v0.1.15 | 10-26 · v0.1.15 |
|---|---|---|---|---|
| Judged | 61 | 61 | 51 | 55 |
| Reused from the cache | 0 | 9 | 15 | 13 |
| Sent to the model | 61 | 52 | 36 | 42 |

The first day (10-23) filled it. After that 15–30% of the judged postings are reused, worth about $0.02–0.04 a day at mini's price per posting; it is a smaller saving than the model change, and it holds whichever model judges.

## Round 6: judge and explain on gpt-5.6-luna ([#156](https://github.com/PCBZ/job-scan/issues/156), [#158](https://github.com/PCBZ/job-scan/issues/158))

The cache and the gap clearing left about $0.03 a day on the table, so the next saving was the price itself. gpt-5-mini was the first choice and failed on deploy: Canada Central's Global Standard has only gpt-5.1 and later models, so v0.1.14's apply was refused. gpt-5.6-luna is there, at $0.20 / $1.20 per 1M input / output against mini's $0.75 / $4.50, and v0.1.15 runs judge and explain on it at Azure's own defaults (no pinned version, no reasoning setting). Extraction stays on nano.

| | 10-22 · mini | 10-23 · mini | 10-24 · mini | 10-25 · luna | 10-26 · luna |
|---|---|---|---|---|---|
| Judge + explain, a day | $0.13 | $0.15 | $0.14 | $0.06 | $0.07 |
| Per posting sent to the model (est.) | about $0.0027 | about $0.0025 | about $0.0027 | about $0.0017 | about $0.0017 |
| Judge first-pass problems | 11 | 33 | 40 | 3 | 2 |
| Unresolved | 0 | 0 | 1 | 0 | 0 |
| Judge call p50 | 1.5 s | 1.5 s | 1.5 s | 5.2 s | 6.0 s |
| Run time | 2m 44s | 2m 3s | 1m 50s | 3m 19s | 3m 6s |

$0.19 → $0.11 a day. Luna answers more of the judge's checks on the first try (problems fell from 11–40 to 2–3, none unresolved), at about four times the latency, which a daily run can afford.

What it did not do is cache. Mini's prompt cache hit 56–65% of the judge's input; luna's is 5–10%. gpt-5.6 changed the caching rules: by default a breakpoint sits at the end of the latest message, which no later call repeats, and every write is billed ($0.25 per 1M against $0.20 for plain input) and never read. [#160](https://github.com/PCBZ/job-scan/issues/160) marks the shared prefix (profile and resumes) as the breakpoint instead, in v0.1.16, and adds cache writes and reasoning tokens to the evaluation email. Expected saving about $0.02 a day; its result is not in yet.

## Round 7: an explicit cache breakpoint ([#160](https://github.com/PCBZ/job-scan/issues/160), v0.1.16)

The judge prompt's profile and resumes are marked as the reusable prefix (`MODEL_PROMPT_CACHE=explicit`, main deployment only), and the evaluation email now shows cache writes and reasoning tokens. First run, 2026-10-28:

| | 10-26 · v0.1.15 | 10-27 · v0.1.15 | 10-28 · v0.1.16 |
|---|---|---|---|
| Judge cached share | 5% | 10% | 94% |
| Luna cache writes | not shown | not shown | 6.7K tokens (about one write) |
| Postings sent to the model | 42 | n/a | 60, none reused |
| Luna, a day | $0.07 | n/a | $0.07 |
| Luna, per posting sent (est.) | about $0.0017 | n/a | about $0.0012 |
| Total, a day | $0.11 | $0.13 | $0.11 |

The cache works: 211K of luna's 237K input tokens were cached, and Azure accepted the new fields on the existing API version. Per posting the judge is about 30% cheaper, but the day's total did not move: 60 postings went to the model that day against 36–42 on 10-25 and 10-26, with no reuse from the Cosmos DB cache.

The new column showed what the cost is made of. Luna's output was 50.4K tokens and **41.1K of them (82%) were reasoning**, which Azure bills as output at $1.20 per 1M: about $0.05 of luna's $0.07 and almost half of the $0.11 day. The input side, now cached, is $0.01.

## Round 8: reasoning off on luna (v0.1.17, [#166](https://github.com/PCBZ/job-scan/issues/166), [#167](https://github.com/PCBZ/job-scan/issues/167))

`MODEL_REASONING_EFFORT=none` on the main deployment. Luna's reasoning tokens were 82% of its output (Round 7), and `none` is accepted by gpt-5.1 and later on API 2024-10-21. First run, 2026-10-29:

| | 10-28 · v0.1.16 | 10-29 · v0.1.17 |
|---|---|---|
| Luna reasoning tokens | 41.1K | 0 |
| Luna, a day | $0.07 | $0.02 |
| Total, a day | $0.11 | $0.08 |
| Judged (reused) | 60 (0) | 74 (8) |
| Judge first-pass problems | 5 | 6 (baseline 2–5) |
| Picks | 5 | 5, all "confidence: low, capped 70" |

$0.11 → $0.08, with judge quality as good as before by the picks and first-pass problems. Extraction on nano ($0.05) was now the biggest cost. One correction to the release notes: v0.1.17 and v0.1.18 actually ran on API `2025-04-01-preview`, because the commit removing the version pin reached main after the merge; v0.1.19 drops it.

## Round 9: everything on gpt-6-luna (v0.1.19, [#169](https://github.com/PCBZ/job-scan/pull/169), [#170](https://github.com/PCBZ/job-scan/pull/170))

gpt-6-luna is half of gpt-5.6-luna's price and a fifth of nano's output price (Retail Prices API, per 1M tokens: $0.10 input, $0.01 cached, $0.125 cache write, $0.50 output), and it is in Canada Central's Global Standard. Before switching, a deployment of it was tested directly: `reasoning_effort: none` gives 0 reasoning tokens on both API versions, and the explicit cache breakpoint is accepted (first call writes 2,111 tokens, the second reads them). v0.1.19 then runs extract, judge and explain on one gpt-6-luna deployment, with the same settings (`none`, explicit cache) and no separate extract deployment. First run, 2026-11-06:

| | 10-29 · v0.1.17 | 11-05 · v0.1.18 | 11-06 · v0.1.19 |
|---|---|---|---|
| Total, a day | $0.08 | $0.07 | **$0.03** |
| Model cost | luna $0.02 + nano $0.05 | n/a | gpt-6-luna $0.02 |
| Extract first-pass problems | 8 | n/a | 0 |
| Judge first-pass problems | 6 | 4 | 1 (1 repair, 0 unresolved) |
| Reasoning tokens | 0 | 0 | 0 |
| Judged (reused) | 74 (8) | 51 | 50 (18) |
| Run time | n/a | n/a | 2m 10s, 0 rate-limited, 0 failed |

$0.08 → $0.03. Extraction improved with the bigger model: first-pass problems fell from 8 to 0, and the "700K lines" read as a salary did not recur. 11-06 sent fewer postings to the model (32 of 50 judged) than a typical day, but the saving is larger than the volume difference. The picks were not compared yet.

## Round 10: jobspy rows read after screening (v0.2.4, [#202](https://github.com/PCBZ/job-scan/issues/202))

Until v0.2.3 the jobspy scanner called the model once per scraped row to read its requirements and skills, before any gate had looked at it. v0.2.4 moves that read into `collect`, after the title and location gates ([#205](https://github.com/PCBZ/job-scan/pull/205)), and the scanner hands its rows over unread and calls no model ([#206](https://github.com/PCBZ/job-scan/pull/206)). The location gate runs again once a posting is read. First run, 2026-11-18:

![Scraped rows the model reads, before and after v0.2.4](images/jobspy-rows-read.svg)

| | 11-15 · v0.2.3 | 11-16 · v0.2.3 | 11-17 · v0.2.3 | 11-18 · v0.2.4 |
|---|---|---|---|---|
| Total, a day | $0.05 | $0.03 | $0.07 | $0.06 |
| Judged | 79 | 62 | 107 | 116 (10 reused) |
| Per judged posting | $0.00063 | $0.00048 | $0.00065 | **$0.00052** |
| Judge first-pass problems | 19 | 8 | 39 | 24 (2 repairs, 0 unresolved) |
| Judge cached share | 90% | 90% | 88% | 92% |

![Cost per judged posting, v0.2.0 to v0.2.4](images/cost-per-judged-v0.2.svg)

v0.2.3's three days average $0.00060 per judged posting; v0.2.4's first day is $0.00052, −13%. The day's total didn't fall because more postings reached judge (116). The costs are rounded to the cent, so the per-posting figures are approximate.

What 11-18's 215 model calls were:

![Model calls by node, 2026-11-18](images/calls-by-node-11-18.svg)

| Node | Calls | p50 | p95 |
|---|---|---|---|
| judge | 130 | 2.5s | 3.8s |
| extract_postings | 84 | 3.1s | 6.6s |
| explain | 1 | 7.9s | 7.9s |

Of the 84 extraction calls, 34 were the mail (one per email, no repairs), so 50 were reads of scraped rows: 50 of the 208 rows jobspy scraped (LinkedIn 191, Indeed 17), about a quarter. Before v0.2.4 the scanner would have read all 208. Tokens: gpt-6-luna 625.12K input (429.06K cached, 6.7K cache writes) and 56.35K output, 0 reasoning, $0.05; Jev 144.06K input, $0.006. The run took 4m 44s, mostly waiting on the TPM budget, with 0 rate-limited and 0 failed calls.

The day's cost now follows how many postings reach judge, not extraction: judge made 130 of the 215 calls.

## Next

- **A mail-only day cost $0.03 (11-06); with jobspy it is $0.03–0.09**, about $1.50 a month. Judge is most of it, so the next saving is in how many postings reach judge, not in extraction.
- **Flex processing** (preview) is half of gpt-6-luna's price again, about $0.02 a day: a request-level `service_tier: "flex"`, answered 429 when capacity is short, no SLA. It needs code for the tier, a longer timeout and an explicit fall back to the default tier, so it is a separate step.
- **Check the picks** over the next days against Round 8's.
- **Strip a company's rating in code**: with extract on luna it matters less (first-pass problems 0 on 11-06).
- **The `skills` field** extracted per posting is unused downstream.

Not taken, and why:
- **A pre-rank that judges only the top K**: it never shows what it drops.
- **A smaller model than luna for judge**: its levels move the ranking and code can't check them.
- **Extraction on gpt-5-nano**: not in Canada Central and cheaper than needed now that one luna deployment covers everything.
- **Lower reasoning effort on mini**: measured, its default already spent 0 reasoning tokens. Luna was different (Round 8).
- **Warming the cache before the parallel judge calls, or clearing the gaps**: each is worth about $0.003–0.007 a day.
- **An extraction cache**: its shared prefix is about 925 tokens, under Azure's 1,024.
- **Parsing the alerts in code instead of extracting with a model**: Glassdoor, Indeed and LinkedIn use fixed templates, but the cleaned text has lost their structure, so it would mean keeping the HTML and writing a parser per vendor, with the model as fallback. It would save about $0.03 more a day.

A change should cut cost without raising first-pass problems, emptying the top picks, or filtering postings that should reach judge.

<sub>Prices per 1M tokens: gpt-5.4-mini $0.75 input, $0.075 cached, $4.50 output; gpt-5.4-nano $0.20, $0.02, $1.25; gpt-5.6-luna $0.20, $0.02, $1.20, and $0.25 for a cache write; gpt-6-luna $0.10, $0.01, $0.50, and $0.125 for a cache write (Azure Retail Prices API, 2026-10 and 2026-11; the evaluation email reads them from it on each report); Jev $0.042 input, output free (secondary sources, set in config). The figures above price each run's tokens at these. The TPM wait (757 s on 10-15) is summed over four concurrent calls, so it exceeds the 6 m 39 s run; cached tokens still count towards TPM.</sub>
