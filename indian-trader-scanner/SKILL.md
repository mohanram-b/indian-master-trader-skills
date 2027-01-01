---
name: indian-trader-scanner
description: Technical chart scanner for Indian equities. Scans for opening-range breakouts, flags, reclaim of moving averages, and price above 200 EMA on NSE/BSE names. Builds watchlists from free Yahoo .NS/.BO data and NSE free lists. Use when the user says scan the market, find setups, opening range breakouts, bull flags, oversold, pre-market scan, build watchlist, or what should I look at today on Indian stocks.
---

# indian-trader-scanner

Technical scanner adapted for NSE/BSE. Market hours 09:15 to 15:30 IST. Data via Yahoo Finance with .NS or .BO suffix and public NSE symbol lists.

## Setups

Daily (pre-open or post-close):
- breakout_20d: last close above every close of the prior 20 sessions
- bull_flag: up more than 10% over the 10 sessions before the last 5, then last 5 closes inside a 5% range
- reclaim_ma20: prior close under 20-day average, last close above it
- above_200ema: last close above 200-day EMA (core technical gate from Master Trader)
- oversold: RSI-14 under 30
- oversold_bounce: RSI-14 was under 30 yesterday and today closed up

Intraday (after 09:45 IST):
- opening_range_breakout: first completed 5-min bar that closes above the high of the first 15 minutes (09:15-09:30)

## How to Operate

1. Universe: prefer NSE listed common stocks. Filter out ETFs, REITs, pure preference shares, and test issues when building the list.
2. Prefer free Yahoo spark/chart endpoints for closes and 5-min bars. Be polite with rate limits.
3. Write hits to a local watchlist (trader/watchlist.json style) with symbol, setup name, time, price, and range details.
4. Rank hits by liquidity (price * volume) so the most tradeable names surface first.
5. Never call a hit a buy. It is a chart that matched a rule.

## Output

State how many symbols were scanned, how many charts returned usable data, how many matched each setup, and the top liquid names with the exact rule they hit and the time of the data. Hand the chosen name to indian-trader-news then indian-trader-entry.

## Safety

Education and tooling only. A matched rule is not a recommendation. Paper first. No order placement lives in this skill.
