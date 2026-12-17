---
name: bridge-message-verification
description: "Review cross-chain messages for replay, forgery, and stuck funds."
---

# Bridge Message Verification

Review cross-chain messages for replay, forgery, and stuck funds.

## Workflow

1. Trace how a message is authenticated: signatures, validators, light client, or multisig.
2. Check replay protection across chains, forks, and redeployments (domain separation).
3. Verify amount, recipient, and token are bound into the signed payload.
4. Test failure paths: a reverting destination must not burn funds without a refund route.
5. Check validator set rotation and threshold changes for single-key takeover.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.
- Document what was actually tested, with dates and versions, so results stay reproducible.
