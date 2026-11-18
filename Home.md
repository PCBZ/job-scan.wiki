Welcome to the job-scan wiki!

- [[Local Skill Guide|Local-Skill-Guide]] — the local skill in detail: requirements and why, mailboxes and providers, resume variants, the scripts, and design decisions (moved from the README)
- [[Azure Functions Plan|Azure-Functions-Plan]] — plan for extending job-scan to Azure Functions (shipped, v0.1.20 to v0.2.4)
- [[Evaluation Plan|Evaluation-Plan]] — scoring the daily workflow without labels or an LLM judge: run records, online metrics and alerts, code-based evaluators in Microsoft Foundry (shipped, v0.1.20 to v0.2.4)
- [[Cost Optimization|Cost-Optimization]] — what the daily run spends on Azure OpenAI and Jev: $1.69 → $0.14 a day over four rounds (#112, #115, #118; #136; #146 and one resume; extraction on gpt-5.4-nano, #148), why judge evidence missed, and what's next
- [[Jobspy Plan|Jobspy-Plan]] — adding python-jobspy as a second posting source, with its own Python Function App and a new collect function that merges mail and jobspy postings (shipped, v0.1.20 to v0.2.4)
