# Workflow 01: Daily Morning Contribution Margin Brief

## Goal
Automatically generate an executive daily morning briefing (in Claude Scheduled Tasks, Claude Code, or an internal Slack bot) showing **yesterday's true contribution margin (공헌이익)** across all Korean sales & ad channels—without manual Excel exports.

## Architecture
```text
Scheduler (08:30 KST)
  └─▶ Claude / AI Agent
        └─▶ Cigro Remote MCP (https://v2.cigro.io/mcp, OAuth Read-Only)
              ├─ 1. Workspace & sync freshness check
              ├─ 2. Profit summary (yesterday vs. 7-day average)
              ├─ 3. Channel-level actual_payment, ad spend, Blended ROAS
              ├─ 4. Missing-COGS revenue exposure check (cost gaps)
              └─ 5. Output concise brief → Slack / Email / Claude chat
```

## Required OAuth Scopes (Read-Only)
- `workspace:read`
- `sales:read`
- `ads:read`
- `margin:read`

## Prompt Template
```text
어제(KST 기준) 우리 브랜드의 아침 공헌이익 브리핑을 작성해 줘.

1. 먼저 워크스페이스 개요를 확인해서 어제 데이터 수집이 누락되거나 지연된 채널이 있는지 맨 위에 1줄로 표시해 줘.
2. 어제 전체 결제금액(actual_payment), 총 광고비, Blended ROAS, 공헌이익, 순이익을 최근 7일 일평균과 비교해 표로 요약해 줘.
3. 판매 채널별(쿠팡·스마트스토어·카페24 등) 결제금액과 광고 채널별 광고비·ROAS 변화 중 특이사항 Top 3를 뽑아 줘.
4. 어제 팔린 옵션 중 원가가 비어 있는 항목이 있다면 매출 큰 순으로 상위 5개만 경고로 붙여 줘.
5. 오늘 오전에 마케터/운영자가 바로 확인해야 할 액션 2줄로 마무리해 줘.
```

## Why Cigro MCP Fits Here
- Eliminates maintaining separate Coupang, Naver, Cafe24, Meta, and Google connectors.
- Guarantees VAT, channel fees, shipping costs, and SKU COGS are computed consistently with the Cigro dashboard.
- Strictly read-only OAuth scopes prevent unintended writes from scheduled automations.
