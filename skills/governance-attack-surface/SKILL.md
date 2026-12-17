---
name: governance-attack-surface
description: "Assess whether governance can be captured cheaper than the treasury it controls."
---

# Governance Attack Surface

Assess whether governance can be captured cheaper than the treasury it controls.

## Workflow

1. Price acquiring voting power versus treasury value, including flash-borrowed votes.
2. Check snapshot timing: votes must come from before the proposal existed.
3. Review timelock delays, quorum math, and emergency powers that bypass both.
4. Look for proposal payloads that can call arbitrary targets with treasury approvals.
5. Check delegation and vote-escrow locks for double counting.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
