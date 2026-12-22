<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 58f241930d7c -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / dao-governance" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/dao-governance" />
  <meta itemprop="programmingLanguage" content="TypeScript 5.7.2 + Cloudflare Workers (`wrangler@^3.109.0`) + Durable Objects SQLite (`ImpactEngineDO`) + Cloudflare Workers AI (`@cf/meta/llama-3.1-8b-instruct`) + GitHub Discussions / `repository_dispatch` bridge" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.ja.md)
> **نقش حاکمیتی (`blockchain-cryptography` · `REPO-037`):** موتور اجماع لبه شبکه (Cloudflare Workers + Durable Objects SQLite)، محاسبه‌گر ۱۳ لایه **حدّ تأثیر (Had-e-Tasar)** و پل تفویض خودکار گیت‌هاب برای **متاورس رنگ (متارنگ)** (`REPO-037`، `Public Decision DAO`). تمامی منطق در یک فایل TypeScript (`workers/index.ts`، `704` خط کد، `ImpactEngineDO`) همراه با مدل `@cf/meta/llama-3.1-8b-instruct` پیاده‌سازی شده و **هیچ قرارداد هوشمند Solidity (Governor/Timelock/ERC20Votes)** در مخزن وجود ندارد. ممیزی ۴ لایه **۱ یافته CRITICAL و ۲ یافته HIGH** را ثبت کرد: `SEC-DAO-01` (**CRITICAL** — کلید `METARANG_SSO_SECRET` در خط ۱۵ تعریف شده اما هرگز استفاده نمی‌شود؛ پذیرش مستقیم `ssoConnected`، `citizenId` و `voterLevel: 13` از بدنه JSON به هر مهاجم ناشناس اجازه جعل بی‌نهایت رأی سطح ۱۳ با وزن `16,369` می‌دهد)، `SEC-DAO-02` (**HIGH** — بازنویسی بی‌قیدوشرط تصمیمات فعال، امکان جعل `ipHash` برای دور زدن سپر ضد تبانی، بن‌بست دائمی سازنده در `FLAGGED_COLLUSION` و ارسال `repository_dispatch` به مخزن منسوخ `iranpsc`) و `SEC-DAO-03` (**HIGH** — تزریق پرامپت و Fail-Open در گیت هوش مصنوعی و گسست سه‌گانه حاکمیت با `HadETasarEngine.sol` (`16,896`) و `SimpleDAO` در `token-psd`).
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / dao-governance` (دائو تصمیم‌گیری عمومی — موتور اجماع لبه شبکه و حدّ تأثیر نسخه ۲.۰)

موتور اجماع لبه شبکه (Cloudflare Workers + Durable Objects SQLite)، محاسبه‌گر ۱۳ لایه **حدّ تأثیر (Had-e-Tasar)** و پل تفویض خودکار گیت‌هاب برای **متاورس رنگ (متارنگ)** (`REPO-037`، `Public Decision DAO`). تمامی منطق در یک فایل TypeScript (`workers/index.ts`، `704` خط کد، `ImpactEngineDO`) همراه با مدل `@cf/meta/llama-3.1-8b-instruct` پیاده‌سازی شده و **هیچ قرارداد هوشمند Solidity (Governor/Timelock/ERC20Votes)** در مخزن وجود ندارد. ممیزی ۴ لایه **۱ یافته CRITICAL و ۲ یافته HIGH** را ثبت کرد: `SEC-DAO-01` (**CRITICAL** — کلید `METARANG_SSO_SECRET` در خط ۱۵ تعریف شده اما هرگز استفاده نمی‌شود؛ پذیرش مستقیم `ssoConnected`، `citizenId` و `voterLevel: 13` از بدنه JSON به هر مهاجم ناشناس اجازه جعل بی‌نهایت رأی سطح ۱۳ با وزن `16,369` می‌دهد)، `SEC-DAO-02` (**HIGH** — بازنویسی بی‌قیدوشرط تصمیمات فعال، امکان جعل `ipHash` برای دور زدن سپر ضد تبانی، بن‌بست دائمی سازنده در `FLAGGED_COLLUSION` و ارسال `repository_dispatch` به مخزن منسوخ `iranpsc`) و `SEC-DAO-03` (**HIGH** — تزریق پرامپت و Fail-Open در گیت هوش مصنوعی و گسست سه‌گانه حاکمیت با `HadETasarEngine.sol` (`16,896`) و `SimpleDAO` در `token-psd`).

> **اعلان امنیتی و مخزن عمومی:** هرگز کلیدهای خصوصی (Private Key)، عبارت‌های بازیابی، کلیدهای RPC عملیاتی، فایل‌های `.env` محرمانه یا اعتبارنامه‌های رمزنگاری‌نشده را در شاخه‌ها، ایشوها یا Pull Requestهای عمومی ثبت نکنید. آسیب‌پذیری‌های قرارداد هوشمند، دائو و Web3 را صرفاً به‌صورت محرمانه مطابق `SECURITY.md` گزارش دهید.

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

موتور اجماع لبه شبکه (Cloudflare Workers + Durable Objects SQLite)، محاسبه‌گر ۱۳ لایه **حدّ تأثیر (Had-e-Tasar)** و پل تفویض خودکار گیت‌هاب برای **متاورس رنگ (متارنگ)** (`REPO-037`، `Public Decision DAO`). تمامی منطق در یک فایل TypeScript (`workers/index.ts`، `704` خط کد، `ImpactEngineDO`) همراه با مدل `@cf/meta/llama-3.1-8b-instruct` پیاده‌سازی شده و **هیچ قرارداد هوشمند Solidity (Governor/Timelock/ERC20Votes)** در مخزن وجود ندارد. ممیزی ۴ لایه **۱ یافته CRITICAL و ۲ یافته HIGH** را ثبت کرد: `SEC-DAO-01` (**CRITICAL** — کلید `METARANG_SSO_SECRET` در خط ۱۵ تعریف شده اما هرگز استفاده نمی‌شود؛ پذیرش مستقیم `ssoConnected`، `citizenId` و `voterLevel: 13` از بدنه JSON به هر مهاجم ناشناس اجازه جعل بی‌نهایت رأی سطح ۱۳ با وزن `16,369` می‌دهد)، `SEC-DAO-02` (**HIGH** — بازنویسی بی‌قیدوشرط تصمیمات فعال، امکان جعل `ipHash` برای دور زدن سپر ضد تبانی، بن‌بست دائمی سازنده در `FLAGGED_COLLUSION` و ارسال `repository_dispatch` به مخزن منسوخ `iranpsc`) و `SEC-DAO-03` (**HIGH** — تزریق پرامپت و Fail-Open در گیت هوش مصنوعی و گسست سه‌گانه حاکمیت با `HadETasarEngine.sol` (`16,896`) و `SimpleDAO` در `token-psd`).

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده از کد منبع | مرجع رسمی |
| :--- | :--- | :--- |
| **شناسه مخزن و بسته** | `REPO-037` · `WORLD-OF-METARANG/dao-governance` · `metaverse-rang-public-decision-dao` (`2.0.0 (Cloudflare Workers + Durable Objects SQLite + Workers AI · Off-Chain Had-e-Tasar Engine)`) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۱ — شاخه علمی** | `blockchain-cryptography` (Web3, Governance, Sovereign Assets & Arbitrum ABI) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۲ — لایه اجرایی** | `OnChain-Web3-Arbitrum` (`cloudflare-edge-worker`) | `repo-topology/topology/repos.json` |
| **بُعد ۳ — سطح حیاتی بودن** | `Tier-1-Mission-Critical` | `executive-specs/architecture/org-40-taxonomy.json` |
| **بُعد ۴ — نسخه بازرسی و امتیاز آمادگی** | `AUDIT-v2026.12.19-R3` · **`76%`** | `audit-engine` Forensic Vault |
| **کامیت پایه (`origin/main`)** | `6030b4f82649c7750b546b26472b195223c7fbce` | `git rev-parse origin/main` |
| **ابعاد و ردپای کد منبع** | `9` tracked files · `4` non-test modules (`902` LOC) · `0` test files (`0` cases, `0` LOC) · `14` indexed symbols | Direct AST & Git scan of `origin/main` |
| **وضعیت ممیزی Web3 و ABI** | `CRITICAL_AUTH_BYPASS_OFFCHAIN_ONLY_NO_ONCHAIN_GOVERNOR` · `0%` ABI parity · 13-Tier Off-Chain Had-e-Tasar Edge Consensus Engine (`ImpactEngineDO`, Tiers 1..13 `1..16,369` units, 24h..336h windows, 3-Layer Anti-Collusion) + GitHub Dispatch Bridge | `audit-engine` Stage `stage8b-web3` |
| **لایسنس و مالکیت کد** | `AGPL-3.0-only (root LICENSE)` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **همسایگان قفل اتمی** | `contracts-citizen-levels`, `token-psc`, `token-psd`, `sso-core`, `github-bale-router`, `ci-actions` | Cross-repo dependency mesh |
| **دامنه‌های اصلی و گروه بله** | `metarang.com`, `workers.cloudflare.com` · `kv-seed:repo:dao-governance (team_chat_id:4861315173)` | `github-bale-router/kv-seed.json` |

---

## ۲. معماری میان‌مخزنی و توپولوژی شبکه Arbitrum One (`42161`)

### ۲.۱ نمودار جریان وابستگی‌ها و شعاع انفجار میان‌مخزنی

```mermaid
flowchart LR
    CLIENT["MetaRang Web / Telegram / Bale Clients"] -->|"POST /register & /vote [SEC-DAO-01 CRITICAL: Unauthenticated!]"| WORKER["Cloudflare Worker default.fetch (workers/index.ts)"]
    WORKER -->|"AI Semantic Guardrail [SEC-DAO-03: Prompt Injection + Fail-Open]"| LLAMA["Workers AI (@cf/meta/llama-3.1-8b-instruct)"]
    WORKER -->|"Singleton GLOBAL_METARANG_DAO_V2"| DO["ImpactEngineDO (Durable Object SQLite + Alarms)"]
    DO -->|"alarm() -> repository_dispatch [SEC-DAO-02: iranpsc dead target]"| GH["GitHub Actions (listener workflow deleted in b0c713c)"]
    SSO["sso-core (RS256 JWT)"] -.->|"METARANG_SSO_SECRET UNUSED [SEC-DAO-01]"| WORKER
    HDE["contracts-citizen-levels/HadETasarEngine.sol (Tier-13: 16,896)"] -.->|"527-Unit Drift vs 16,369 [SEC-DAO-03]"| DO
    PSD["token-psd/PSD.sol (SimpleDAO 1-wei Sybil)"] -.->|"3-Way Governance Split"| DO
```

### ۲.۲ نمودار توالی اجرا، حاکمیت و راستی‌آزمایی ABI

```mermaid
sequenceDiagram
    participant Caller as Unauthenticated Caller (No JWT Checked!)
    participant Edge as Worker Fetch + AI Guardrail
    participant DO as ImpactEngineDO (Singleton SQLite)
    participant GH as GitHub API (iranpsc legacy target)
    Caller->>Edge: POST /public-decision/register {ssoConnected:true, creatorLevel:13, ...}
    Edge->>Edge: Llama 3.1 8B semantic tier check [catch -> fail-open]
    Edge->>DO: Forward to GLOBAL_METARANG_DAO_V2
    DO->>DO: Lock 100% intrinsic capacity & overwrite decision:DEC-YYYY-XXXX [SEC-DAO-02]
    Caller->>DO: POST /public-decision/vote {voterLevel:13, ipHash:random}
    DO->>DO: Apply 0.85^deltaL burn & 2^floor(deltaL/2) decay (JS float)
    DO->>DO: alarm() fires -> Anti-Collusion (>=0.75 deadlocks creator!) -> Quorum/Margin
    DO->>GH: POST /repos/iranpsc/.../dispatches [HTTP status unchecked]
```

---

## ۳. کالبدشکافی کد منبع و ماتریس کامل نمادهای استخراج‌شده (AST)

### ۳.۱ ساختار دایرکتوری‌های راستی‌آزمایی‌شده مخزن

```text
dao-governance/
├── .github/
│   ├── CODEOWNERS                            # Canonical @hosseinqadiri ownership
│   ├── DISCUSSION_TEMPLATE/public-decisions.yml # GitHub Discussions intake form (113 LOC)
│   └── workflows/metarang-core.yml           # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-DAO-04)
├── docs/
│   └── DELEGATION_CHARTER.md                 # 5-stage delegation matrix (117 LOC; raw citation/link artifacts)
├── workers/
│   └── index.ts                              # Entire DAO engine + ImpactEngineDO (704 LOC; CRITICAL SEC-DAO-01)
├── wrangler.toml                             # Cloudflare Worker/DO config (workers_dev=true, legacy iranpsc)
├── package.json                              # dev/deploy/tail scripts only (0 test/lint/typecheck, no lockfile)
├── GEMINI.md                                 # Canonical AI context synchronized with repo-topology
├── LICENSE                                   # GNU AGPL-3.0-only
└── README.md                                 # 7-language synchronized documentation
```

### ۳.۲ فهرست کامل قراردادها، توابع و نمادهای اکسپورت‌شده

اسنپ‌شات کامل `14` نماد AST در مسیر `WORLD-OF-METARANG/code-graph/snapshots/repos/dao-governance.symbols.json` بایگانی شده است:

| نماد / قرارداد / آرتیفکت | نوع | فایل منبع و شماره خط |
| :--- | :--- | :--- |
| `Env` | `interface` | `workers/index.ts:9` |
| `RoleTierConfig` | `interface` | `workers/index.ts:23` |
| `GOVERNANCE_TIERS` | `constant` | `workers/index.ts:33` |
| `CitizenState` | `interface` | `workers/index.ts:52` |
| `VoteRecord` | `interface` | `workers/index.ts:68` |
| `DecisionState` | `interface` | `workers/index.ts:79` |
| `synchronizeCitizenRecharge` | `function` | `workers/index.ts:110` |
| `computeProgressiveVoteImpact` | `function` | `workers/index.ts:162` |
| `evaluateCollusionRiskScore` | `function` | `workers/index.ts:186` |
| `ImpactEngineDO` | `class` | `workers/index.ts:226` |
| `ImpactEngineDO.fetch` | `method` | `workers/index.ts:235` |
| `ImpactEngineDO.alarm` | `method` | `workers/index.ts:534` |
| `default.fetch` | `handler` | `workers/index.ts:632` |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |

---

## ۴. قراردادها، ریاضیات حاکمیتی و تطبیق سه‌جانبه ABI

### ۴.۱ ماتریس راستی‌آزمایی قراردادها، ریاضیات و انطباق ABI

| سطح قرارداد / همسایه | اینترفیس / مشخصات فنی | وضعیت راستی‌آزمایی ممیزی (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `workers/index.ts` (`ImpactEngineDO`) | Off-chain Cloudflare Durable Object SQLite (`Tiers 1..13: 1..16,369`, `0.85^deltaL` burn, `24h..336h` windows) | CRITICAL (`SEC-DAO-01`: `METARANG_SSO_SECRET` unused; unauthenticated Tier-13 forging) · `0` Solidity contracts |
| `contracts-citizen-levels/HadETasarEngine.sol` v2.4 | On-chain Solidity `^0.8.24` (`Tiers 0..13: 1..16,896 * 1e6`, linear `Math.mulDiv`, `MIN_TIMELOCK_DELAY = 1h`) | DIVERGENT (`SEC-DAO-03`: Tier-13 `16,369` vs `16,896`, missing on-chain burn/decay, no snapshot bridge) |
| `token-psd/PSD.sol` (`SimpleDAO`) | On-chain `onlyOwner` 1-address-1-vote (`token.balanceOf(msg.sender) > 0`, zero quorum/timelock) | CRITICAL SPLIT (`SEC-DAO-03`: incompatible with `Had-e-Tasar` & vulnerable to flash-transfer Sybil splitting) |
| `token-psc` (`PSCTreasury` / `MerkleAirdrop`) | Expects on-chain `TimelockController` for `TIMELOCK_ROLE` / `DEFAULT_ADMIN_ROLE` | UNWIRED (`dao-governance` ships zero on-chain `Governor` or `TimelockController` contracts) |
| `sso-core` & `github-bale-router` | RS256 JWT (`/.well-known/jwks.json` pending `MR-SSO-04`) & Bale Bot notifications | UNWIRED (`METARANG_SSO_SECRET`, `TELEGRAM_BOT_TOKEN`, `BALE_BOT_TOKEN` declared in `Env` but never used) |

### ۴.۲ الگوی رسمی یکپارچه‌سازی، راستی‌آزمایی و گارد امنیتی

```typescript
// Required P0 Authentication & Bounds Guardrail (MR-DAO-01-AUTH-DO-HARDEN):
const authHeader = request.headers.get("Authorization") || "";
if (!authHeader.startsWith("Bearer ")) {
  return Response.json({ error: "UNAUTHORIZED" }, { status: 401 });
}
const claims = await verifySsoJwt(authHeader.slice(7), env.METARANG_SSO_SECRET);
const citizenId = claims.citizen_id; // NEVER trust request body identity or role tier
const verifiedLevel = await fetchOnChainCitizenLevel(claims.wallet_address, env);
if (!Number.isInteger(verifiedLevel) || verifiedLevel < 1 || verifiedLevel > 13) {
  return Response.json({ error: "INVALID_TIER" }, { status: 403 });
}
const serverIpHash = await hmacSha256Hex(env.METARANG_SSO_SECRET, request.headers.get("CF-Connecting-IP") || "");
```

---

## ۵. دستورات دقیق نصب، همگام‌سازی، بیلد و اعتبارسنجی محلی

```bash
# 1. Validate Worker manifest & Cloudflare wrangler.toml
python3 -m json.tool package.json > /dev/null
python3 -c "import tomllib, pathlib; tomllib.loads(pathlib.Path('wrangler.toml').read_text()); print('wrangler.toml OK')"

# 2. Verify zero CRLF endings across all tracked files
! grep -rn $'\r' workers/ docs/ wrangler.toml package.json

# 3. Run local Wrangler dev worker (after installing devDependencies)
npm install && npm run dev
```

---

## ۶. ماتریس پیکربندی محیط اجرا، شبکه (`42161`) و مرزهای امنیتی

| کلید پیکربندی / پارامتر | دامنه / لایه شبکه | نقش عملیاتی و مرز امنیتی |
| :--- | :--- | :--- |
| `METARANG_SSO_SECRET` (Secret) | `workers/index.ts:15` | CRITICAL (`SEC-DAO-01`): Declared in `Env` interface but **0 references** in code—must enforce JWT/HMAC auth on every POST. |
| `GITHUB_DISPATCH_TOKEN` (Secret) | `workers/index.ts:14,588` | Fine-grained PAT for `repository_dispatch`; `alarm()` ignores HTTP errors and targets deleted listener on legacy `iranpsc`. |
| `GITHUB_OWNER` / `GITHUB_DAO_REPO` | `wrangler.toml:21-22` | Stale legacy `iranpsc` / `Metaverse-Rang-Public-Decision-DAO`—must migrate to `WORLD-OF-METARANG` / `dao-governance`. |
| `PSC_ADVISORS_CREATOR_SHARE_RATIO` | `wrangler.toml:23` (`0.50`) | Declarative `50%` PSC Advisors pool ratio (not read by `workers/index.ts`, emitted only as string constant at line 610). |
| `COOLDOWN_SECONDS` / `MIN_VOTE_UNIT` | `wrangler.toml:24-25` (`60` / `1`) | Hardcoded in `workers/index.ts:427,446` rather than read from `env`. |
| `TELEGRAM_BOT_TOKEN` / `BALE_BOT_TOKEN` | `workers/index.ts:16-17` | Declared optional in `Env` and currently unused; multi-channel routing should delegate via `github-bale-router` RPC. |

---

## ۷. حاکمیت ۴ دروازه‌ای Zero-Override (`ci-actions@v2`) و یافته‌های ممیزی فعال

### ۷.۱ چهار دروازه سخت‌گیرانه و اجباری CI/CD (Zero-Override)

| دروازه سخت‌گیرانه | ورک‌فلو قابل‌استفاده‌مجدد (`ci-actions@v2`) | دامنه اعمال قطعی |
| :--- | :--- | :--- |
| دروازه ۱: `governance` | `reusable-pr-governance.yml@v2` | راستی‌آزمایی عنوان Conventional Commit، امضای DCO (`Signed-off-by`)، شناسه شهروندی `Citizen-ID` (`HM-\d{4,10}`)، `Task-UID` و اتصال `Closes WORLD-OF-METARANG/<repo>#<num>`. |
| دروازه ۲: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` و `reusable-domain-pr-gates.yml@v2` | تشخیص خودکار پشته فناوری، اعتبارسنجی Foundry/Hardhat/Node/JSON/TOML، بررسی اسکیمای ABI و پایش سخت‌گیرانه خط‌پایانی LF. |
| دروازه ۳: `security-gate` | `reusable-security-gate.yml@v2` | اجرای اسکن سکرت Gitleaks، تحلیل ایستای Semgrep SAST، اسکن وابستگی Trivy، پین ۴۰ کاراکتری SHA اکشن‌ها و ممیزی AI Red-Team تحت سیاست Zero-Override. |
| دروازه ۴: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | ممیزی خط‌به‌خط تغییرات PR در برابر مشخصات اجباری تسک مرتبط در `task-hub` و سند دوزبانه تحویل `docs/tasks/<TASK-UID>/README.md`. |

### ۷.۲ فهرست پایش یافته‌های قرارداد هوشمند، `sharp-edges`، `insecure-defaults` و CI (`AUDIT-v2026.12.19-R3`)

| شناسه یافته | شدت | مرجع فایل:خط و منشأ کامیت | شواهد کالبدشکافی و اثر امنیتی |
| :--- | :---: | :--- | :--- |
| `SEC-DAO-01` | **CRITICAL** | `workers/index.ts:15,243-292,362-418,632-703` (`4ccf2fb | 2026-10-18 | Hossein Ghadiri | Add core functionality for MetaRang DAO`) | **Complete authentication & tier bypass (`METARANG_SSO_SECRET` unused; self-asserted caller identity & Tier-13 forging)** — `Env.METARANG_SSO_SECRET` (line 15) is never referenced anywhere in `workers/index.ts`. Both `POST /public-decision/register` (lines 243-260) and `POST /public-decision/vote` (lines 362-383) accept `ssoConnected`, `citizenId`, `walletAddress`, `creatorLevel`, and `voterLevel` directly from unauthenticated JSON request bodies without verifying an SSO JWT, HMAC signature, EIP-712 wallet signature, or on-chain citizen level. Any anonymous caller can mint unlimited Tier-13 Legislator (`16,369`-unit) votes on first request or crash the Durable Object (`500`) by passing out-of-range levels (`GOVERNANCE_TIERS[level]` unvalidated). |
| `SEC-DAO-02` | **HIGH** | `workers/index.ts:211-214,311,342,373,479,549-614; wrangler.toml:21-22` (`4ccf2fb | 2026-10-18 | Hossein Ghadiri; 0e72210 | 2026-10-18 | Hossein Ghadiri; b0c713c | 2026-12-08 | Hossein Ghadiri`) | **Unauthenticated decision overwrite, untrusted `ipHash` anti-collusion bypass, `FLAGGED_COLLUSION` deadlock & dead dispatch target** — `/public-decision/register` overwrites `decision:${decisionId}` unconditionally without checking whether the decision already exists; `/public-decision/vote` trusts client-supplied `ipHash` instead of hashing `CF-Connecting-IP` (bypassing `maxSameIp >= 5` Sybil detection) and maps any non-`POSITIVE` direction to `NEGATIVE`; `alarm()` leaves `creator.activeCreatedDecisionId` locked forever when `collusionRiskScore >= 0.75` (`FLAGGED_COLLUSION`) with no arbitration unlock endpoint; margin checks `>` (`0.0001`) instead of charter `>= 1` unit; and `repository_dispatch` ignores HTTP errors while posting to legacy `iranpsc/Metaverse-Rang-Public-Decision-DAO` whose listener workflow was deleted in `b0c713c`. |
| `SEC-DAO-03` | **HIGH** | `workers/index.ts:33-47,162-181,660-696 vs contracts-citizen-levels/HadETasarEngine.sol:302-317 & token-psd/PSD.sol:145-216` (`4ccf2fb | 2026-10-18 | Hossein Ghadiri | Add core functionality for MetaRang DAO`) | **Prompt-injectable fail-open AI guardrail & three-way governance split (zero on-chain Governor/Timelock/Snapshot)** — Lines 667-695 interpolate raw user `title` and `specification` into `@cf/meta/llama-3.1-8b-instruct` (prompt-injection surface) and fail open on any exception or malformed JSON (`catch (aiErr) {}`). On-chain governance is fragmented with zero `TimelockController`, zero `ERC20Votes` snapshot protection, a global singleton DO bottleneck (`GLOBAL_METARANG_DAO_V2`), Tier-13 capacity drift (`16,369` vs `16,896` in `HadETasarEngine.sol`), and an incompatible `SimpleDAO` inside `token-psd/PSD.sol`. |
| `SEC-DAO-04` | **MEDIUM** | `package.json; wrangler.toml:4,21-22; docs/DELEGATION_CHARTER.md:51-86; .github/workflows/metarang-core.yml:34` (`e5cd8d2 | 2026-10-18 | Hossein Ghadiri; 4c52403 | 2026-10-18 | Hossein Ghadiri; 6030b4f | 2026-12-17 | hosseinqadiri`) | **Zero automated tests, missing `tsconfig.json`/`package-lock.json`, public `workers_dev = true`, broken charter links & CI queue drift** — Zero unit/integration tests and no `lint`/`typecheck`/`test` scripts exist in `package.json` (no `tsconfig.json` or `package-lock.json`); `wrangler.toml:4` leaves `workers_dev = true` exposing the unauthenticated endpoint publicly; `docs/DELEGATION_CHARTER.md` contains raw citation markers and malformed markdown links inside JSON; and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## ۸. گردش‌کار ایشومحور `task-hub`، انتساب امتیاز XP و ۵ خزانه حاکمیتی

هرگونه تغییر در قراردادهای هوشمند، ورکرهای حاکمیتی، فایل‌های ABI یا مستندات در اکوسیستم ۴۰ مخزنی **متاورس رنگ (متارنگ)** تابع چرخه واحد ایشومحور تحت مدیریت `WORLD-OF-METARANG/task-hub` است. پوش مستقیم روی شاخه `main` مطلقاً ممنوع است. مشارکت‌کنندگان پیش از پوش هر شاخه باید `Task-UID` تاییدشده را در `task-hub` بازیابی کنند، زیر‌ایشوی مخزن مقصد را از طریق Sub-Issues API متصل نمایند، هر کامیت را با DCO (`git commit -s`) امضا کنند، اقلام تحویلی را در سند دوزبانه `docs/tasks/<TASK-UID>/README.md` مستند سازند و PR را با قالب ۴ بخشی XP Ledger ثبت کنند. پس از ادغام، `task-hub` امتیاز XP مهندسی را محاسبه کرده، رزومه بین‌المللی متن‌باز مجری را مطابق پروتکل `GOV-PROTO-2026-001` به‌روزرسانی کرده و رسید ۱۱ فیلدی امضاشده را به گروه کاری بله ارسال می‌کند.

**آرشیو همگام‌شده ۵ خزانه حاکمیتی (`AUDIT-v2026.12.19-R3` · پوشش کامل `40/40 COMPLETE`):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/dao-governance/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/dao-governance.symbols.json` (`14` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/dao-governance.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/dao-governance-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/dao-governance.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **نقش رسمی و لایهٔ معماری:** `dao-governance` · `blockchain` / `blockchain-cryptography` (`ci_profile: cloudflare-worker`) — Public-Decision-DAO Had-e-Tasar weighted ERC20Votes governance & edge worker | سامانه حکمرانی غیرمتمرکز DAO و موتور رأی‌گیری وزن‌دار حد تأثیر متارنگ
- **مسیر تحویل GOV-STAGE-11:** مسیر استاندارد `PR -> main` با گیت‌های حاکمیتی (`dokploy_stage_enabled: false`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-DAO-01`](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/workers/index.ts#L162-L181) (computeProgressiveVoteImpact) · [`ALG-DAO-02`](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/workers/index.ts#L186-L221) (evaluateCollusionRiskScore) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
