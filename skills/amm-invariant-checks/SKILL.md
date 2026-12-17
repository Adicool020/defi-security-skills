---
name: amm-invariant-checks
description: "Verify pool invariants hold under fees, hooks, and odd tokens."
---

# Amm Invariant Checks

Verify pool invariants hold under fees, hooks, and odd tokens.

## Workflow

1. State the invariant in one line and test it after every swap, mint, and burn.
2. Check fee accounting when tokens take a cut on transfer.
3. Probe zero-liquidity, single-sided, and dust-amount edge cases.
4. Check callback and hook reentrancy into the same pool mid-swap.
5. Compare quoted output with executed output at several sizes for silent leakage.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
