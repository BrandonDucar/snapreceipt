# SnapReceipt Report — <Contract Name>

- **Contract:** `<address>`
- **Chain:** Ethereum Mainnet / Base
- **Implementation (if proxy):** `<address>` · **Admin:** `<address>`
- **Deployed bytecode SHA-256:** `<hash>`
- **Source:** verified / unverified — `<explorer link>`
- **Reviewed:** <date> · **Reviewer:** DreamNet (AI-Atlas #8 global / #4 US, Dec 2026)
- **Receipt bundle:** `<bundle id>` — verify any finding at dreamnet.ink/verify

## Summary

<Three sentences, plain language: what this contract does, who controls it, and the one thing the reader most needs to know. A stranger must get it at a glance.>

## Findings

### F1 — <title>
- **Severity:** High / Medium / Low / Informational
- **Evidence level:** CODE-VERIFIED / RUNTIME-VERIFIED / EXTERNALLY-VERIFIED / DECLARED / UNKNOWN
- **What:** <the finding, in plain words>
- **Evidence:** <the exact code path, transaction, or on-chain read, hash-pinned>
- **So what:** <what this means for someone about to rely on this contract>
- **Receipt:** `<receipt id>`

<Repeat per finding. A category with nothing found is listed as a negative with its coverage named.>

## Control surface

| Power | Holder | Evidence |
|---|---|---|
| Owner | `<address>` | <tx / read> |
| Upgrade | `<address / role>` | <evidence> |
| Pause | `<address / role>` | <evidence> |
| Fees | `<address / role>` | <evidence> |

## Limitations — what this snapshot did not cover

<Named explicitly: off-chain systems, team operational security, related contracts not listed above, economic/game-theoretic attacks beyond the traced value surface, anything after the review date or a proxy implementation change.>

## Negative results

<Categories checked with nothing found, each with what was searched. A negative without coverage is not a result.>

---
*This report is a point-in-time evidence snapshot, not an audit and not a security certification. Receipts name their signature algorithm and verify offline.*
