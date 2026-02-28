# Bitcoin Quantum-Related BIPs and Proposals — Overview

**Last updated:** 2026-02-28
**Confidence shelf-life:** 3 months

## Summary

As of February 2026, there is **no activated quantum-resistant consensus change** in Bitcoin. BIP-360 (P2MR) is the most advanced formal proposal, having been merged into the BIP repository in February 2026, but remains a Draft with no activation timeline. The community is divided between those advocating urgent preparation and those arguing the quantum threat is decades away.

The proposals fall into three categories:
1. **New output types** — Create quantum-safe address formats (BIP-360)
2. **Migration enforcement** — Force funds to move to safe addresses (QRAMP)
3. **Deferred activation** — Prepare infrastructure now, activate when needed (Commit/Reveal, DASK, Quantum-Safe Taproot)

## Table of All Quantum-Related BIPs and Proposals

| # | Proposal | Author(s) | Type | Status | BIP # | Approach | Key Trade-off |
|---|----------|-----------|------|--------|-------|----------|---------------|
| 1 | **P2MR (QuBit)** | Hunter Beast, Ethan Heilman, Isabel Foxen Duke | Formal BIP | Draft (merged into BIP repo 2026-02-11) | 360 | New SegWit v2 output; Taproot minus key path | Requires soft fork; no PQC signatures yet |
| 2 | **QRAMP** | Agustin Cruz | Informal proposal | Discussion | None | Mandatory migration + burn deadline | Hard fork; destroys unmigrated coins |
| 3 | **OP_CAT (Tapscript)** | Ethan Heilman, Armin Sabouri | Formal BIP | Draft | 347 | Enable Lamport/WOTS via concatenation opcode | General-purpose opcode; PQ is secondary motivation |
| 4 | **Quantum-Safe Taproot** | Matt Corallo et al. | Conceptual | Discussion | None | Disable key-path globally; add OP_SLHDSA | Fund loss for non-adopters at activation |
| 5 | **P2TRH** | (Project Eleven analysis) | Conceptual | Discussion | None | Hash the Taproot pubkey | Only delays exposure; JIT attacks possible |
| 6 | **DASK** | Conduition | Conceptual | Discussion | None | Embed HBS keys in existing addresses | No consensus changes today; complex UX |
| 7 | **Commit/Reveal** | Multiple contributors | Conceptual | Discussion | None | Pre-commit to recovery txns; activate later | Requires key hygiene; reorg risk |
| 8 | **NTC via STARKs** | Abdelhamid Bakhta et al. | Research | Speculative | None | STARK-compress PQC sigs per block | Unproven; novel ZK dependency |
| 9 | **BitcoinQS L2** | 0xfffffffa | Conceptual | Discussion | None | Parallel PQC chain as backup | Cannot protect L1 UTXOs (Wuille critique) |
| 10 | **Destroy Quantum-Insecure BTC** | Agustin Cruz | Informal | Discussion | None | Burn vulnerable UTXOs after deadline | Supply alteration; highly controversial |
| 11 | **Hash-Based Sigs Research** | Kudinov, Nick (Blockstream) | Academic paper | Published Dec 2025 | None | Optimized SPHINCS+ for Bitcoin | Research only; no protocol proposal |

## Relationships Between Proposals

```
BIP-360 (P2MR)
  |-- Foundation: BIP 341 (Taproot) + BIP 342 (TapScript)
  |-- Future BIPs will define PQC opcodes for P2MR script paths
  |      |-- ML-DSA (Dilithium) via OP_SUCCESSx
  |      |-- SLH-DSA (SPHINCS+) via OP_SUCCESSx
  |      `-- Informed by Blockstream hash-based sigs research
  |-- Alternative path: BIP-347 (OP_CAT) enables Lamport/WOTS without new opcodes
  |-- Complementary: QRAMP forces migration TO P2MR addresses
  `-- Competing approaches:
       |-- Quantum-Safe Taproot (reuse P2TR, disable key-path later)
       |-- DASK (embed HBS in existing addresses)
       |-- Commit/Reveal (pre-commit recovery, activate later)
       `-- P2TRH (hash pubkey, minimal change)
```

## Consensus Status

**Areas of agreement:**
- Quantum computers will eventually threaten ECDSA/Schnorr (Shor's algorithm)
- SHA-256 is more resistant (Grover's only halves security, 256-bit -> 128-bit)
- Preparation should begin before the threat materializes
- Hash-based signatures are the most conservative PQC choice for Bitcoin
- Public key exposure is the primary vulnerability vector

**Areas of disagreement:**
- **Urgency:** Some push for 2026 deployment; others say quantum threat is 10-20+ years away
- **Approach:** New output type (BIP-360) vs. retrofit existing types (Quantum-Safe Taproot) vs. do nothing yet
- **Migration:** Voluntary (BIP-360) vs. mandatory (QRAMP) vs. incentive-based
- **Algorithm choice:** ML-DSA vs. SLH-DSA vs. hash-based (WOTS) vs. defer selection
- **Signature sizes:** PQC signatures are 2-8 KB (vs. 64 bytes for Schnorr) — block space impact is unresolved
- **Satoshi's coins:** What happens to ~1.1M BTC with exposed P2PK pubkeys?

## What Would Need to Happen for Activation

For BIP-360 (the most advanced proposal):
1. BIP-360 merged into repo -- DONE (2026-02-11)
2. Follow-up BIPs specifying PQC signature opcodes -- NOT YET
3. Bitcoin Core implementation PR -- NOT YET
4. Community consensus on activation mechanism -- NOT YET
5. Miner signaling / activation -- NOT YET
6. Wallet ecosystem support -- NOT YET

Estimated minimum timeline to activation: **2-4 years** from current state, assuming community agreement accelerates.

## Key People Driving the Debate

| Person | Role | Position |
|--------|------|----------|
| Hunter Beast (cryptoquick) | BIP-360 author, MARA protocol engineer | Lead advocate for P2MR |
| Ethan Heilman | BIP-347 author, BIP-360 co-author | Dual-track: OP_CAT + P2MR |
| Pieter Wuille (sipa) | Bitcoin Core contributor | Skeptical of P2MR without disabling DL opcodes |
| Matt Corallo | Bitcoin Core contributor | Prefers reusing Taproot infrastructure |
| Conduition | Cryptography researcher | DASK proposal; WOTS optimization |
| Agustin Cruz | Independent developer | QRAMP mandatory migration advocate |
| Jonas Nick | Blockstream Research | Hash-based signature optimization |
| Mikhail Kudinov | Blockstream Research | Hash-based signature optimization |
| Adam Back | Blockstream CEO | Advocates hash-based signatures |

## Sources

- https://github.com/bitcoin/bips/pull/1670
- https://bip360.org/
- https://bip360.org/bip360.html
- https://delvingbitcoin.org/t/proposing-a-p2qrh-bip-towards-a-quantum-resistant-soft-fork/956
- https://delvingbitcoin.org/t/changes-to-bip-360-pay-to-quantum-resistant-hash-p2qrh/1811
- https://delvingbitcoin.org/t/major-bip-360-update/2170
- https://groups.google.com/g/bitcoindev/c/8PM6iZCeDMc
- https://groups.google.com/g/bitcoindev/c/oQKezDOc4us
- https://bitcoinops.org/en/topics/quantum-resistance/
- https://blog.projecteleven.com/posts/a-look-at-post-quantum-proposals-for-bitcoin
- https://blockspace.media/insight/bitcoin-developers-merge-bip-360-in-first-move-to-address-quantum-computing-risks/
- https://bitcoinmagazine.com/news/bitcoin-advances-toward-quantum-resistance
- https://eprint.iacr.org/2025/2203
