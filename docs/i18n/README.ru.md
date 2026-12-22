<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 58f241930d7c -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / dao-governance" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/dao-governance" />
  <meta itemprop="programmingLanguage" content="TypeScript 5.7.2 + Cloudflare Workers (`wrangler@^3.109.0`) + Durable Objects SQLite (`ImpactEngineDO`) + Cloudflare Workers AI (`@cf/meta/llama-3.1-8b-instruct`) + GitHub Discussions / `repository_dispatch` bridge" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/docs/i18n/README.ja.md)
> **Роль в управлении (`blockchain-cryptography` · `REPO-037`):** Офчейн-движок граничного консенсуса (Cloudflare Workers + Durable Objects SQLite), 13-уровневый движок **Had-e-Tasar** (предела влияния) и мост автоматического делегирования GitHub для **Мир МетаРанг (MetaRang)** (`REPO-037`). Полностью реализован в одном TypeScript-модуле (`workers/index.ts`, `704` LOC, `ImpactEngineDO`) с Workers AI (`@cf/meta/llama-3.1-8b-instruct`) и **нулем Solidity-контрактов** (`Governor`/`Timelock`/`ERC20Votes`). Четырехуровневый аудит выявил **1 CRITICAL и 2 HIGH дефекта**: `SEC-DAO-01` (**CRITICAL** — `Env.METARANG_SSO_SECRET` объявлен на строке 15 и нигде не проверяется; самодекларируемые поля `ssoConnected`, `citizenId`, `voterLevel: 13` позволяют любому анониму подделывать неограниченные голоса 13-го уровня весом `16,369`), `SEC-DAO-02` (**HIGH** — перезапись активных решений, подмена `ipHash` для обхода анти-Сивилл проверки, вечная блокировка автора при `FLAGGED_COLLUSION`, маржа `> 0` вместо `>= 1` и мертвый `repository_dispatch` на `iranpsc`), и `SEC-DAO-03` (**HIGH** — промпт-инъекция и fail-open AI-фильтра, а также трехсторонний раскол логики с `HadETasarEngine.sol` (`16,896`) и `SimpleDAO` в `token-psd`).
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / dao-governance` (Public Decision DAO — Edge-движок консенсуса и Had-e-Tasar v2.0)

Офчейн-движок граничного консенсуса (Cloudflare Workers + Durable Objects SQLite), 13-уровневый движок **Had-e-Tasar** (предела влияния) и мост автоматического делегирования GitHub для **Мир МетаРанг (MetaRang)** (`REPO-037`). Полностью реализован в одном TypeScript-модуле (`workers/index.ts`, `704` LOC, `ImpactEngineDO`) с Workers AI (`@cf/meta/llama-3.1-8b-instruct`) и **нулем Solidity-контрактов** (`Governor`/`Timelock`/`ERC20Votes`). Четырехуровневый аудит выявил **1 CRITICAL и 2 HIGH дефекта**: `SEC-DAO-01` (**CRITICAL** — `Env.METARANG_SSO_SECRET` объявлен на строке 15 и нигде не проверяется; самодекларируемые поля `ssoConnected`, `citizenId`, `voterLevel: 13` позволяют любому анониму подделывать неограниченные голоса 13-го уровня весом `16,369`), `SEC-DAO-02` (**HIGH** — перезапись активных решений, подмена `ipHash` для обхода анти-Сивилл проверки, вечная блокировка автора при `FLAGGED_COLLUSION`, маржа `> 0` вместо `>= 1` и мертвый `repository_dispatch` на `iranpsc`), и `SEC-DAO-03` (**HIGH** — промпт-инъекция и fail-open AI-фильтра, а также трехсторонний раскол логики с `HadETasarEngine.sol` (`16,896`) и `SimpleDAO` в `token-psd`).

> **Уведомление о безопасности и публичном репозитории:** Никогда не коммитьте приватные ключи, сид-фразы, боевые RPC-ключи, секреты `.env` или незашифрованные учетные данные в публичные ветки, задачи или Pull Request. Сообщайте об уязвимостях смарт-контрактов, DAO и Web3 конфиденциально согласно `SECURITY.md`.

---

## 1. Архитектурная роль и 4D-таксономия управления

Офчейн-движок граничного консенсуса (Cloudflare Workers + Durable Objects SQLite), 13-уровневый движок **Had-e-Tasar** (предела влияния) и мост автоматического делегирования GitHub для **Мир МетаРанг (MetaRang)** (`REPO-037`). Полностью реализован в одном TypeScript-модуле (`workers/index.ts`, `704` LOC, `ImpactEngineDO`) с Workers AI (`@cf/meta/llama-3.1-8b-instruct`) и **нулем Solidity-контрактов** (`Governor`/`Timelock`/`ERC20Votes`). Четырехуровневый аудит выявил **1 CRITICAL и 2 HIGH дефекта**: `SEC-DAO-01` (**CRITICAL** — `Env.METARANG_SSO_SECRET` объявлен на строке 15 и нигде не проверяется; самодекларируемые поля `ssoConnected`, `citizenId`, `voterLevel: 13` позволяют любому анониму подделывать неограниченные голоса 13-го уровня весом `16,369`), `SEC-DAO-02` (**HIGH** — перезапись активных решений, подмена `ipHash` для обхода анти-Сивилл проверки, вечная блокировка автора при `FLAGGED_COLLUSION`, маржа `> 0` вместо `>= 1` и мертвый `repository_dispatch` на `iranpsc`), и `SEC-DAO-03` (**HIGH** — промпт-инъекция и fail-open AI-фильтра, а также трехсторонний раскол логики с `HadETasarEngine.sol` (`16,896`) и `SimpleDAO` в `token-psd`).

| Измерение управления | Верифицированное значение из исходного кода | Канонический источник |
| :--- | :--- | :--- |
| **ID репозитория и пакета** | `REPO-037` · `WORLD-OF-METARANG/dao-governance` · `metaverse-rang-public-decision-dao` (`2.0.0 (Cloudflare Workers + Durable Objects SQLite + Workers AI · Off-Chain Had-e-Tasar Engine)`) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 1 — Научная ветвь** | `blockchain-cryptography` (Web3, Governance, Sovereign Assets & Arbitrum ABI) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 2 — Плоскость исполнения** | `OnChain-Web3-Arbitrum` (`cloudflare-edge-worker`) | `repo-topology/topology/repos.json` |
| **Измерение 3 — Уровень критичности** | `Tier-1-Mission-Critical` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Измерение 4 — Версия аудита и готовность** | `AUDIT-v2026.12.19-R3` · **`76%`** | `audit-engine` Forensic Vault |
| **Базовый коммит SHA (`origin/main`)** | `6030b4f82649c7750b546b26472b195223c7fbce` | `git rev-parse origin/main` |
| **Метрики кодовой базы** | `9` tracked files · `4` non-test modules (`902` LOC) · `0` test files (`0` cases, `0` LOC) · `14` indexed symbols | Direct AST & Git scan of `origin/main` |
| **Статус Web3 и паритета ABI** | `CRITICAL_AUTH_BYPASS_OFFCHAIN_ONLY_NO_ONCHAIN_GOVERNOR` · `0%` ABI parity · 13-Tier Off-Chain Had-e-Tasar Edge Consensus Engine (`ImpactEngineDO`, Tiers 1..13 `1..16,369` units, 24h..336h windows, 3-Layer Anti-Collusion) + GitHub Dispatch Bridge | `audit-engine` Stage `stage8b-web3` |
| **Лицензия и владение кодом** | `AGPL-3.0-only (root LICENSE)` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Атомарные пиры (Atomic-Lock Peers)** | `contracts-citizen-levels`, `token-psc`, `token-psd`, `sso-core`, `github-bale-router`, `ci-actions` | Cross-repo dependency mesh |
| **Основные домены и рабочая группа Bale** | `metarang.com`, `workers.cloudflare.com` · `kv-seed:repo:dao-governance (team_chat_id:4861315173)` | `github-bale-router/kv-seed.json` |

---

## 2. Кросс-репозиторная архитектура и топология Arbitrum One (`42161`)

### 2.1 Блок-схема зависимостей и радиуса поражения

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

### 2.2 Диаграмма последовательности выполнения, управления и проверки ABI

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

## 3. Анатомия кодовой базы и полная матрица экспортируемых символов (AST)

### 3.1 Верифицированная структура каталогов репозитория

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

### 3.2 Полный реестр контрактов, функций и символов

Полный снимок AST из `14` символов архивирован в `WORLD-OF-METARANG/code-graph/snapshots/repos/dao-governance.symbols.json`:

| Символ / Контракт / Артефакт | Тип | Исходный файл и строка |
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

## 4. Контракты, математика управления и трехсторонняя сверка ABI

### 4.1 Матрица сверки контрактов, математики и паритета ABI

| Поверхность контракта / пира | Интерфейс / Спецификация | Статус аудита (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `workers/index.ts` (`ImpactEngineDO`) | Off-chain Cloudflare Durable Object SQLite (`Tiers 1..13: 1..16,369`, `0.85^deltaL` burn, `24h..336h` windows) | CRITICAL (`SEC-DAO-01`: `METARANG_SSO_SECRET` unused; unauthenticated Tier-13 forging) · `0` Solidity contracts |
| `contracts-citizen-levels/HadETasarEngine.sol` v2.4 | On-chain Solidity `^0.8.24` (`Tiers 0..13: 1..16,896 * 1e6`, linear `Math.mulDiv`, `MIN_TIMELOCK_DELAY = 1h`) | DIVERGENT (`SEC-DAO-03`: Tier-13 `16,369` vs `16,896`, missing on-chain burn/decay, no snapshot bridge) |
| `token-psd/PSD.sol` (`SimpleDAO`) | On-chain `onlyOwner` 1-address-1-vote (`token.balanceOf(msg.sender) > 0`, zero quorum/timelock) | CRITICAL SPLIT (`SEC-DAO-03`: incompatible with `Had-e-Tasar` & vulnerable to flash-transfer Sybil splitting) |
| `token-psc` (`PSCTreasury` / `MerkleAirdrop`) | Expects on-chain `TimelockController` for `TIMELOCK_ROLE` / `DEFAULT_ADMIN_ROLE` | UNWIRED (`dao-governance` ships zero on-chain `Governor` or `TimelockController` contracts) |
| `sso-core` & `github-bale-router` | RS256 JWT (`/.well-known/jwks.json` pending `MR-SSO-04`) & Bale Bot notifications | UNWIRED (`METARANG_SSO_SECRET`, `TELEGRAM_BOT_TOKEN`, `BALE_BOT_TOKEN` declared in `Env` but never used) |

### 4.2 Канонический фрагмент интеграции, проверки и защитных ограничений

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

## 5. Точные команды установки, синхронизации, сборки и локальной проверки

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

## 6. Матрица конфигурации среды, сети (`42161`) и границ безопасности

| Ключ конфигурации / Параметр | Область / Сетевая плоскость | Операционная роль и граница безопасности |
| :--- | :--- | :--- |
| `METARANG_SSO_SECRET` (Secret) | `workers/index.ts:15` | CRITICAL (`SEC-DAO-01`): Declared in `Env` interface but **0 references** in code—must enforce JWT/HMAC auth on every POST. |
| `GITHUB_DISPATCH_TOKEN` (Secret) | `workers/index.ts:14,588` | Fine-grained PAT for `repository_dispatch`; `alarm()` ignores HTTP errors and targets deleted listener on legacy `iranpsc`. |
| `GITHUB_OWNER` / `GITHUB_DAO_REPO` | `wrangler.toml:21-22` | Stale legacy `iranpsc` / `Metaverse-Rang-Public-Decision-DAO`—must migrate to `WORLD-OF-METARANG` / `dao-governance`. |
| `PSC_ADVISORS_CREATOR_SHARE_RATIO` | `wrangler.toml:23` (`0.50`) | Declarative `50%` PSC Advisors pool ratio (not read by `workers/index.ts`, emitted only as string constant at line 610). |
| `COOLDOWN_SECONDS` / `MIN_VOTE_UNIT` | `wrangler.toml:24-25` (`60` / `1`) | Hardcoded in `workers/index.ts:427,446` rather than read from `env`. |
| `TELEGRAM_BOT_TOKEN` / `BALE_BOT_TOKEN` | `workers/index.ts:16-17` | Declared optional in `Env` and currently unused; multi-channel routing should delegate via `github-bale-router` RPC. |

---

## 7. Управление Zero-Override `ci-actions@v2` (4 шлюза) и активные находки аудита

### 7.1 Четыре обязательных жестких шлюза CI/CD (Zero-Override)

| Жесткий шлюз | Переиспользуемый workflow (`ci-actions@v2`) | Детерминированная область проверки |
| :--- | :--- | :--- |
| Шлюз 1: `governance` | `reusable-pr-governance.yml@v2` | Проверяет заголовок Conventional Commit, подпись DCO (`Signed-off-by`), `Citizen-ID` (`HM-\d{4,10}`), `Task-UID` и связку `Closes WORLD-OF-METARANG/<repo>#<num>`. |
| Шлюз 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` и `reusable-domain-pr-gates.yml@v2` | Выполняет автоопределение стека, проверки Foundry/Hardhat/Node/JSON/TOML, валидацию схем ABI и строгий контроль переводов строк LF. |
| Шлюз 3: `security-gate` | `reusable-security-gate.yml@v2` | Запускает Gitleaks, Semgrep SAST, Trivy CVE, проверку 40-символьного SHA-пиннинга Actions и AI Red-Team аудит в режиме Zero-Override. |
| Шлюз 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | Проверяет построчное соответствие diff обязательным требованиям связанной задачи `task-hub` и двуязычному отчету `docs/tasks/<TASK-UID>/README.md`. |

### 7.2 Активный реестр находок безопасности, `sharp-edges`, `insecure-defaults` и CI (`AUDIT-v2026.12.19-R3`)

| ID находки | Критичность | Файл:строка и атрибуция коммита | Подтвержденные криминалистические факты и влияние |
| :--- | :---: | :--- | :--- |
| `SEC-DAO-01` | **CRITICAL** | `workers/index.ts:15,243-292,362-418,632-703` (`4ccf2fb | 2026-10-18 | Hossein Ghadiri | Add core functionality for MetaRang DAO`) | **Complete authentication & tier bypass (`METARANG_SSO_SECRET` unused; self-asserted caller identity & Tier-13 forging)** — `Env.METARANG_SSO_SECRET` (line 15) is never referenced anywhere in `workers/index.ts`. Both `POST /public-decision/register` (lines 243-260) and `POST /public-decision/vote` (lines 362-383) accept `ssoConnected`, `citizenId`, `walletAddress`, `creatorLevel`, and `voterLevel` directly from unauthenticated JSON request bodies without verifying an SSO JWT, HMAC signature, EIP-712 wallet signature, or on-chain citizen level. Any anonymous caller can mint unlimited Tier-13 Legislator (`16,369`-unit) votes on first request or crash the Durable Object (`500`) by passing out-of-range levels (`GOVERNANCE_TIERS[level]` unvalidated). |
| `SEC-DAO-02` | **HIGH** | `workers/index.ts:211-214,311,342,373,479,549-614; wrangler.toml:21-22` (`4ccf2fb | 2026-10-18 | Hossein Ghadiri; 0e72210 | 2026-10-18 | Hossein Ghadiri; b0c713c | 2026-12-08 | Hossein Ghadiri`) | **Unauthenticated decision overwrite, untrusted `ipHash` anti-collusion bypass, `FLAGGED_COLLUSION` deadlock & dead dispatch target** — `/public-decision/register` overwrites `decision:${decisionId}` unconditionally without checking whether the decision already exists; `/public-decision/vote` trusts client-supplied `ipHash` instead of hashing `CF-Connecting-IP` (bypassing `maxSameIp >= 5` Sybil detection) and maps any non-`POSITIVE` direction to `NEGATIVE`; `alarm()` leaves `creator.activeCreatedDecisionId` locked forever when `collusionRiskScore >= 0.75` (`FLAGGED_COLLUSION`) with no arbitration unlock endpoint; margin checks `>` (`0.0001`) instead of charter `>= 1` unit; and `repository_dispatch` ignores HTTP errors while posting to legacy `iranpsc/Metaverse-Rang-Public-Decision-DAO` whose listener workflow was deleted in `b0c713c`. |
| `SEC-DAO-03` | **HIGH** | `workers/index.ts:33-47,162-181,660-696 vs contracts-citizen-levels/HadETasarEngine.sol:302-317 & token-psd/PSD.sol:145-216` (`4ccf2fb | 2026-10-18 | Hossein Ghadiri | Add core functionality for MetaRang DAO`) | **Prompt-injectable fail-open AI guardrail & three-way governance split (zero on-chain Governor/Timelock/Snapshot)** — Lines 667-695 interpolate raw user `title` and `specification` into `@cf/meta/llama-3.1-8b-instruct` (prompt-injection surface) and fail open on any exception or malformed JSON (`catch (aiErr) {}`). On-chain governance is fragmented with zero `TimelockController`, zero `ERC20Votes` snapshot protection, a global singleton DO bottleneck (`GLOBAL_METARANG_DAO_V2`), Tier-13 capacity drift (`16,369` vs `16,896` in `HadETasarEngine.sol`), and an incompatible `SimpleDAO` inside `token-psd/PSD.sol`. |
| `SEC-DAO-04` | **MEDIUM** | `package.json; wrangler.toml:4,21-22; docs/DELEGATION_CHARTER.md:51-86; .github/workflows/metarang-core.yml:34` (`e5cd8d2 | 2026-10-18 | Hossein Ghadiri; 4c52403 | 2026-10-18 | Hossein Ghadiri; 6030b4f | 2026-12-17 | hosseinqadiri`) | **Zero automated tests, missing `tsconfig.json`/`package-lock.json`, public `workers_dev = true`, broken charter links & CI queue drift** — Zero unit/integration tests and no `lint`/`typecheck`/`test` scripts exist in `package.json` (no `tsconfig.json` or `package-lock.json`); `wrangler.toml:4` leaves `workers_dev = true` exposing the unauthenticated endpoint publicly; `docs/DELEGATION_CHARTER.md` contains raw citation markers and malformed markdown links inside JSON; and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. Issue-First процесс `task-hub`, начисление XP и 5 хранилищ управления

Каждое изменение смарт-контрактов, воркеров управления, ABI или документации в 40-репозиторной экосистеме **Мир МетаРанг (MetaRang)** проходит единый строгий цикл под управлением `WORLD-OF-METARANG/task-hub`. Прямые пуши в `main` запрещены. Участники привязывают подзадачу через GitHub Sub-Issues API до отправки ветки, подписывают коммиты DCO (`git commit -s`), документируют результат в `docs/tasks/<TASK-UID>/README.md` и открывают PR по 4-секционному шаблону XP Ledger. После слияния `task-hub` начисляет верифицированный инженерный XP, обновляет международное open-source резюме по протоколу `GOV-PROTO-2026-001` и отправляет квитанцию в рабочую группу Bale.

**Синхронизированный архив 5 хранилищ управления (`AUDIT-v2026.12.19-R3` · покрытие `40/40 COMPLETE`):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/dao-governance/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/dao-governance.symbols.json` (`14` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/dao-governance.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/dao-governance-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/dao-governance.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Каноническая роль и слой:** `dao-governance` · `blockchain` / `blockchain-cryptography` (`ci_profile: cloudflare-worker`) — Public-Decision-DAO Had-e-Tasar weighted ERC20Votes governance & edge worker | سامانه حکمرانی غیرمتمرکز DAO و موتور رأی‌گیری وزن‌دار حد تأثیر متارنگ
- **Маршрут доставки GOV-STAGE-11:** Стандартный защищённый `PR -> main` (`dokploy_stage_enabled: false`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Потребители вниз по потоку (`LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-DAO-01`](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/workers/index.ts#L162-L181) (computeProgressiveVoteImpact) · [`ALG-DAO-02`](https://github.com/WORLD-OF-METARANG/dao-governance/blob/main/workers/index.ts#L186-L221) (evaluateCollusionRiskScore) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
