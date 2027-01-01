# Indian Master Trader Skills

Skill library for AI chatbots focused on Indian equities (NSE/BSE).

Hard-gate fundamental screener + technical scanner + news + entry + exit + risk stack.

## Skills

| Skill | Purpose |
|-------|---------|
| `indian-trader-screener` | Full Master Trader fundamental filters (MCap 500-10k, ROE/ROCE >20, low debt, promoter >50, low pledge, multi-year growth, OPM, PEG <1.5, positive cash flows, price >200 DMA) |
| `indian-trader-scanner` | Technical setups (ORB, flags, MA reclaim, above 200 EMA, oversold) |
| `indian-trader-news` | Catalyst & headline filter |
| `indian-trader-entry` | Bar-by-bar entry confirmation (NSE 09:15 IST open) |
| `indian-trader-exit` | Stop / target / flat-by plan |
| `indian-trader-risk` | Hard risk gate |
| `master-trader-screener` | Pure fundamental version of the same filters |

## Core Filter Set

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

## Recommended Flow

```
screener → scanner (optional) → news → entry → exit → risk
```

## Install

Copy the skill folders into your chatbot’s skills directory.

All filters are hard gates. Never invent stocks. Paper trading is the default posture.
