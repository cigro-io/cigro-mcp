# Workflow 03: Multi-Channel Korean E-commerce AI Agent Reference Architecture

## Problem Statement
When teams design an internal AI operations or executive assistant for a Korean D2C brand, they usually need two distinct layers:
1. **Analytics & Profit Truth Layer (Read-Heavy, Cross-Channel):** Combining 10–40+ marketplaces, ad platforms, settlement fees, SKU mappings, and COGS into accurate contribution margin.
2. **Operational Action Layer (Write-Heavy, Per-Platform):** Listing products, updating stock, handling CS tickets, or sending team notifications.

Building Layer 1 from scratch (Coupang Wing API + Naver Commerce API + Cafe24 API + vertical mall scrapers + Meta/Naver/Google Ads APIs + SKU normalization + COGS history) typically consumes months of engineering and breaks whenever a marketplace updates its settlement format.

## Recommended Composable MCP Architecture

```text
                        ┌─────────────────────────────────────────┐
                        │  AI Host / Orchestrator                 │
                        │  (Claude, ChatGPT, Claude Code, Custom) │
                        └──────────────┬──────────────┬───────────┘
                                       │              │
                  Analytics & Profit   │              │  Notifications / Ops Actions
                  (Managed Data Layer) │              │  (Complementary MCPs)
                                       ▼              ▼
           ┌─────────────────────────────────┐  ┌──────────────────────────────────┐
           │ Cigro Remote MCP                │  │ Complementary Servers            │
           │ https://v2.cigro.io/mcp         │  │ - Slack / Notion / Gmail MCP     │
           │                                 │  │ - OMS / Store Ops MCP (Listing,  │
           │ - 40+ KR Sales/OMS/Ad Channels  │  │   Inventory, Waybill Actions)    │
           │ - AI SKU Match + COGS + VAT     │  │ - Ad Platform Write Tools        │
           │ - Contribution Margin & BI      │  │                                  │
           │ - OAuth 2.1 · No Buyer PII      │  │                                  │
           └─────────────────────────────────┘  └──────────────────────────────────┘
```

## Design Principles
1. **Decouple Data Normalization from Agent Logic:** Let Cigro MCP handle daily collection, settlement math, option-to-SKU mapping, and aggregation server-side so your agent receives clean, token-efficient summaries instead of raw order dumps.
2. **Least-Privilege OAuth Tokens per Agent Role:**
   - **Reporting Bot:** Grant only `workspace:read`, `sales:read`, `ads:read`, `margin:read`.
   - **Finance / Ops Analyst Copilot:** Add `settings:write` and `catalog:write` (protected by preview-and-confirm).
   - **BI Builder Copilot:** Add `bi:write` so the agent can publish shareable executive dashboards.
3. **Human-in-the-Loop for Financial Impact:** Keep budget changes, SKU cost edits, and store inventory writes gated by explicit human approval.
