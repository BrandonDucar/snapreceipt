# SnapReceipt — Methodology

Evidence levels used in every report: **DECLARED** (the seller/team states it), **CODE-VERIFIED** (read in source), **RUNTIME-VERIFIED** (observed on-chain or executed), **EXTERNALLY-VERIFIED** (confirmed by an independent source), **UNKNOWN** (not determinable from available evidence — stated, never papered over).

## The pass

1. **Identity of the thing reviewed.** Contract address, chain, deployment transaction, deployed bytecode hash. If a proxy: the implementation address and the admin address, both named. The report reviews a hash-pinned artifact, never "the contract" in the abstract.
2. **Source match.** Verified source (Etherscan/Basescan) is diffed against what the source would compile to; mismatches or unverified source are findings, labeled with their evidence level.
3. **Control surface.** Owner, roles, pausers, upgraders, fee-setters — every address or role that can change behavior or move value, with the on-chain evidence for each.
4. **Value surface.** What the contract can hold, what it can send, to whom, under what conditions. Every value-moving function traced to its guards.
5. **External calls.** Every call out to another contract, and what happens if that contract misbehaves or changes.
6. **Known-issue cross-check.** The contract's pattern is checked against published known-issue lists for its family (the way REDS-1..7 closed seams in the Settle review); a seam already known and already guarded is reported as guarded, not as a finding.
7. **Limitations section.** What was not reviewed: off-chain components, the team's operational security, contracts outside the named address, anything requiring a full audit's depth. Stated in the report, not the fine print.

## The receipt bundle

Every finding is issued as a signed receipt: finding text, evidence level, artifact hashes, the reviewer's identity, and the signature algorithm named on the receipt. Receipts verify offline at dreamnet.ink/verify. A finding that cannot be receipted does not ship.

## Two-pass rule

Any finding rated High is re-checked by a second, independent pass before the report ships. A negative result (nothing found in a category) is reported as a negative, with the coverage named — what was searched, and what was not reachable.

## What this method cannot do

It does not prove a contract safe. It produces evidence about specific, named questions at a point in time. Contracts behind upgradeable proxies can change the day after the snapshot; the receipt states the implementation hash it reviewed so any later change is detectable.
