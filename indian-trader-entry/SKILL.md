---
name: indian-trader-entry
description: Entry timer for Indian equities. Watches a setup bar by bar on 1-min or 5-min charts and signals the moment a close confirms the breakout or level. Adapted to NSE open 09:15 IST. Use when the user says tell me when to get in, watch the ticker, has it broken out, entry signal, time my entry, or after scanner and news.
---

# indian-trader-entry

Turns a technical setup into one confirmed bar.

## Rules

- Opening range (default): high and low of the first 15 minutes (09:15-09:30 IST). Entry on the first completed 5-min (or 1-min) bar that closes above the range high.
- Level: any price given by the user or the scanner (20-day high, 200 EMA reclaim, etc.). Same close-above rule.
- Volume filter optional: require the breakout bar volume above a multiple of recent average.
- Long side only in the base skill.
- No entry before 09:45 IST or after the configured cutoff (default 14:30 IST for day trades).

## Behavior

1. Read the current watchlist or the named ticker.
2. Fetch recent 1-min or 5-min bars from Yahoo.
3. Report status: waiting (how far from level), triggered (exact time and close price), expired, or market not open.
4. Write the confirmed entry details for the exit planner.

## Output

Clear status line plus the exact bar time and price that confirmed. Never place an order. Hand the confirmed name and entry price to indian-trader-exit.
