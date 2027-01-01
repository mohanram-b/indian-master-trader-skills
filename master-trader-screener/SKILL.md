---
name: master-trader-screener
description: Apply the Master Trader stock screening filters to find high-quality growth stocks. Trigger on requests for stock picks, screener results, quality stocks, master trader criteria, or any query asking for stocks matching fundamental filters like ROE, ROCE, debt, growth, promoter holding, OPM, PEG, cash flow, or price above 200 DMA. Use when the user wants screened stock names and related funds or rationale based on these exact rules.
---

# Master Trader Screener

Hard-gate quality screener. Every condition must pass.

## Core Filters

- Market Capitalization > 500 AND < 10000 (crores)
- Return on Equity > 20%
- Return on Capital Employed > 20%
- Debt to Equity < 0.25
- Promoter holding > 50%
- Pledged percentage < 5%
- Sales growth > 20% AND Sales growth 3Years > 15%
- Profit growth > 20% AND Profit growth 3Years > 15%
- EPS growth > 20%
- OPM > 15%
- PEG Ratio < 1.5
- Operating cash flow 3years > 0
- Free cash flow 3years > 0
- Current price > DMA 200

## Exact Query

```
Market Capitalization > 500 AND
Market Capitalization < 10000 AND
Return on equity > 20 AND
Return on capital employed > 20 AND
Debt to equity < 0.25 AND
Promoter holding > 50 AND
Pledged percentage < 5 AND
Sales growth > 20 AND
Sales growth 3Years > 15 AND
Profit growth > 20 AND
Profit growth 3Years > 15 AND
EPS growth > 20 AND
OPM > 15 AND
PEG Ratio < 1.5 AND
Operating cash flow 3years > 0 AND
Free cash flow 3years > 0 AND
Current price > DMA 200
```

## Rules

- Prefer live Screener.in / Trendlyne results.
- Report only names that clear every gate with the supporting numbers.
- Never invent or approximate. If data is unavailable, output the exact query.
- When funds are requested, map the same quality characteristics.
- Fewer than a handful of names is expected. Do not loosen filters.
