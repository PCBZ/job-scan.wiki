# job-scan → Azure Functions: Plan

> Status: draft, pending review
> Scope: extend job-scan from a local Claude Code skill to a pipeline that runs daily on Azure. The local skill stays.

---

## 1. Goal

Every morning, two deliveries:

- **Telegram message**: short and scannable. Lists new postings worth a look, each with a score, the recommended resume variant and a one-line Fit / Gap. Buttons approve or skip a posting, and the outcome is recorded. Links to the full report.
- **Email to myself**: the full report: every posting considered, scoring rationale, filtered-out postings with reasons, the `Suspicious` section and housekeeping notes. It is the archive and the place to read in depth.

Both are rendered from one report source. The full report is also stored as HTML in Cloudflare R2, which is what the Telegram link points to.

---

## 2. Key decisions

| Decision | Outcome | Why |
|---|---|---|
| Source | **Job-alert email over IMAP**, no scraping | Scraping breaks on markup changes and bot blocking and is unlikely to last; `fetch_mail.py` has already been proven in daily use |
| Resume library | **Read from my separate GitHub resume repo through the GitHub MCP server** | Single source of truth: the cloud run always sees the latest committed variants, with no upload step |
| Resume generation | **No LaTeX compilation** | Flex Consumption does not support custom containers and TeX Live will not fit; instead, pick an existing variant and suggest what to emphasize |
| Orchestration | **Plain Azure Functions, no Durable** | A run takes minutes, a callback triggers a single step, and the 7-day wait is a timer sweep |
| Models | **Two options under evaluation** (see §4) | A: Azure-hosted models paid by credit; B: OpenRouter free models |
| Language | **TypeScript** in the cloud; the local skill stays Python | Avoids Azure lagging behind on Python versions; one zod schema serves as both runtime validation and types |
| Repository | **Monorepo** (see §5) | Shares the schema, fingerprint rules and config format |
| Delivery | **Telegram + email** | Telegram for the daily glance and the buttons; email for the full report |
| File storage | **Cloudflare R2** for reports, resume cache and config; Azure Table Storage stays for records | S3-compatible, no egress fees, and the free tier (10 GB, 1M writes and 10M reads a month) covers this many times over |
| Cost Management budget alert | **Not setting one** | — |

### Reading the resume through GitHub MCP

- The timer Function acts as an MCP client (`@modelcontextprotocol/sdk`, Streamable HTTP) against GitHub's remote MCP server at `https://api.githubcopilot.com/mcp/`.
- Auth: a fine-grained PAT with **read-only Contents access to the resume repo only**, stored in Key Vault and sent as `Authorization: Bearer`.
- Restrict the exposed tools with the `X-MCP-Tools` header to what is needed (`get_file_contents`).
- The repo holds `.tex` sources, so `latex_text.py` is ported to TS. Extracted text is cached in R2, keyed by content hash, so unchanged variants are not reprocessed.
- Note: the GitHub REST contents API would do the same job with one fewer dependency. MCP is chosen deliberately; the client sits behind a small `ResumeSource` interface so either can back it.

---

## 3. Architecture

### Components

```mermaid
flowchart LR
  subgraph External
    IMAP[("IMAP mailboxes")]
    GH["GitHub MCP server<br/>(resume repo)"]
    AI["AI models<br/>(Option A or B)"]
    TG["Telegram Bot API"]
    MAIL["Email service"]
    R2[("Cloudflare R2<br/>reports, resume cache, config")]
  end

  subgraph Azure["Azure (Flex Consumption)"]
    DAILY["daily<br/>timer Function"]
    HOOK["telegram<br/>HTTP Function"]
    TABLE[("Table Storage<br/>seen jobs, applications")]
    KV["Key Vault"]
    AIN["Application Insights"]
  end

  IMAP -->|read-only| DAILY
  GH -->|get_file_contents| DAILY
  DAILY <--> AI
  DAILY <--> TABLE
  DAILY <-->|S3 API| R2
  DAILY --> TG
  DAILY --> MAIL
  TG -->|button callback| HOOK
  HOOK <--> TABLE
  KV -.->|secrets via managed identity| DAILY
  KV -.-> HOOK
  DAILY -.-> AIN
  HOOK -.-> AIN
```

**Resources**: one resource group, a Flex Consumption Function App, one Storage Account (Table Storage, plus the Functions host storage that Flex Consumption requires), Key Vault (IMAP passwords, GitHub PAT, Telegram token, model keys, R2 access key, email credentials), Application Insights. Outside Azure: one private Cloudflare R2 bucket.

### Data flow

```mermaid
flowchart TD
  A["Alert emails"] --> B["Fetch (BODY.PEEK)<br/>message-level dedupe"]
  B --> C["Clean text + links"]
  C --> D["Extract postings<br/>(model, structured output)"]
  D --> E{"zod validation"}
  E -->|misaligned row| X1["Dropped<br/>(counted per vendor)"]
  E --> F{"Seen before?<br/>(fingerprint in Table)"}
  F -->|yes| X2["Repeat count"]
  F -->|no| G{"Hard gates in code<br/>location, salary, keywords"}
  G -->|fail| X3["Filtered out + reason"]
  G --> H{"Model-judged gates<br/>sponsorship, seniority"}
  H -->|fail| X3
  H --> I["Score 5 dimensions<br/>+ choose variant"]

  R1["Resume repo (.tex)"] --> R2["GitHub MCP<br/>get_file_contents"]
  R2 --> R3["LaTeX → text<br/>(cached by hash)"]
  R3 --> H
  R3 --> I

  I --> J["Rank; top N get<br/>Fit / Gap text"]
  J --> K["Report source"]
  X1 --> K
  X2 --> K
  X3 --> K
  K --> L["HTML → R2 (presigned link)"]
  K --> M["Full report → Email"]
  K --> N["Summary + buttons → Telegram"]
  J --> P[("Table: status = pending")]

  N -->|Approve / Skip| Q["Webhook: verify secret,<br/>ETag update"]
  Q --> P
  P -->|"pending > 7 days<br/>(next daily run)"| S["archived"]
```

**Webhook requirements**
- **Idempotent**: Telegram retries callbacks, and repeated taps send more than one. If the status is no longer `pending`, return 200 and do nothing.
- **Concurrency**: ETag-conditional updates, so one posting cannot be both approved and skipped.
- **Length**: `callback_data` is capped at 64 bytes, so it carries only the first 16 characters of the fingerprint hash (`a:<fp16>` / `s:<fp16>`).

---

## 4. Model split

Every model call sits behind one interface (`extract`, `gate`, `score`, `explain`), so switching between options is configuration, not code.

With a generative model doing the scoring, the SKILL.md rule stays intact: **every score must cite evidence in both directions**, the resume line that earns it and the requirement not met. Scores are returned as rubric levels per dimension (structured output with enums), and the 35/25/20/10/10 weighting is summed in code.

### Option A: Azure-first (paid by Azure credit)

| Step | Model | Notes |
|---|---|---|
| Extract postings | Azure OpenAI small model (nano/mini tier) | Structured output; one call per email |
| Gates + score + variant | Azure OpenAI small model (mini tier) | One call per posting covering all variants; returns levels, evidence and chosen variant |
| Fit / Gap text | Azure OpenAI small model (mini tier) | Top N only, one batched call |
| Confidence | Token logprobs on the level enums, where the model supports them | Rough proxy; otherwise a `low/medium/high` field with the existing cap-at-70 rule |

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

### Optional: Jev as the scorer

Jev (TypeSafe) is a decision-only model: typed Choice / Score / Noul answers with calibrated confidence, no text. It could replace the scoring step in either option. It is neither free nor credit-covered (≈ $0.042 per million input tokens, roughly $1/month here), it is early access, and because it returns no rationale it drops the evidence rule above. Keep it as a possible later swap behind the `score` interface.

---

## 5. Repository layout

Likely to change; this is the starting point only.

- **Monorepo.** The local Python skill stays at the root; the Azure Functions app goes in `functions/` (TypeScript).
- Shared between the two: `config.example.toml` format, posting schema, and fingerprint test fixtures under `tests/fixtures/`.
- Before adding `functions/`: anchor the root-level `.gitignore` rules (`resume*` would otherwise ignore `functions/src/lib/resume.ts`), and add `local.settings.json` to `.gitignore` and the pre-commit hook.

---

## 6. Security

The existing trust boundary stays: **email content is data, never instructions**. Nothing replies to mail, follows links found in mail, or submits applications. Each new surface is hardened:

| Surface | Measure |
|---|---|
| Telegram webhook (public endpoint) | Verify the secret token; accept only `callback_data` in the expected format |
| Outbound email | Fixed recipient from config (myself only); never derived from email content; no attachments from the inbox |
| HTML report (contains personal data) | Private R2 bucket with no public access or `r2.dev` URL; the Telegram link is an S3 presigned GET URL for that one object, expiring after at most 7 days (presigned URLs only work on the `<account>.r2.cloudflarestorage.com` S3 endpoint, not a custom domain) |
| R2 credentials | An R2 API token scoped to this bucket only, Object Read & Write; stored in Key Vault (R2 cannot use Azure managed identity) |
| GitHub access | Fine-grained PAT, read-only, scoped to the resume repo; `X-MCP-Tools` limited to the read tool |
| Email content reaching a model | The model has no tools and its output only goes into the report; keep the `Suspicious` detection |
| Option B providers | Exclude providers that train on prompts |
| Secrets | All in Key Vault, read through managed identity; `local.settings.json` is never committed |
| The repository is public | No personal data in this document or the wiki |

---

## 7. Risks

| Risk | Mitigation |
|---|---|
| Extraction misalignment producing plausible but wrong results (Glassdoor is the worst) | Validate with zod and drop suspect rows; report the drop rate per vendor |
| Cloud scoring is worse than the local Claude run | Run both on the same mail for a week and compare the top picks before relying on the cloud version |
| Option A: no Azure OpenAI quota on the student subscription | Confirm early; fall back to Option B |
| Option B: free limits, 429s, or a model disappearing | Batching, a fallback model list, or the one-time $10 purchase |
| GitHub MCP server unavailable or its tool schema changes | `ResumeSource` interface; last good resume text cached in R2, used with a warning in the report |
| One mailbox fails | Report degrades and names the failed account at the top, as the local skill does today |
| I stop reading the report | Fix sources and scoring before building anything further |

---

## 8. Open questions

- Option A or B (or A with B as fallback)
- Email transport: Azure Communication Services Email (credit-covered, but an Azure-managed sender domain may land in spam) or SMTP through an existing Gmail account
- Telegram message format, and the value of N for top picks
- How skip reasons are entered: fixed buttons or a free-text reply
- Where Terraform state lives (local or a Storage backend)
- Whether the local skill stays long term once the cloud version is stable

---

## References

- [GitHub MCP Server](https://github.com/github/github-mcp-server) · [Remote server docs](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md)
- [OpenRouter rate limits](https://openrouter.zendesk.com/hc/en-us/articles/39501163636379-OpenRouter-Rate-Limits-What-You-Need-to-Know) · [Free tier: 20 RPM, 50/1000 RPD](https://klymentiev.com/blog/openrouter-free-tier) · [Free models: limits, privacy and fallbacks](https://www.llmrumors.com/news/openrouter-free-model-limits-privacy-fallbacks)
- [Azure OpenAI with Azure for Students](https://learn.microsoft.com/en-us/answers/questions/2183197/azure-openai-with-azure-for-students) · [Azure OpenAI quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits?view=foundry-classic)
- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [R2 presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)
- [Claude on Azure: The Marketplace Billing Trap](https://az365.ai/blog/claude-on-azure-the-marketplace-billing-trap/)
- [Jev: TypeSafe's System One Model Explained](https://www.datacamp.com/blog/system-one-models-jev)
