---
name: liquidation-edge-cases
description: "Find liquidation paths that fail exactly when they are needed."
---

# Liquidation Edge Cases

Find liquidation paths that fail exactly when they are needed.

## Workflow

1. Recompute health factor at boundary prices, including rounding direction.
2. Check partial liquidation caps, close factors, and bad-debt socialization.
3. Test illiquid collateral: can the liquidator actually sell what they seize?
4. Check oracle staleness during volatility and sequencer-downtime handling on L2.
5. Simulate a price gap past liquidation threshold and see who absorbs the loss.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
