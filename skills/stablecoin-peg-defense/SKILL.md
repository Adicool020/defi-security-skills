---
name: stablecoin-peg-defense
description: "Review how a stablecoin holds its peg under stress, not in calm markets."
---

# Stablecoin Peg Defense

Review how a stablecoin holds its peg under stress, not in calm markets.

## Workflow

1. Map mint and redeem paths and who can use them at what size and delay.
2. Check collateral quality, concentration, and liquidation speed in a crash.
3. Trace reflexive loops where defending the peg mints the asset being sold.
4. Verify pause and circuit-breaker powers: who holds them, how fast, how bounded.
5. Simulate a bank-run redemption queue and check first movers are not subsidized.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
