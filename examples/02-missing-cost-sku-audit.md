# Workflow 02: Missing-COGS SKU Audit & Safe Cost Sheet Import

## Goal
Multi-channel sellers often see inflated margins because newly launched options or unmapped channel options have no unit cost (원가). This workflow identifies high-revenue options missing COGS and safely applies costs from a pasted supplier sheet using Cigro MCP's **Preview → Confirm → Apply** pattern.

## Required OAuth Scopes
- Read: `workspace:read`, `sales:read`, `margin:read`
- Write (opt-in): `settings:write` (and `catalog:write` if confirming SKU mappings)

## Step 1 — Audit Missing COGS
```text
최근 30일 동안 팔렸는데 원가가 입력되지 않은 옵션들을 결제금액 큰 순으로 상위 20개 표로 보여 줘.
전체 결제금액 대비 원가 미입력 비중이 몇 %인지도 같이 알려 줘.
```

## Step 2 — Paste Cost Sheet & Preview (Zero Mutation Yet)
```text
아래 단가표 기준으로 위 옵션들의 원가를 입력하려고 해.
바로 저장하지 말고, 먼저 매칭 결과와 변경될 내용을 미리보기 표로 보여 줘.
매칭이 애매한 줄은 추측하지 말고 따로 표시해서 물어봐 줘.

[여기에 엑셀/CSV 단가표 붙여넣기]
```

## Step 3 — Explicit Human Approval
After reviewing the preview table:
```text
미리보기 내용 확인했어. 애매한 2개 항목 제외하고 나머지 그대로 적용해 줘.
```

## Safety Guarantee
- `cigro_settings_preview` is marked `readOnlyHint: true` and writes nothing.
- `cigro_settings_apply` executes only with the preview confirmation after the user approves the exact diff.
