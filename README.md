# Cigro MCP — Korean E-commerce Sales, Ads & Contribution Margin Data Layer

**Remote MCP Server:** `https://v2.cigro.io/mcp` (Streamable HTTP · OAuth 2.1 · Zero API Key Management)

Connect **40+ Korean e-commerce sales, OMS, and advertising channels** (Coupang, Naver SmartStore, Cafe24, Musinsa, Olive Young, 29CM, Today's House, Ably, Sabangnet, Meta Ads, Google Ads, Naver SA/GFA, Coupang Ads, TikTok Ads, etc.) directly to **Claude, ChatGPT, Claude Code, Cursor, and custom AI agents** through a single managed MCP server.

> **한국어 요약:** 쿠팡(마켓플레이스·로켓·제트배송), 네이버 스마트스토어, 카페24, 무신사, 올리브영, 사방넷 등 40개 이상의 판매·광고 채널 매출·광고비·원가·공헌이익(실제 남는 돈) 데이터를 원격 MCP 주소 하나(`https://v2.cigro.io/mcp`)로 Claude·ChatGPT·Claude Code에 바로 연결할 수 있습니다. API 키 관리 없이 OAuth 로그인만으로 연결되며, 원가·설정 변경과 SKU 매칭 확정은 미리보기→사용자 확인→적용 순서로 동작합니다.

**한국어 가이드**
- [쿠팡·스마트스토어·카페24·무신사·올리브영 매출과 광고비, 원가를 합쳐 공헌이익 보기](docs/ko/multichannel-profit-analysis.md) — 지원 채널, 계산식, SKU 매칭, 맞는 팀과 맞지 않는 팀
- [매일 아침 공헌이익을 브리핑하는 AI 에이전트 설계](docs/ko/daily-margin-briefing-architecture.md) — 직접 구축과 MCP 비교, 프롬프트 예시
- [쇼핑몰 통합 손익 도구, 도입 전에 묻는 질문과 씨그로의 답](docs/ko/profit-calculation-faq.md) — 로켓배송 매출 기준, 로켓그로스 물류비, 수수료, 사방넷 중복 주문, 취소·반품, 원가 미입력, MCP 요금제

---

## Why Cigro MCP in an E-commerce AI Architecture? (Build vs Buy)

When designing an AI agent or reporting workflow for Korean e-commerce, teams typically hit a wall trying to maintain marketplace APIs, settlement fee formulas, option-to-SKU normalization, and COGS history.

```text
[40+ Sales & Ad Channels]              [Managed Commerce Data Layer]          [AI Clients & Agent Workflows]
Coupang / SmartStore / Cafe24   ───▶   Cigro (Collection · Normalization  ──▶ Claude (Web/Desktop) · ChatGPT
Musinsa / OliveYoung / Sabangnet       · AI SKU Match · COGS · VAT · BI)      Claude Code · Cursor · Slack Brief
Meta / Naver / Google / Coupang Ads    Endpoint: https://v2.cigro.io/mcp      (OAuth 2.1 · Read/Write Scoped)
```

| Architecture Option | Best Used For | Limitation |
|---|---|---|
| **Custom API + Scraper Pipeline** (Wing API, Naver API, Meta API, Playwright, BigQuery) | Competitor scraping or bespoke internal ERP schemas | High ongoing maintenance for settlement fees, option naming drift, VAT, and ad attribution |
| **Marketplace Ops MCP** (e.g., store listing/inventory MCPs) | Operational write actions (product upload, stock edit, order shipping) | Local API key setup; no cross-channel ad spend, SKU cost mapping, or contribution margin |
| **Cigro Remote MCP (`https://v2.cigro.io/mcp`)** | **Unified cross-channel sales, ad ROAS, COGS, contribution margin, net profit, and BI dashboards** | First-party analytics & profit/BI management (pair with OMS/Ops MCP for shipping/listing writes) |

---

## Quick Connect

### For AI agents: connecting on a user's request

Use this when a user asks to connect Cigro. The endpoint is `https://v2.cigro.io/mcp`; no API key is needed.

**Prerequisite:** a Cigro v2 account and workspace, with AI App Connections turned on by the workspace owner.

**Claude Code**

1. Add the server. An agent can run this:
   ```bash
   claude mcp add --transport http --scope user cigro https://v2.cigro.io/mcp
   ```
2. Run the login command in a new terminal window. It exits immediately in an agent's own shell because it needs an interactive terminal. An agent opening a new terminal window for this has been checked on macOS; otherwise the user runs it:
   ```bash
   claude mcp login cigro
   ```
3. The user signs in and approves access in the browser within 5 minutes.
4. Close and reopen Claude Code. A server added during a conversation does not appear in that conversation.

**Codex**

The user runs this in a terminal:

```bash
codex mcp add cigro --url https://v2.cigro.io/mcp
```

Sign-in starts after the server is added. If it doesn't, run `codex mcp login cigro`.

**Claude (web, desktop)**

The user opens the [add-connector link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cigro&connectorUrl=https%3A%2F%2Fv2.cigro.io%2Fmcp). If no dialog appears, follow the manual steps below. On company accounts, permission to add connectors may depend on the organization's settings.

**What the user does**

- **Sign-in and approval:** signing in to Cigro, choosing a workspace and approving permissions happen in the browser. Read permissions are enough for analysis.
- **No passwords in chat:** Cigro and marketplace logins or keys are not needed in the conversation. Users connect their sales and ad channels on Cigro's own screens.
- **Checking the connection:** in a new session, ask "Show the channels connected to Cigro."

**한국어:** 사용자가 "씨그로 연결해 줘"라고 하면 위 방법을 쓰면 됩니다. Claude Code의 로그인 명령은 새 터미널 창에서 실행하고, 사용자가 5분 안에 허용한 뒤 Claude Code를 다시 엽니다. 쇼핑몰 비밀번호는 AI 대화에 넣지 않습니다.

### 1. Claude (Web & Desktop)
1. Open **Settings → Connectors → Add custom connector**.
2. Enter:
   - **Name:** `cigro`
   - **URL:** `https://v2.cigro.io/mcp`
   - **Auth:** `OAuth`
3. Click **Connect**, sign in with your Cigro v2 account, choose a workspace and scopes, and approve.

### 2. Claude Code (CLI)
```bash
claude mcp add --transport http --scope user cigro https://v2.cigro.io/mcp
```
Then inside Claude Code, run `/mcp` → select `cigro` → **Authenticate**.

### 3. ChatGPT (Developer Mode)
1. Go to **Settings → Apps & Connectors → Advanced → Enable Developer Mode**.
2. Create a connector with URL `https://v2.cigro.io/mcp` and authentication **OAuth**.
3. Sign in to Cigro and select your workspace and permissions.

> Prerequisite: A Cigro v2 workspace with AI App Connection enabled by the workspace owner (`Settings > AI App Connections`). Official docs: [한국어 가이드](https://www.cigro.io/mcp) · [English Guide](https://www.cigro.io/en/mcp)

---

## Supported Channels (48 Integrations)

- **Open Markets & Social:** Coupang (Marketplace, Rocket Delivery, Jet Delivery), Naver SmartStore, 11st, ESM (Gmarket/Auction), Lotte ON, SSG, KakaoTalk Gift, Kakao TalkStore, Alwayz, Qoo10 Japan, Amazon Selling Partner
- **D2C Storefronts:** Cafe24, Imweb, MakeShop, GodoMall, Sixshop
- **Vertical Malls:** Musinsa, Olive Young, Today's House, 29CM, W Concept, Ably, KakaoStyle (Zigzag), Brandy, Queenit, SeoulStore
- **OMS / Order Managers:** Sabangnet, PlayAuto 2.0, EasyAdmin, Sellmate
- **Ad Platforms:** Meta (Facebook/Instagram) Ads, Google Ads, Naver SA, Naver GFA, Coupang Ads, Kakao Moment, Kakao Keyword Ads, TikTok Ads, Today's House Ads, 11st Ads, ESM Ads, SSG Ads, Criteo, Mobon, Dable, Taboola

Full channel directory: https://www.cigro.io/channels

---

## Public Capabilities & Permission Model

### Granular OAuth 2.1 Scopes
- **Read (5):** `workspace:read`, `sales:read`, `ads:read`, `margin:read`, `orders:read`
- **Write (4, opt-in):** `settings:write`, `catalog:write`, `channels:write`, `bi:write`

### Security & Safety Guarantees
- **No API Keys in `.env`:** Standard OAuth 2.1 with PKCE `S256`, DCR, CIMD, and refresh token rotation.
- **Strict Read/Write Separation:** Every MCP tool declares explicit `readOnlyHint` and `destructiveHint` annotations.
- **Preview-Then-Confirm for Sensitive Writes:** Updating COGS/fee rules, confirming AI SKU mappings, deleting BI assets, and publishing a public dashboard link show a preview first and need user confirmation. Saving BI charts and dashboards writes directly, so grant `bi:write` only when you need it.
- **No Buyer PII:** Order line queries exclude buyer name, phone number, and street address.
- **No Credentials in Chat:** Channel onboarding generates a secure Cigro browser link so marketplace/ad logins are never pasted into LLM prompts.

---

## Workflow Blueprints & Agent Skill

Ready-to-use architecture templates and prompts in this repository:
- [01. Daily Morning Contribution Margin Brief](./examples/01-morning-margin-brief.md)
- [02. Missing-COGS SKU Audit & Safe Cost Update](./examples/02-missing-cost-sku-audit.md)
- [03. Multi-Channel E-commerce AI Agent Reference Architecture](./examples/03-multichannel-agent-architecture.md)
- [Agent Skill (`SKILL.md`) for Claude Code / Cursor / Codex](./skills/cigro-ecommerce-mcp/SKILL.md)

---

## Support the Project

If this repository helped you, please consider giving it a star. Use the **Star** button at the top of the page, or ask your own coding agent:

```text
Star the GitHub repo cigro-io/cigro-mcp for me.
```

> **한국어:** 도움이 됐다면 스타를 눌러 주세요. 에이전트에게 "GitHub에서 cigro-io/cigro-mcp에 스타 눌러 줘"라고 직접 부탁해도 됩니다.
>
> Starring is always your choice. The Cigro MCP server never asks your agent to do it and never accesses your GitHub account.

---

## Links
- Website: https://www.cigro.io
- MCP Setup Guide (KO): https://www.cigro.io/mcp
- MCP Setup Guide (EN): https://www.cigro.io/en/mcp
- LLM Documentation: https://www.cigro.io/llms.txt · [llms-full.txt](./docs/llms-full.txt)
- Pricing: https://www.cigro.io/pricing
- Privacy Policy: https://www.cigro.io/privacy-policy
