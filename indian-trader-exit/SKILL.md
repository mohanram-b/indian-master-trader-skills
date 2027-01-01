---
name: indian-trader-exit
description: Exit planner for Indian day trades. Sets stop and target before entry so the risk is known. Default stop at opening-range midpoint or a fixed R multiple, target at 1R or 2R, and a hard flat-by time near the close. Use when the user says set the stop, plan the exit, risk reward, or after entry confirmation.
---

# indian-trader-exit

Defines the trade plan before any capital is at risk.

## Defaults

- Stop: opening-range midpoint, or the level that keeps risk to a fixed R multiple of the entry.
- Target: 1 times the risk distance (1R) by default, or user-specified multiple.
- Flat-by: 15:15 IST (or earlier on special sessions) so the position is closed before the final auction noise.
- Risk unit: rupees per share between entry and stop.

## Workflow

1. Take the confirmed entry price and setup from indian-trader-entry.
2. Compute stop and target.
3. State max loss per share and the reward-to-risk ratio.
4. Write the plan (entry, stop, target, flat-by, R value) for sizing and risk check.

## Output

Plain numbers: entry, stop, target, R, max loss per share, time to be flat. No soft language. Hand the plan to indian-trader-risk and budget sizing.
