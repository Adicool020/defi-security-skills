---
name: flash-loan-surface
description: "Map what an attacker can do with borrowed capital inside one transaction."
---

# Flash Loan Surface

Map what an attacker can do with borrowed capital inside one transaction.

## Workflow

1. Inventory every function whose safety assumes the caller is capital-constrained.
2. Check balance-based checks that a flash loan can satisfy temporarily.
3. Look for governance, reward, and snapshot logic readable in the same block as a deposit.
4. Compose the attack as one atomic sequence and price the loan fee and slippage.
5. Confirm the defense: time locks, snapshot delays, or checks that survive atomic capital.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
