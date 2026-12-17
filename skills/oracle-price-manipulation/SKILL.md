---
name: oracle-price-manipulation
description: "Check whether a protocol can be drained by moving the price it trusts."
---

# Oracle Price Manipulation

Check whether a protocol can be drained by moving the price it trusts.

## Workflow

1. List every price consumer and its source (spot pool, TWAP, external feed).
2. Measure how much capital moves the spot price for one block versus the value extractable.
3. Check TWAP window, heartbeat, deviation bounds, and stale-price handling.
4. Trace fallback paths: a reverting feed must not silently become price zero or one.
5. Simulate the full loop on a fork: move price, act, restore, net the profit after fees.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
