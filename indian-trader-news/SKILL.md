---
name: indian-trader-news
description: News and catalyst monitor for Indian stocks. Pulls recent headlines, exchange filings, bulk deals, and earnings dates for names on the watchlist or a given ticker. Flags what is moving the stock today. Use when the user says news on, what is moving, headlines for, any catalyst, or after the scanner produces a watchlist.
---

# indian-trader-news

Tracks breaking and recent news for Indian equities so the trader knows why a name is moving before entry.

## Sources

- Yahoo Finance headlines for .NS / .BO tickers
- NSE / BSE announcements and corporate filings
- Moneycontrol, Economic Times, Business Standard headlines when needed
- Bulk / block deal data and promoter activity when available
- Upcoming earnings or results dates

## Workflow

1. Accept a single ticker or the current watchlist.
2. Fetch the last 12-24 hours of relevant headlines and filings.
3. Tag each item: earnings, results, deal, promoter, regulatory, sector, other.
4. Note the stock's percentage move today relative to the news timing.
5. Flag any high-impact item that makes a day trade risky (results due today/tomorrow, major regulatory event).

## Output

List headlines with time and short tag. State whether the name has a near-term results date. Hand clean names (no major open catalyst that kills a day trade) to indian-trader-entry.

## Rules

Never invent news. If sources are thin, say so. Keep the focus on what can move the price in the next few hours or days.
