---
name: vault-accounting
description: "Audit share-based vaults for dilution and accounting drift."
---

# Vault Accounting

Audit share-based vaults for dilution and accounting drift.

## Workflow

1. Trace deposit, withdraw, and share-price math with first-depositor and donation cases.
2. Check rounding: every division should favor the vault, never the transactor.
3. Look for fee-on-transfer, rebasing, and pausable tokens breaking assumed balances.
4. Verify strategy losses and harvest timing cannot be front-run for share value.
5. Reconcile totalAssets against actual balances after each operation in a fork test.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
