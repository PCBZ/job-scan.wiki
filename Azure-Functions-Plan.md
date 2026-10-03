# job-scan → Azure Functions：方案

> 状态：草案，待 review
> 范围：把 job-scan 从本地 Claude Code skill 扩展为一条在 Azure 上每天自动运行的流水线，报告推送到 Telegram。本地 skill 保留。

---

## 1. 目标

每天早上在 Telegram 收到一条消息：列出新出现的、值得看的职位，带分数、推荐的简历变体，以及每个职位的 Fit / Gap 说明。完整报告是一个 HTML 页面，放在 blob storage 里，消息中附链接。

点消息上的按钮可以 Approve 或 Skip，结果写进跟踪记录。

---

## 2. 关键决策

| 决策 | 结论 | 理由 |
|---|---|---|
| 数据源 | **IMAP 读 job alert 邮件**，不做 scraping | 网站改版或反爬就会失效，scraping 大概率跑不长久；`fetch_mail.py` 已在实际使用中验证过 |
| 简历生成 | **不做 LaTeX 编译** | Flex Consumption 不支持自定义容器，TeX Live 放不进去；改为从现有变体里选一个，并给出强调建议 |
| 编排 | **普通 Azure Functions，不用 Durable** | 每天的运行只需几分钟，回调之后只有一步，等待 7 天靠定时器扫描就行；Durable 的重放、事件溯源机制用不上（见第 7 节） |
| 打分模型 | **Jev** 负责筛选、打分和选变体，**Azure OpenAI 小模型**负责抽取和写文字 | Jev 输出有类型约束、带校准过的置信度，但不生成文字（见第 4 节） |
| 语言 | **TypeScript**（云上），本地 skill 继续用 Python | 避开 Azure 对 Python 版本的支持滞后；用 zod 一份 schema 同时做校验和类型定义 |
| 仓库 | **Monorepo**：本地 skill 留在根目录，云上代码放 `functions/` | 共享 schema、fingerprint 规则和 config 格式，一个人维护一个仓库就够 |
| 通知渠道 | **Telegram** | 开通成本最低，内联按钮可以接 webhook |
| Phase 0（先在本地加推送验证） | **不做** | — |
| Cost Management 预算提醒 | **不设** | — |

---

## 3. 架构

```
timer（每天早上）
  ├─ 扫一遍 Table：超过 7 天仍为 pending 的行 → archived
  ├─ IMAP 收信（只读，BODY.PEEK）→ 清洗 → 消息级去重
  ├─ Azure OpenAI：抽取职位字段（结构化输出 + zod 校验）
  ├─ 职位级去重（fingerprint，存 Table）
  ├─ 代码实现的硬性筛选：地点、薪资、exclude_keywords
  ├─ Jev：用模型判断的筛选（签证 / seniority）+ 五个维度打分 + 选变体
  ├─ Azure OpenAI：只为前 N 名生成 Fit / Gap 文字
  ├─ HTML 报告 → blob（短期 SAS 链接）
  ├─ Telegram 消息（按钮 callback_data = "a:<fp16>" / "s:<fp16>"）
  └─ 每个推荐职位写一行 Table：PK=日期，RK=fp16，status=pending

http（Telegram webhook）
  ├─ 校验 X-Telegram-Bot-Api-Secret-Token
  ├─ 按 fp16 找到对应行，用 ETag 条件更新 status = approved / skipped
  └─ answerCallbackQuery，立即返回
```

**用到的资源**：一个 resource group、Flex Consumption Function App、一个 Storage Account（Table + Blob）、Key Vault（存 IMAP 密码、Telegram token、Jev key）、Application Insights。

**webhook 的要求**
- **幂等**：Telegram 会重发回调，重复点击也会产生多次回调。状态已经不是 `pending` 时直接回 200。
- **并发**：用 ETag 做条件更新，防止同一职位同时被 approve 和 skip。
- **长度**：`callback_data` 上限 64 字节，只放 fingerprint 哈希的前 16 位。

---

## 4. 模型分工

| 步骤 | 模型 | 说明 |
|---|---|---|
| 抽取职位字段 | Azure OpenAI 小模型（mini/nano 档） | 结构化输出；SKILL.md 里那几条校验写成 zod `.refine()`，比如 company 看起来像 `4d` 或城市名时丢弃该行 |
| 地点、薪资、关键词筛选 | 不用模型 | 文档的建议是：代码能算准的就不问模型 |
| 签证、seniority 筛选 | Jev **Noul** | 每条规则问一次，阈值在代码里定 |
| 五个维度打分 | Jev **Score** | 每个维度 4–5 个等级的文字描述，照抄 SKILL.md 的评分表；按 35/25/20/10/10 的加权求和在代码里算 |
| 选简历变体 | Jev **Choice** | 选项就是变体名；两个变体的概率接近时报"either" |
| 置信度 | Jev 校准过的置信度 | 取代"信息太少就封顶 70 分"这条经验规则 |
| Fit / Gap 文字 | Azure OpenAI 小模型 | 只为前 N 名生成 |

**Jev 的限制**：每个请求共 64k token，单个问题 32k；每分钟 1,200 个请求；Score 只能有 2–10 个等级；不输出任何文字或理由。一个"职位 × 变体"组合发一次请求，把所有问题放在一起问。

**Jev 的成本**：每百万输入 token $0.042，输出免费。按每天 50 个职位 × 3 个变体 × 约 5k token 估算，每天约 $0.03。

**Fallback**：Jev 还在 early access，打分要放在一个接口后面，备用实现是 Azure OpenAI 小模型。

**Azure credit 能抵扣哪些**
- ✅ Azure OpenAI（Microsoft 直接提供的服务）
- ❌ Foundry 里的第三方模型（Claude 等走 Marketplace 计费，credit 不抵扣；它们在界面上和其他模型放在一起，没有明显区别）
- ❌ Jev（走 OpenRouter 或 TypeSafe，自付）
- 学生订阅可能默认没有 Azure OpenAI 的部署配额，要先确认，可能需要申请；可用区域一般是 East US、South Central US、West Europe

**风险**：现在 SKILL.md 要求每个分数都写出正反两面证据，这条规则本身就在压分数虚高。Jev 不给理由，这个约束就没了。Phase 1 的验证步骤（第 6 节）专门用来检查这一点。

---

## 5. 仓库结构（Monorepo）

```
job-scan/
├── SKILL.md, scripts/, install.sh     ← 本地 skill，保持原样
├── config.example.toml                ← 两边共用这一份格式
├── tests/fixtures/                    ← 两边共享的测试用例
└── functions/                         ← Azure Functions (TS)
    ├── package.json, tsconfig.json, host.json, .funcignore
    ├── src/functions/daily.ts         ← timer
    ├── src/functions/telegram.ts      ← webhook
    └── src/lib/                       ← imap, clean, fingerprint, score, notify
```

### 必须先修的冲突

1. **`.gitignore` 的规则会在任何层级生效**。`resume*` 会让 `functions/src/lib/resume.ts` 直接被忽略、不报任何错；`data/` 和 `bin/` 也会误伤。把这些改成只匹配根目录（`/data/`、`/reports/`、`/bin/`、`/resume*` 等），再新增 `node_modules/`、`functions/dist/`、`local.settings.json`。
2. **`.githooks/pre-commit`** 的路径规则要加上 `local.settings.json`，这是 Functions 本地运行时存密钥的文件。
3. **skill 软链接**：`install.sh` 把仓库根目录链接到 `~/.claude/skills/job-scan`，`functions/node_modules` 也会出现在 skill 目录里。处理办法是在 SKILL.md 里写明不要搜索 `functions/`。把本地 skill 挪到子目录的改动太大，暂时不做。

### 共享什么

| 内容 | 方式 |
|---|---|
| `config.toml` | 这个文件的设计本来就不放凭据，同一份文件上传到 blob，云上用 `smol-toml` 读 |
| 简历文本 | 本地运行 `resume_text.py --all` 生成 JSON，上传到 blob；`latex_text.py` 不用移植 |
| fingerprint | 在 TS 里重写；`tests/fixtures/` 下放一份"输入 → 期望输出"的 JSON，Python 和 TS 读同一份，保证两边输出完全一致 |

### 移植范围

| 文件 | 处理 |
|---|---|
| `fetch_mail.py`（417 行） | 移植，用 `imapflow` |
| `mail_text.py`（152 行） | 移植 |
| `seen_jobs.py`（120 行） | 移植 `normalize()` / `fingerprint()` |
| `workspace.py` | 大部分被 App Settings、Key Vault、Table 取代 |
| `latex_text.py`、`resume_text.py` | 不移植，留在本地生成简历文本 |
| `install.sh`、`bin/python`、`_bootstrap.py` | 只服务本地，云上用不到 |

### 部署

只从 `functions/` 部署，用 `.funcignore` 排除其余文件。以后接 GitHub Actions 时，给 workflow 加 `paths: functions/**` 过滤条件。

---

## 6. 阶段

### Phase 1：每天收到报告（5–6 天）
- 修 `.gitignore` 和 pre-commit，搭 `functions/` 骨架
- 用 Terraform 建上面列出的资源
- 移植 IMAP、清洗、fingerprint，加上一致性测试
- 抽取、筛选、Jev 打分、Fit/Gap、HTML 报告、Telegram 消息
- **验证**：本地 skill 和云上版本对同一批邮件各跑一周，比较两边前几名是否一致，确认 Jev 的分数没有明显虚高
- **退出标准**：每天早上都收到消息，而且你会读

### Phase 2：关键词与建议（2–3 天）
- ATS 关键词覆盖率（推荐变体的文本对照职位要求，用字符串匹配）
- 每周关键词缺口汇总，比如 "Kubernetes ×4, Kafka ×3"
- 每个前 N 名职位给出"这份简历该强调哪几行"的建议
- **退出标准**：每周缺口汇总有实际参考价值

### Phase 3：在消息里直接操作（3–4 天）
- 实现 webhook、Table 状态流转、7 天自动归档
- Approve：归档，并记录用了哪个变体
- Skip：记录原因，作为以后调整打分的输入
- **退出标准**：几天后点 Approve，状态能正确更新

### Phase 4：运维（2–3 天）
- 在 Application Insights 记录每次运行、每一步的 token 用量
- 故障演练：IMAP 登录失败、Jev 返回 429 或不可用（切到 fallback）、喂一封格式错乱的邮件
- **退出标准**：一个 mailbox 或模型出故障时，报告降级完成，而不是整个运行失败

---

## 7. 为什么不用 Durable Functions

Durable 适合流程长、或者中途要等待多次的场景。它把每一步的结果写进历史表，恢复时从头重放 orchestrator，跳过已完成的步骤。

roadmap 原本列的几个理由，现在都不成立：

| 原来的理由 | 现在 |
|---|---|
| 运行超过 30 分钟 | 几分钟就跑完 |
| 并行打分后汇总 | 量太小，一个循环加并发上限就够 |
| 等按钮回调 | 回调之后只有一步，直接更新 Table |
| 7 天超时 | 每天的 timer 顺便扫描 |
| 失败后从断点续跑 | 重跑一遍即可，去重保证不会重复推送 |

**什么时候再引入**：批准之后出现多步骤、多次等待的流程，比如生成 cover letter → 再次确认 → 3 天没投递提醒 → 两周后追问进展。

---

## 8. 安全

保留原有的信任边界：**邮件内容只当作数据，绝不当作指令**。没有发信、回复、点链接、提交申请这些操作。新增的出口要逐项加固：

| 新增的面 | 措施 |
|---|---|
| Telegram webhook（公网入口） | 校验 secret token；只接受预期格式的 `callback_data` |
| HTML 报告（含个人信息） | 私有容器加短期 SAS 链接，不用公开容器 |
| 邮件内容进入模型 | 模型没有工具可调，输出只写进报告；保留 `Suspicious` 检测 |
| 密钥 | 全部放 Key Vault，Function 用 managed identity 读取；`local.settings.json` 不入库 |
| 仓库是公开的 | 本文档和 wiki 不放任何个人数据 |

---

## 9. 风险

| 风险 | 应对 |
|---|---|
| 抽取错位，生成看似合理但错误的结果（Glassdoor 最容易出问题） | 用 zod 校验并丢弃可疑行；按 vendor 统计被丢弃的比例 |
| Jev 打分质量不如 Claude，又没有理由可以检查 | Phase 1 期间两边并行对比一周；保留 fallback |
| Jev early access 下线或改价 | 接口加 fallback |
| 学生订阅拿不到 Azure OpenAI 配额 | 先确认配额；拿不到时，抽取和 Fit/Gap 改用 OpenRouter 上的小模型（自付） |
| 你不再读报告 | 这是 Phase 1 退出标准要检验的事；如果一直不读，先调整数据源和打分，不要继续往后做 |

---

## 10. 待定

- Telegram 消息的具体格式和前 N 名的 N 取多少
- Skip 原因怎么录入：做成固定按钮，还是回复一段文字
- Terraform state 放在哪里（本地，还是 Storage backend）
- 本地 skill 和云上版本长期都保留，还是云上稳定后本地只用来生成简历文本

---

## 参考

- [Jev: TypeSafe's System One Model Explained](https://www.datacamp.com/blog/system-one-models-jev)
- [How to Use Jev: A practical guide](https://dev.to/valyuai/how-to-use-jev-a-practical-guide-to-typesafes-system-one-model-g5e)
- [Azure OpenAI with Azure for Students](https://learn.microsoft.com/en-us/answers/questions/2183197/azure-openai-with-azure-for-students)
- [Azure OpenAI quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits?view=foundry-classic)
- [Claude on Azure: The Marketplace Billing Trap](https://az365.ai/blog/claude-on-azure-the-marketplace-billing-trap/)
