# job-scan → Azure Functions: Plan

> Status: draft, pending review
> Scope: extend job-scan from a local Claude Code skill to a pipeline that runs daily on Azure. The local skill stays.
> Tracking: [milestones](https://github.com/PCBZ/job-scan/milestones) · [issues](https://github.com/PCBZ/job-scan/issues) · [project board](https://github.com/users/PCBZ/projects/9/views/2) (private). See §9 for the full mapping.

---

## 1. Goal

Every morning, two deliveries:

- **Telegram message**: short and scannable. Lists new postings worth a look, each with a score, the recommended resume variant and a one-line Fit / Gap. Buttons approve or skip a posting, and the outcome is recorded. Links to the full report.
- **Email to myself**: the full report: every posting considered, scoring rationale, filtered-out postings with reasons, the `Suspicious` section and housekeeping notes. It is the archive and the place to read in depth.

Both are rendered from one report source. The full report is also stored as HTML in blob storage, which is what the Telegram link points to.

_Tracked in [M2 · Daily report](https://github.com/PCBZ/job-scan/milestone/2): report [#19](https://github.com/PCBZ/job-scan/issues/19), email [#20](https://github.com/PCBZ/job-scan/issues/20), Telegram [#21](https://github.com/PCBZ/job-scan/issues/21); buttons in [M3](https://github.com/PCBZ/job-scan/milestone/3); keyword coverage and the weekly gap digest in [M4](https://github.com/PCBZ/job-scan/milestone/4)._

---

## 2. Key decisions

| Decision | Outcome | Why | Tracked in |
|---|---|---|---|
| Source | **Job-alert email over IMAP**, no scraping | Scraping breaks on markup changes and bot blocking and is unlikely to last; `fetch_mail.py` has already been proven in daily use | [#9](https://github.com/PCBZ/job-scan/issues/9) |
| Resume library | **Read from my separate GitHub resume repo through the GitHub REST contents API** | Single source of truth: the cloud run always sees the latest committed variants, with no upload step. MCP was built first and dropped: no model chooses what to read here, so it only wrapped the same REST API | [#11](https://github.com/PCBZ/job-scan/issues/11), [#12](https://github.com/PCBZ/job-scan/issues/12) |
| Resume generation | **No LaTeX compilation** | Flex Consumption does not support custom containers and TeX Live will not fit; instead, pick an existing variant and suggest what to emphasize | — |
| Orchestration | **Agentic workflow on LangGraph.js** (`@langchain/langgraph`) inside plain Azure Functions; no Durable | The run is a graph: most nodes are code, a few call the model, and checks that can fail loop back to the model with their errors (see §3). LangGraph gives typed state, parallel branches with a join, conditional loops and cancellation; the LlamaIndex TS workflow packages were deprecated in June 2026. A run takes minutes, so Durable's replay isn't needed | [#55](https://github.com/PCBZ/job-scan/issues/55) |
| Models | **Option A: Azure OpenAI `gpt-5.4-mini`**, Canada Central, Global Standard; Option B (OpenRouter free) parked | Credit-covered, Entra ID only (no keys). One `ModelClient` with config-selected providers and fallback wiring (see §4) | [#1](https://github.com/PCBZ/job-scan/issues/1), [#13](https://github.com/PCBZ/job-scan/issues/13) |
| Language | **TypeScript** in the cloud; the local skill stays Python | Avoids Azure lagging behind on Python versions; one zod schema serves as both runtime validation and types | [#4](https://github.com/PCBZ/job-scan/issues/4) |
| Repository | **Monorepo** (see §5) | Shares the schema, fingerprint rules and config format | [#3](https://github.com/PCBZ/job-scan/issues/3), [#7](https://github.com/PCBZ/job-scan/issues/7) |
| Delivery | **Telegram + email** | Telegram for the daily glance and the buttons; email for the full report | [#2](https://github.com/PCBZ/job-scan/issues/2), [#20](https://github.com/PCBZ/job-scan/issues/20), [#21](https://github.com/PCBZ/job-scan/issues/21) |
| Email transport | **Gmail SMTP**, from my Gmail account to myself | No new infrastructure, and it reuses the Gmail app password IMAP already needs. Self-sent mail lands in the inbox. Azure Communication Services would send from an Azure-managed `*.azurecomm.net` domain, which Gmail is likely to file as spam without a custom domain | [#2](https://github.com/PCBZ/job-scan/issues/2), [#20](https://github.com/PCBZ/job-scan/issues/20) |
| Cost Management budget alert | **Not setting one** | — | — |

### Reading the resume

- `GithubRestResumeSource` lists directories with `GET /repos/{owner}/{repo}/contents/{path}?ref=` and reads files with the `raw` media type.
- Auth: a fine-grained PAT with **read-only Contents access to the resume repo only**, stored in Key Vault.
- LaTeX → text runs on unified-latex; custom macros take their arity from the template's own `\newcommand` definitions. Text is cached in blob by content hash and mode, and the last good set covers a GitHub outage.
- _Tracked in [#11](https://github.com/PCBZ/job-scan/issues/11) (source) and [#12](https://github.com/PCBZ/job-scan/issues/12) (extraction and cache)._

---

## 3. Architecture

### Components

```mermaid
flowchart LR
  subgraph External
    IMAP[("IMAP mailboxes")]
    GH["GitHub REST API<br/>(resume repo)"]
    AI["AI models<br/>(Option A or B)"]
    TG["Telegram Bot API"]
    MAIL["Gmail SMTP"]
  end

  subgraph Azure["Azure (Flex Consumption)"]
    DAILY["daily<br/>timer Function"]
    HOOK["telegram<br/>HTTP Function"]
    TABLE[("Table Storage<br/>seen jobs, applications")]
    BLOB[("Blob Storage<br/>reports, resume cache, config")]
    KV["Key Vault"]
    AIN["Application Insights"]
  end

  IMAP -->|read-only| DAILY
  GH -->|contents API| DAILY
  DAILY <--> AI
  DAILY <--> TABLE
  DAILY --> BLOB
  DAILY --> TG
  DAILY --> MAIL
  TG -->|button callback| HOOK
  HOOK <--> TABLE
  KV -.->|secrets via managed identity| DAILY
  KV -.-> HOOK
  DAILY -.-> AIN
  HOOK -.-> AIN
```

**Resources**: one resource group, a Flex Consumption Function App, one Storage Account (Table + Blob), Key Vault (IMAP passwords, one of which the Gmail SMTP sender reuses, GitHub PAT, Telegram token, model keys), Application Insights. _Provisioned in [#5](https://github.com/PCBZ/job-scan/issues/5); deployed by [#6](https://github.com/PCBZ/job-scan/issues/6)._

### Agentic workflow

The daily run is a graph of nodes on LangGraph.js. **Code nodes** (blue) do everything that can be computed exactly. **LLM nodes** (orange) do only what needs judgement, and each is followed by a code check that can send its specific errors back for a bounded retry. Mail and resumes load **in parallel**, and the two branches join at `judge`, the first node that needs both. Tracked in [#55](https://github.com/PCBZ/job-scan/issues/55).

```mermaid
flowchart TD
  CFG["load_config"]

  subgraph MAILB["mail branch"]
    direction TB
    MAIL["fetch_mail"]
    EX["extract_postings"]
    VAL{"validate<br/>zod + misalignment checks"}
    DD["dedupe<br/>fingerprint in Table"]
    HG{"hard_gates<br/>location, salary, keywords"}
    MAIL --> EX --> VAL
    VAL -->|"errors, attempts left"| EX
    VAL --> DD --> HG
  end

  subgraph RESB["resume branch"]
    direction TB
    RES["load_resumes<br/>GitHub, cached text"]
    CRS["canonicalize_resume_skills<br/>cached per version"]
    RES --> CRS
  end

  CFG --> MAIL
  CFG --> RES

  JD["judge<br/>gates, 5-dimension score,<br/>variant, evidence"]
  VE1{"verify_judgements<br/>quotes exist in the resume text"}
  RK["rank"]
  XP["explain<br/>Fit / Gap for top N"]
  VE2{"verify_explanations"}
  CPS["canonicalize_posting_skills"]
  KW["keyword_coverage<br/>set intersection"]
  REP["render_report"]
  SHORT["render_report<br/>short: nothing today"]
  DEL["deliver<br/>email, Telegram, Blob"]
  MS["mark_seen<br/>seen messages, pending records"]

  HG --> JD
  CRS --> JD
  JD --> VE1
  VE1 -->|"errors, attempts left"| JD
  VE1 --> RK --> XP --> VE2
  VE2 -->|"errors, attempts left"| XP
  VE2 --> CPS --> KW
  CRS --> KW
  KW --> REP --> DEL
  MAIL -->|"no new mail"| SHORT
  HG -->|"nothing left"| SHORT
  SHORT --> DEL
  DEL --> MS

  subgraph LEGEND["legend"]
    direction LR
    LC["code node"]
    LL["LLM node"]
  end

  classDef code fill:#dbeafe,stroke:#1d4ed8,color:#0b1f4d
  classDef llm fill:#fed7aa,stroke:#c2410c,color:#431407
  class CFG,MAIL,VAL,DD,HG,RES,VE1,RK,VE2,KW,REP,SHORT,DEL,MS,LC code
  class EX,CRS,JD,XP,CPS,LL llm
```

**Parallelism**
- `fetch_mail` and `load_resumes` start together after `load_config`. LangGraph runs in supersteps, so the branches advance step by step, and each step waits for its slowest node. The resume branch also canonicalizes resume skills ahead of time (cached per resume version).
- `judge` waits for both branches. Within `judge` and `explain`, postings are processed concurrently with a cap, to stay under the model's rate limit.
- Short-circuits (no new mail, nothing past the gates) skip the model nodes entirely.

| Node | Kind | Does | Issue |
|---|---|---|---|
| `load_config`, `load_resumes`, `fetch_mail` | code | Config from Blob, resume text from GitHub (cached), mail over IMAP | [#10](https://github.com/PCBZ/job-scan/issues/10), [#12](https://github.com/PCBZ/job-scan/issues/12), [#9](https://github.com/PCBZ/job-scan/issues/9) |
| `extract_postings` | **LLM** | Postings from cleaned alert text, with canonical requirement skills | [#14](https://github.com/PCBZ/job-scan/issues/14) |
| `validate` | code | zod schema and the SKILL.md misalignment checks; errors go back to `extract_postings` | [#14](https://github.com/PCBZ/job-scan/issues/14) |
| `dedupe`, `hard_gates` | code | Fingerprints; location, salary and keyword gates | [#15](https://github.com/PCBZ/job-scan/issues/15), [#16](https://github.com/PCBZ/job-scan/issues/16) |
| `judge` | **LLM** | Model-judged gates, rubric levels per dimension, variant choice, evidence in both directions | [#17](https://github.com/PCBZ/job-scan/issues/17) |
| `verify_judgements`, `verify_explanations` | code | Every quoted resume line must exist in the resume text; errors go back to the LLM node | [#17](https://github.com/PCBZ/job-scan/issues/17), [#18](https://github.com/PCBZ/job-scan/issues/18) |
| `rank` | code | Weighted score, floor, top N | [#17](https://github.com/PCBZ/job-scan/issues/17) |
| `explain` | **LLM** | Fit / Gap for the top N | [#18](https://github.com/PCBZ/job-scan/issues/18) |
| `canonicalize_resume_skills`, `canonicalize_posting_skills` | **LLM** | Canonical skill names: resume side on the resume branch (cached per version), posting side after `explain` | [#28](https://github.com/PCBZ/job-scan/issues/28) |
| `keyword_coverage` | code | Coverage as a set intersection of canonical skills | [#28](https://github.com/PCBZ/job-scan/issues/28) |
| `render_report`, `deliver`, `mark_seen` | code | One report source → HTML, email, Telegram; then state | [#19](https://github.com/PCBZ/job-scan/issues/19), [#20](https://github.com/PCBZ/job-scan/issues/20), [#21](https://github.com/PCBZ/job-scan/issues/21), [#22](https://github.com/PCBZ/job-scan/issues/22) |

**Rules**
- **LLM nodes have no tools.** They return schema-validated data and nothing else. Delivery, mark-seen and record writes are code nodes reached only by graph edges, so text inside an email can never trigger them.
- **Loops are bounded.** When a check fails, its specific errors go back to the model; after the attempt limit the run keeps what passed and reports the rest.
- **Everything else is code.** A node uses the model only when the decision needs judgement that code can't make exactly.

**Webhook requirements**
- **Idempotent**: Telegram retries callbacks, and repeated taps send more than one. If the status is no longer `pending`, return 200 and do nothing.
- **Concurrency**: ETag-conditional updates, so one posting cannot be both approved and skipped.
- **Length**: `callback_data` is capped at 64 bytes, so it carries only the first 16 characters of the fingerprint hash (`a:<fp16>` / `s:<fp16>`).

_Tracked in [M3 · Act from Telegram](https://github.com/PCBZ/job-scan/milestone/3): webhook [#24](https://github.com/PCBZ/job-scan/issues/24), records [#25](https://github.com/PCBZ/job-scan/issues/25), skip reasons [#26](https://github.com/PCBZ/job-scan/issues/26), 7-day archive [#27](https://github.com/PCBZ/job-scan/issues/27). The daily run end to end is [#22](https://github.com/PCBZ/job-scan/issues/22)._

---

## 4. Model split

Every model call goes through one `ModelClient` (#13): a structured, zod-validated call over Chat Completions, with the provider chosen by app settings and optional fallback wiring. Only five workflow nodes call it: `extract_postings`, `canonicalize_resume_skills`, `judge`, `explain` and `canonicalize_posting_skills` (§3).

**Decided: Option A** ([#1](https://github.com/PCBZ/job-scan/issues/1)). Option B stays documented as the fallback candidate.

_The A/B decision is [#1](https://github.com/PCBZ/job-scan/issues/1). Implementation: interface [#13](https://github.com/PCBZ/job-scan/issues/13), extraction [#14](https://github.com/PCBZ/job-scan/issues/14), gates and scoring [#17](https://github.com/PCBZ/job-scan/issues/17), Fit / Gap [#18](https://github.com/PCBZ/job-scan/issues/18)._

With a generative model doing the scoring, the SKILL.md rule stays intact: **every score must cite evidence in both directions**, the resume line that earns it and the requirement not met. Scores are returned as rubric levels per dimension (structured output with enums), and the 35/25/20/10/10 weighting is summed in code.

### Option A: Azure-first (paid by Azure credit)

| Step | Model | Notes |
|---|---|---|
| Extract postings | Azure OpenAI small model (nano/mini tier) | Structured output; one call per email |
| Gates + score + variant | Azure OpenAI small model (mini tier) | One call per posting covering all variants; returns levels, evidence and chosen variant |
| Fit / Gap text | Azure OpenAI small model (mini tier) | Top N only, one batched call |
| Confidence | Code, from the judgement | `low` when the posting's requirements are thin (score capped at 70), `medium` when the alert leaves something the judgement needed unknown, else `high` |

- **Cost**: covered by credit. Only first-party Azure OpenAI models count. Third-party models in Foundry (Claude and others) bill through Marketplace and credit does not apply, even though the UI lists them alongside eligible models.
- **Prerequisite**: a student subscription may have no Azure OpenAI deployment quota by default. Confirm quota and request it if needed. Usually available regions: East US, South Central US, West Europe.
- **Data**: stays inside the Azure tenant; not used for training.

### Option B: OpenRouter free models

| Step | Model | Notes |
|---|---|---|
| Extract postings | A `:free` model with structured-output support | Batch several emails per call |
| Gates + score + variant | A `:free` model, stronger reasoning tier | Batch several postings per call |
| Fit / Gap text | Same | Top N only, one batched call |

- **Cost**: $0 per token.
- **Limits**: 20 requests/minute; **50 requests/day** on an account that has never bought credit, **1,000/day** after a one-time purchase of $10. The daily allowance is shared across all free models. Popular free models also return 429 under provider load.
- **Request budget**: unbatched, a day is roughly 15 extraction + 50 scoring + 1 explanation ≈ 66 calls, which exceeds 50. Batching 5 postings per scoring call brings it to about 26. The $10 purchase removes the constraint.
- **Data**: some free providers log prompts or use them for training. Emails and resume text would go to them. Check each model's provider policy, and set OpenRouter's privacy setting to exclude training providers. This may shrink the list of usable free models.
- **Stability**: the free model list changes. Pin model IDs in config and keep a fallback list.

### Comparison

| | A: Azure | B: OpenRouter free |
|---|---|---|
| Cost | Credit (≈ $0 out of pocket) | $0, or a one-time $10 for headroom |
| Setup risk | Quota approval on a student subscription | None |
| Daily limits | Deployment TPM quota; ample at this volume | 50 or 1,000 requests/day, 20/minute |
| Privacy | Stays in tenant | Depends on provider; needs filtering |
| Model choice | Azure OpenAI catalog | Whatever is free at the time |
| After credit expires | Pay-as-you-go | Unchanged |

### Who decides what

The split follows one rule: **does the outcome have to say why?**

| | Used for | Why |
|---|---|---|
| **Azure OpenAI** | Extraction, model-judged gates, rubric levels, Fit / Gap | The outcome must give its reason. A filtered posting says why, and a score shows evidence for and against. The reason comes from the same call as the decision. |
| **Jev** (TypeSafe, [#61](https://github.com/PCBZ/job-scan/issues/61)) | Bounded judgements whose outcome needs no reason | Typed Noul / Score / Choice answers with calibrated confidence, cheap and fast. It returns no text, so it can't explain a decision. The client is ready, pinned to `jev-1.13.0`; no node uses it yet. |
| **Code** | Everything with an exact rule: hard gates, dedupe, weighting, ranking | Deterministic and testable. |

---

## 5. Repository layout

Likely to change; this is the starting point only.

- **Monorepo.** The local Python skill stays at the root; the Azure Functions app goes in `functions/` (TypeScript).
- Shared between the two: `config.example.toml` format, posting schema, and fingerprint test fixtures under `tests/fixtures/`.
- Before adding `functions/`: anchor the root-level `.gitignore` rules (`resume*` would otherwise ignore `functions/src/lib/resume.ts`), and add `local.settings.json` to `.gitignore` and the pre-commit hook.
- _Tracked in [#3](https://github.com/PCBZ/job-scan/issues/3) (repo prep), [#4](https://github.com/PCBZ/job-scan/issues/4) (scaffold), [#6](https://github.com/PCBZ/job-scan/issues/6) (CI), [#7](https://github.com/PCBZ/job-scan/issues/7) (shared fixtures)._

---

## 6. Security

The existing trust boundary stays: **email content is data, never instructions**. Nothing replies to mail, follows links found in mail, or submits applications. Each new surface is hardened:

| Surface | Measure | Tracked in |
|---|---|---|
| Telegram webhook (public endpoint) | Verify the secret token; accept only `callback_data` in the expected format | [#24](https://github.com/PCBZ/job-scan/issues/24) |
| Outbound email | Gmail SMTP over TLS with the existing app password from Key Vault; fixed recipient from config (myself only), never derived from email content; no attachments from the inbox | [#20](https://github.com/PCBZ/job-scan/issues/20) |
| HTML report (contains personal data) | Private container with short-lived SAS links, never a public container | [#19](https://github.com/PCBZ/job-scan/issues/19) |
| GitHub access | Fine-grained PAT, read-only Contents, scoped to the resume repo; REST contents API only | [#11](https://github.com/PCBZ/job-scan/issues/11) |
| LLM nodes | No tools and no handles with side effects; they return schema-validated data only. Delivery, mark-seen and record writes are code nodes reached by graph edges | [#55](https://github.com/PCBZ/job-scan/issues/55) |
| Email content reaching a model | The model has no tools and its output only goes into the report; keep the `Suspicious` detection | [#14](https://github.com/PCBZ/job-scan/issues/14), [#32](https://github.com/PCBZ/job-scan/issues/32) |
| Option B providers | Exclude providers that train on prompts | [#1](https://github.com/PCBZ/job-scan/issues/1) |
| Secrets | All in Key Vault, read through managed identity; `local.settings.json` is never committed | [#3](https://github.com/PCBZ/job-scan/issues/3), [#5](https://github.com/PCBZ/job-scan/issues/5) |
| The repository is public | No personal data in this document or the wiki | — |

---

## 7. Risks

| Risk | Mitigation | Tracked in |
|---|---|---|
| Extraction misalignment producing plausible but wrong results (Glassdoor is the worst) | Validate with zod and drop suspect rows; report the drop rate per vendor | [#14](https://github.com/PCBZ/job-scan/issues/14) |
| Cloud scoring is worse than the local Claude run | Run both on the same mail for a week and compare the top picks before relying on the cloud version | [#23](https://github.com/PCBZ/job-scan/issues/23) |
| Option A: no Azure OpenAI quota on the student subscription | Confirm early; fall back to Option B | [#1](https://github.com/PCBZ/job-scan/issues/1) |
| Option B: free limits, 429s, or a model disappearing | Batching, a fallback model list, or the one-time $10 purchase | [#1](https://github.com/PCBZ/job-scan/issues/1), [#13](https://github.com/PCBZ/job-scan/issues/13) |
| GitHub unavailable, or the token loses access | `ResumeSource` interface; the last good resume text from the cache, with a warning in the report. Extraction and storage errors are not masked as a GitHub outage | [#12](https://github.com/PCBZ/job-scan/issues/12), [#32](https://github.com/PCBZ/job-scan/issues/32) |
| One mailbox fails | Report degrades and names the failed account at the top, as the local skill does today | [#22](https://github.com/PCBZ/job-scan/issues/22), [#32](https://github.com/PCBZ/job-scan/issues/32) |
| I stop reading the report | Fix sources and scoring before building anything further | [#23](https://github.com/PCBZ/job-scan/issues/23) |

---

## 8. Open questions

- ~~Option A or B~~: decided, Option A (Azure OpenAI `gpt-5.4-mini`) → [#1](https://github.com/PCBZ/job-scan/issues/1)
- ~~Email transport~~: decided, Gmail SMTP → [#2](https://github.com/PCBZ/job-scan/issues/2)
- Telegram message format, and the value of N for top picks → [#21](https://github.com/PCBZ/job-scan/issues/21)
- How skip reasons are entered: fixed buttons or a free-text reply → [#26](https://github.com/PCBZ/job-scan/issues/26)
- Where Terraform state lives (local or a Storage backend) → [#5](https://github.com/PCBZ/job-scan/issues/5)
- Whether the local skill stays long term once the cloud version is stable → no issue yet

---

## 9. Milestones and issues

Each milestone ends at something observable. Issue bodies carry the task list and a "done when" check; this section is the index.

### [M1 · Foundation](https://github.com/PCBZ/job-scan/milestone/1)

Open decisions settled, repo prepared, Azure resources and CI in place.

- [#1](https://github.com/PCBZ/job-scan/issues/1) Decide model option: Azure OpenAI (A) or OpenRouter free (B)
- [#2](https://github.com/PCBZ/job-scan/issues/2) Decide email transport: Azure Communication Services or Gmail SMTP
- [#3](https://github.com/PCBZ/job-scan/issues/3) Prepare the repo for a functions/ app
- [#4](https://github.com/PCBZ/job-scan/issues/4) Scaffold the TypeScript Functions app
- [#5](https://github.com/PCBZ/job-scan/issues/5) Provision Azure resources with Terraform
- [#6](https://github.com/PCBZ/job-scan/issues/6) CI: build, test and deploy functions/ from GitHub Actions

### [M2 · Daily report](https://github.com/PCBZ/job-scan/milestone/2)

A full report arrives every morning by Telegram and email.

- [#7](https://github.com/PCBZ/job-scan/issues/7) Port fingerprint and normalize with shared parity fixtures
- [#8](https://github.com/PCBZ/job-scan/issues/8) Port mail cleaning (mail_text.py)
- [#9](https://github.com/PCBZ/job-scan/issues/9) Port IMAP fetch (fetch_mail.py) with imapflow
- [#10](https://github.com/PCBZ/job-scan/issues/10) Load config.toml from Blob
- [#11](https://github.com/PCBZ/job-scan/issues/11) Resume source (built on GitHub MCP, switched to the REST contents API)
- [#12](https://github.com/PCBZ/job-scan/issues/12) Port latex_text.py and cache resume text in Blob
- [#13](https://github.com/PCBZ/job-scan/issues/13) Model interface and provider adapters
- [#14](https://github.com/PCBZ/job-scan/issues/14) Posting extraction with zod validation
- [#15](https://github.com/PCBZ/job-scan/issues/15) Posting-level dedupe in Table Storage
- [#16](https://github.com/PCBZ/job-scan/issues/16) Hard gates in code
- [#17](https://github.com/PCBZ/job-scan/issues/17) Model-judged gates, rubric scoring and variant choice
- [#18](https://github.com/PCBZ/job-scan/issues/18) Fit / Gap text for top picks
- [#19](https://github.com/PCBZ/job-scan/issues/19) Render the report: HTML to Blob with a SAS link
- [#20](https://github.com/PCBZ/job-scan/issues/20) Email the full report to myself
- [#21](https://github.com/PCBZ/job-scan/issues/21) Telegram daily message with buttons
- [#22](https://github.com/PCBZ/job-scan/issues/22) Wire the daily timer end to end
- [#23](https://github.com/PCBZ/job-scan/issues/23) Validate: run cloud and local side by side for a week
- [#45](https://github.com/PCBZ/job-scan/issues/45) extract_links leaves tracking params in hrefs
- [#47](https://github.com/PCBZ/job-scan/issues/47) Wire IMAP credentials (and the GitHub PAT) from Key Vault into the Function App
- [#49](https://github.com/PCBZ/job-scan/issues/49) IMAP search ignores subject_keywords for non-allowlisted senders
- [#50](https://github.com/PCBZ/job-scan/issues/50) Prune old rows from the seen-messages table
- [#55](https://github.com/PCBZ/job-scan/issues/55) Agentic workflow on LangGraph.js

### [M3 · Act from Telegram](https://github.com/PCBZ/job-scan/milestone/3)

Approve / Skip buttons update application records; stale ones auto-archive.

- [#24](https://github.com/PCBZ/job-scan/issues/24) Telegram webhook function
- [#25](https://github.com/PCBZ/job-scan/issues/25) Application records: idempotent approve / skip
- [#26](https://github.com/PCBZ/job-scan/issues/26) Capture skip reasons
- [#27](https://github.com/PCBZ/job-scan/issues/27) Auto-archive records pending for 7 days

### [M4 · Keyword insights](https://github.com/PCBZ/job-scan/milestone/4)

Keyword coverage per pick and a weekly keyword-gap digest.

- [#28](https://github.com/PCBZ/job-scan/issues/28) ATS keyword coverage per top pick
- [#29](https://github.com/PCBZ/job-scan/issues/29) Weekly keyword-gap digest
- [#30](https://github.com/PCBZ/job-scan/issues/30) Resume emphasis suggestions

### [M5 · Operate](https://github.com/PCBZ/job-scan/milestone/5)

Token telemetry and failure drills; the run degrades instead of failing.

- [#31](https://github.com/PCBZ/job-scan/issues/31) Token and cost telemetry in Application Insights
- [#32](https://github.com/PCBZ/job-scan/issues/32) Failure drills
- [#39](https://github.com/PCBZ/job-scan/issues/39) Network-restrict Key Vault and storage

---

## References

- [GitHub REST: repository contents](https://docs.github.com/en/rest/repos/contents) · [LangGraph.js](https://langchain-ai.github.io/langgraphjs/) · [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [OpenRouter rate limits](https://openrouter.zendesk.com/hc/en-us/articles/39501163636379-OpenRouter-Rate-Limits-What-You-Need-to-Know) · [Free tier: 20 RPM, 50/1000 RPD](https://klymentiev.com/blog/openrouter-free-tier) · [Free models: limits, privacy and fallbacks](https://www.llmrumors.com/news/openrouter-free-model-limits-privacy-fallbacks)
- [Azure OpenAI with Azure for Students](https://learn.microsoft.com/en-us/answers/questions/2183197/azure-openai-with-azure-for-students) · [Azure OpenAI quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits?view=foundry-classic)
- [Claude on Azure: The Marketplace Billing Trap](https://az365.ai/blog/claude-on-azure-the-marketplace-billing-trap/)
- [Jev: TypeSafe's System One Model Explained](https://www.datacamp.com/blog/system-one-models-jev)
