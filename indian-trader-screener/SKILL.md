---
name: indian-trader-screener
description: Fundamental quality screener for Indian equities (NSE/BSE). Applies the full Master Trader filter set including market-cap band, ROE ROCE, low debt, high promoter holding with low pledge, multi-period growth, OPM, PEG, positive cash flows, and price above 200 DMA. Trigger on stock picks, screener results, quality stocks, master trader criteria, or any request for Indian stocks matching these exact fundamental and technical rules. Use when the user wants screened names plus key ratios and aligned funds.
---

# indian-trader-screener

Hard-gate fundamental + technical screener for the Indian market. Every single condition must pass. No soft scoring, no exceptions, no approximations.

## Core Filters (all required)

- Market Capitalization greater than 500 crores
- Market Capitalization less than 10000 crores
- Return on Equity greater than 20 percent
- Return on Capital Employed greater than 20 percent
- Debt to Equity less than 0.25
- Promoter holding greater than 50 percent
- Pledged percentage less than 5 percent
- Sales growth greater than 20 percent
- Sales growth 3Years greater than 15 percent
- Profit growth greater than 20 percent
- Profit growth 3Years greater than 15 percent
- EPS growth greater than 20 percent
- Operating Profit Margin greater than 15 percent
- PEG Ratio less than 1.5
- Operating cash flow 3years greater than 0
- Free cash flow 3years greater than 0
- Current price greater than DMA 200

## Exact Screener.in Query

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

## How to Screen

1. Prefer live results from Screener.in or Trendlyne. Fetch the current matching list.
2. Yahoo tickers use .NS (NSE) or .BO (BSE).
3. For every name that clears the full set, report:
   - Symbol + company name
   - Market cap (crores)
   - ROE, ROCE, Debt/Equity, Promoter %, Pledge %
   - Sales growth (1Y + 3Y), Profit growth (1Y + 3Y), EPS growth, OPM
   - PEG, 3Y OCF, 3Y FCF
   - Confirmation that price is above 200 DMA
   - Sector + one-line recent context
4. If the user asks for funds, map the same quality bias (high ROE/ROCE, low debt, positive cash flow, consistent growth, promoter-aligned) to mutual funds or ETFs that hold a meaningful concentration of these characteristics.
5. Never invent stocks. If live data cannot be fetched, output the exact query above and tell the user to paste it into Screener.in. Do not relax any filter.

## Output Format

Lead with the matching stock names in a tight list. Immediately follow with the critical numbers that cleared every gate. Keep language direct and field-ready. No predictions, no "buy" language, no padding.

## Edge Cases

- Cap band 500–10000 deliberately targets quality mid and small caps. Do not force large-caps or micro-caps outside the band.
- Growth figures use the periods Screener.in exposes (typically 1Y and 3Y). Do not substitute other periods.
- PEG < 1.5 is a hard valuation gate. Names above it are out even if growth looks strong.
- Positive 3-year OCF and FCF are non-negotiable. Negative cash flow names fail regardless of reported profits.
- Fewer than 5–8 names is normal with this tightness. Report the short list and note the filter severity. Never loosen the gates.
