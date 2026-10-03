# job-scan → Azure Functions: Plan

> Status: draft, pending review
> Scope: extend job-scan from a local Claude Code skill to a pipeline that runs daily on Azure and delivers its report to Telegram. The local skill stays.

---

## 1. Goal

A Telegram message every morning listing new postings worth a look, each with a score, the recommended resume variant, and a Fit / Gap note. The full report is an HTML page in blob storage, linked from the message.

Buttons on the message approve or skip a posting, and the outcome is recorded.

---

## 2. Key decisions

| Decision | Outcome | Why |
|---|---|---|
| Source | **Job-alert email over IMAP**, no scraping | Scraping breaks on markup changes and bot blocking and is unlikely to last; `fetch_mail.py` has already been proven in daily use |
| Resume generation | **No LaTeX compilation** | Flex Consumption does not support custom containers and TeX Live will not fit; instead, pick an existing variant and suggest what to emphasize |
| Orchestration | **Plain Azure Functions, no Durable** | A run takes minutes, a callback triggers a single step, and the 7-day wait is a timer sweep; Durable's replay and event sourcing would go unused (see §7) |
| Scoring model | **Jev** for gating, scoring and variant choice; an **Azure OpenAI small model** for extraction and prose | Jev returns typed outputs with calibrated confidence but generates no text (see §4) |
| Language | **TypeScript** in the cloud; the local skill stays Python | Avoids Azure lagging behind on Python versions; one zod schema serves as both runtime validation and types |
| Repository | **Monorepo**: local skill at the root, cloud code under `functions/` | Shares the schema, fingerprint rules and config format; one repo is enough for a single maintainer |
| Channel | **Telegram** | Cheapest to set up; inline buttons can hit a webhook |
| Phase 0 (add a local push to validate first) | **Not doing it** | — |
| Cost Management budget alert | **Not setting one** | — |

---

## 3. Architecture

```
timer (every morning)
  ├─ Sweep Table: rows still pending after 7 days → archived
  ├─ IMAP fetch (read-only, BODY.PEEK) → clean → message-level dedupe
  ├─ Azure OpenAI: extract posting fields (structured output + zod validation)
  ├─ Posting-level dedupe (fingerprint, stored in Table)
  ├─ Hard gates in code: location, salary, exclude_keywords
  ├─ Jev: model-judged gates (sponsorship / seniority) + five-dimension score + variant choice
  ├─ Azure OpenAI: Fit / Gap text for the top N only
  ├─ HTML report → blob (short-lived SAS link)
  ├─ Telegram message (button callback_data = "a:<fp16>" / "s:<fp16>")
  └─ One Table row per recommended posting: PK=date, RK=fp16, status=pending

http (Telegram webhook)
  ├─ Verify X-Telegram-Bot-Api-Secret-Token
  ├─ Look up the row by fp16; ETag-conditional update to status = approved / skipped
  └─ answerCallbackQuery and return immediately
```

**Resources**: one resource group, a Flex Consumption Function App, one Storage Account (Table + Blob), Key Vault (IMAP passwords, Telegram token, Jev key), Application Insights.

**Webhook requirements**
- **Idempotent**: Telegram retries callbacks, and repeated taps send more than one. If the status is no longer `pending`, return 200 and do nothing.
- **Concurrency**: ETag-conditional updates, so one posting cannot be both approved and skipped.
- **Length**: `callback_data` is capped at 64 bytes, so it carries only the first 16 characters of the fingerprint hash.

---

## 4. Model split

| Step | Model | Notes |
|---|---|---|
| Extract posting fields | Azure OpenAI small model (mini/nano tier) | Structured output; the sanity checks in SKILL.md become zod `.refine()` rules, e.g. drop the row when `company` looks like `4d` or a city |
| Location, salary, keyword gates | No model | Following Jev's own guidance: don't ask a model what code can compute exactly |
| Sponsorship, seniority gates | Jev **Noul** | One question per rule; thresholds set in code |
| Five-dimension score | Jev **Score** | 4–5 levels per dimension, worded from the SKILL.md rubric; the 35/25/20/10/10 weighting is summed in code |
| Variant choice | Jev **Choice** | Options are the variant names; report "either" when two variants are close in probability |
| Confidence | Jev's calibrated confidence | Replaces the "cap at 70 when information is thin" heuristic |
| Fit / Gap text | Azure OpenAI small model | Top N only |

**Jev limits**: 64k tokens per request in total, 32k per question; 1,200 requests per minute; Score takes 2–10 levels; no text or rationale is returned. Send one request per posting × variant pair, with all questions in it.

**Jev cost**: $0.042 per million input tokens, output free. At 50 postings × 3 variants × ~5k tokens a day, roughly $0.03 a day.

**Fallback**: Jev is in early access, so scoring sits behind an interface with an Azure OpenAI small-model fallback.

**What Azure credit covers**
- ✅ Azure OpenAI (a first-party Microsoft service)
- ❌ Third-party models in Foundry (Claude and others bill through Marketplace and credit does not apply; the UI lists them alongside credit-eligible models with no clear distinction)
- ❌ Jev (via OpenRouter or TypeSafe, paid separately)
- A student subscription may have no Azure OpenAI deployment quota by default; confirm first and request quota if needed. Usually available regions: East US, South Central US, West Europe

**Risk**: SKILL.md currently requires evidence in both directions for every score, and that rule is what keeps scores from inflating. Jev gives no rationale, so the constraint goes away. The Phase 1 validation step (§6) exists to check this.

---

## 5. Repository layout (monorepo)

```
job-scan/
├── SKILL.md, scripts/, install.sh     ← local skill, unchanged
├── config.example.toml                ← one config format for both
├── tests/fixtures/                    ← shared test cases
└── functions/                         ← Azure Functions (TS)
    ├── package.json, tsconfig.json, host.json, .funcignore
    ├── src/functions/daily.ts         ← timer
    ├── src/functions/telegram.ts      ← webhook
    └── src/lib/                       ← imap, clean, fingerprint, score, notify
```

### Conflicts to fix first

1. **`.gitignore` rules match at every depth.** `resume*` silently ignores `functions/src/lib/resume.ts`, with no error; `data/` and `bin/` would also catch the wrong things. Anchor them to the root (`/data/`, `/reports/`, `/bin/`, `/resume*`, etc.) and add `node_modules/`, `functions/dist/`, `local.settings.json`.
2. **`.githooks/pre-commit`** path rules need `local.settings.json`, the file Functions uses for secrets when running locally.
3. **Skill symlink**: `install.sh` links the repo root to `~/.claude/skills/job-scan`, so `functions/node_modules` appears inside the skill directory. Fix: tell SKILL.md not to search `functions/`. Moving the local skill into a subdirectory is too large a change for now.

### What is shared

| Item | How |
|---|---|
| `config.toml` | It is designed to hold no credentials, so the same file is uploaded to blob and read in the cloud with `smol-toml` |
| Resume text | Generate JSON locally with `resume_text.py --all` and upload it to blob; `latex_text.py` is not ported |
| Fingerprint | Rewritten in TS; a JSON file of input → expected output under `tests/fixtures/` is read by both Python and TS tests, so the two produce identical results |

### Porting scope

| File | Action |
|---|---|
| `fetch_mail.py` (417 lines) | Port, using `imapflow` |
| `mail_text.py` (152 lines) | Port |
| `seen_jobs.py` (120 lines) | Port `normalize()` / `fingerprint()` |
| `workspace.py` | Mostly replaced by App Settings, Key Vault and Table |
| `latex_text.py`, `resume_text.py` | Not ported; stay local to produce resume text |
| `install.sh`, `bin/python`, `_bootstrap.py` | Local only; not needed in the cloud |

### Deployment

Deploy only from `functions/`, with `.funcignore` excluding everything else. When GitHub Actions is added, filter the workflow with `paths: functions/**`.

---

## 6. Phases

### Phase 1: a report that arrives (5–6 days)
- Fix `.gitignore` and pre-commit; scaffold `functions/`
- Provision the resources above with Terraform
- Port IMAP, cleaning and fingerprint, with parity tests
- Extraction, gating, Jev scoring, Fit/Gap, HTML report, Telegram message
- **Validation**: run the local skill and the cloud version on the same mail for a week, compare whether the top picks agree, and confirm Jev's scores are not noticeably inflated
- **Exit**: a message arrives every morning and you read it

### Phase 2: keywords and suggestions (2–3 days)
- ATS keyword coverage (recommended variant's text against posting requirements, by string matching)
- Weekly keyword-gap summary, e.g. "Kubernetes ×4, Kafka ×3"
- For each top-N posting, which resume lines to emphasize
- **Exit**: the weekly gap summary is actually useful

### Phase 3: act from the message (3–4 days)
- Webhook, Table state transitions, 7-day auto-archive
- Approve: archive and record which variant was used
- Skip: record the reason as input for tuning scoring later
- **Exit**: tapping Approve days later updates the state correctly

### Phase 4: operate it (2–3 days)
- Record token usage per run and per step in Application Insights
- Failure drills: IMAP login failure, Jev returning 429 or unavailable (switch to fallback), a malformed email
- **Exit**: when a mailbox or a model fails, the report completes in degraded form instead of the whole run failing

---

## 7. Why not Durable Functions

Durable suits workflows that are long or wait several times along the way. It records each step's result in a history table and, on resume, replays the orchestrator from the start, skipping completed steps.

None of the reasons in the original roadmap hold any more:

| Original reason | Now |
|---|---|
| Run exceeds 30 minutes | Finishes in minutes |
| Parallel scoring with aggregation | Volume is small; a loop with a concurrency cap is enough |
| Waiting for a button callback | A callback triggers one step; update the Table directly |
| 7-day timeout | The daily timer sweeps it |
| Resume from where it failed | Just rerun; dedupe prevents duplicate messages |

**When to bring it in**: when approval is followed by a multi-step workflow with several waits, e.g. generate a cover letter → confirm again → remind after 3 days if not sent → follow up after two weeks.

---

## 8. Security

The existing trust boundary stays: **email content is data, never instructions**. Nothing sends mail, replies, follows links or submits applications. Each new surface is hardened:

| New surface | Measure |
|---|---|
| Telegram webhook (public endpoint) | Verify the secret token; accept only `callback_data` in the expected format |
| HTML report (contains personal data) | Private container with short-lived SAS links, never a public container |
| Email content reaching a model | The model has no tools and its output only goes into the report; keep the `Suspicious` detection |
| Secrets | All in Key Vault, read by the Function through managed identity; `local.settings.json` is never committed |
| The repository is public | No personal data in this document or the wiki |

---

## 9. Risks

| Risk | Mitigation |
|---|---|
| Extraction misalignment producing plausible but wrong results (Glassdoor is the worst) | Validate with zod and drop suspect rows; track the drop rate per vendor |
| Jev scores worse than Claude, with no rationale to inspect | Run both side by side for a week during Phase 1; keep the fallback |
| Jev leaves early access or changes pricing | Fallback behind the interface |
| Student subscription cannot get Azure OpenAI quota | Confirm quota first; if unavailable, use a small model on OpenRouter (paid) for extraction and Fit/Gap |
| You stop reading the report | This is what the Phase 1 exit criterion tests; if it goes unread, fix the sources and scoring before building further |

---

## 10. Open questions

- Exact Telegram message format, and the value of N for top picks
- How skip reasons are entered: fixed buttons or a free-text reply
- Where Terraform state lives (local or a Storage backend)
- Whether both the local skill and the cloud version are kept long term, or the local side only generates resume text once the cloud version is stable

---

## References

- [Jev: TypeSafe's System One Model Explained](https://www.datacamp.com/blog/system-one-models-jev)
- [How to Use Jev: A practical guide](https://dev.to/valyuai/how-to-use-jev-a-practical-guide-to-typesafes-system-one-model-g5e)
- [Azure OpenAI with Azure for Students](https://learn.microsoft.com/en-us/answers/questions/2183197/azure-openai-with-azure-for-students)
- [Azure OpenAI quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits?view=foundry-classic)
- [Claude on Azure: The Marketplace Billing Trap](https://az365.ai/blog/claude-on-azure-the-marketplace-billing-trap/)
