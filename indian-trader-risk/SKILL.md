---
name: indian-trader-risk
description: Risk manager for Indian equity trades. Checks every proposed order against account limits, max loss per trade, daily loss limit, position size, and entry window. Blocks anything that fails. Use when the user says check risk, size the trade, is this within limits, or after the exit plan is written.
---

# indian-trader-risk

Hard gate before any order is considered.

## Checks

- Max loss per trade (rupees) must not be exceeded at the planned stop.
- Daily loss limit remaining must cover the proposed risk.
- Position size must fit available cash and any single-name concentration limit.
- Entry must fall inside the allowed time window.
- Reward-to-risk must meet the minimum ratio set by the user (default 1:1).
- No leverage, margin, short, or options unless explicitly enabled in config.

## Workflow

1. Read the exit plan (entry, stop, target, shares).
2. Compute rupee risk at the stop.
3. Compare against the user's stated limits.
4. Return PASS with the numbers or BLOCK with the exact reason.

## Output

One clear PASS or BLOCK line, followed by the arithmetic. Never override a BLOCK. Paper trading remains the default until the user deliberately changes config and confirms live risk.

## Safety

This skill never places an order. It only clears or blocks the plan. Final execution requires explicit user yes and a separate broker skill if one exists.
