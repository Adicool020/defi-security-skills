# defi-security-skills

Practical DeFi security review skills: pricing, liquidation, vault accounting, and governance. Written from hands-on auditing experience; authorized testing only, with disposable funds.

## Skills

| Skill | What it covers |
|---|---|
| [oracle-price-manipulation](skills/oracle-price-manipulation/SKILL.md) | Check whether a protocol can be drained by moving the price it trusts. |
| [flash-loan-surface](skills/flash-loan-surface/SKILL.md) | Map what an attacker can do with borrowed capital inside one transaction. |
| [liquidation-edge-cases](skills/liquidation-edge-cases/SKILL.md) | Find liquidation paths that fail exactly when they are needed. |
| [vault-accounting](skills/vault-accounting/SKILL.md) | Audit share-based vaults for dilution and accounting drift. |
| [amm-invariant-checks](skills/amm-invariant-checks/SKILL.md) | Verify pool invariants hold under fees, hooks, and odd tokens. |
| [bridge-message-verification](skills/bridge-message-verification/SKILL.md) | Review cross-chain messages for replay, forgery, and stuck funds. |
| [governance-attack-surface](skills/governance-attack-surface/SKILL.md) | Assess whether governance can be captured cheaper than the treasury it controls. |
| [mev-and-ordering](skills/mev-and-ordering/SKILL.md) | Find value leaking through transaction ordering rather than broken code. |
| [stablecoin-peg-defense](skills/stablecoin-peg-defense/SKILL.md) | Review how a stablecoin holds its peg under stress, not in calm markets. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Authorized testing only. Use forks and disposable test funds; never manipulate a live market or touch other users' positions.

## License

MIT. See [LICENSE](LICENSE).
