---
name: mev-and-ordering
description: "Find value leaking through transaction ordering rather than broken code."
---

# Mev And Ordering

Find value leaking through transaction ordering rather than broken code.

## Workflow

1. Identify swaps, liquidations, and oracle updates whose outcome depends on order.
2. Check slippage bounds, deadlines, and minimum-output parameters users actually set.
3. Look for auctions or batches that could replace first-come races.
4. Test whether a searcher can sandwich the protocol's own rebalancing trades.
5. Document residual MEV honestly instead of claiming it is solved.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
