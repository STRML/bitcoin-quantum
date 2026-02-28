# BIP-360: QuBit — Pay to Quantum Resistant Hash

**Last updated:** 2026-02-28
**Confidence shelf-life:** 3 months
**Authors:** Hunter Beast (cryptoquick), Ethan Heilman, Isabel Foxen Duke
**Status:** Draft (merged into BIP repository 2026-02-11; NOT activated in consensus)
**GitHub PR:** https://github.com/bitcoin/bips/pull/1670
**BIP text:** https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki
**Website:** https://bip360.org/

## Summary

BIP-360 proposes a new SegWit output type called **Pay-to-Merkle-Root (P2MR)** that operates nearly identically to P2TR (Taproot) but with the quantum-vulnerable key path spend permanently removed. It does NOT itself introduce post-quantum signature schemes — it creates the infrastructure for future PQC integration by eliminating the ECC-based key path that Shor's algorithm could attack. It is intended as the first step in a series of BIPs for a hypothetical "QuBit" soft fork.

## Technical Specification

- **New output type:** P2MR (Pay-to-Merkle-Root)
- **SegWit version:** 2
- **Address prefix:** `bc1z` (Bech32m encoding per BIP 173/350)
- **Witness program:** 32-byte Merkle root of the script tree (using BIP 341 "TapBranch" tagged hash)
- **ScriptPubKey:** `OP_2 OP_PUSHBYTES_32 <merkle_root_hash>`

### PQC Scheme(s)

BIP-360 itself does **not** specify PQC signature algorithms. Post-quantum signature specifications were deliberately separated into future BIPs. The design creates a pathway for future integration via `OP_SUCCESSx` opcode redefinitions. Planned future BIPs will support:
- **ML-DSA-44** (formerly CRYSTALS-Dilithium) — lattice-based, NIST FIPS 204
- **SLH-DSA-Shake-128s** (formerly SPHINCS+) — hash-based, NIST FIPS 205
- Earlier drafts also considered FALCON and SQIsign (SQIsign removed 2025-01-20 due to performance concerns)

The reference library **libbitcoinpqc** (https://github.com/cryptoquick/libbitcoinpqc) implements ML-DSA-44 and SLH-DSA-Shake-128s as the cryptographic foundation.

### Signature Format

Uses **TapScript** (identical to BIP 342). The signature message construction follows the BIP 342 Common Signature Message specification. Every P2MR spend is functionally equivalent to a P2TR script path spend.

### Script Changes

- Mirrors BIP 341 script path validation with modifications:
  - Witness program = script tree Merkle root (not a tweaked public key)
  - Control block omits the internal public key (saves 32 bytes vs P2TR)
  - Control block format: `[control_byte, 32*m_byte_merkle_path]` (1 + 32m bytes)
  - Parity bit always 1 (no key path)
  - Supports optional annex (0x50 prefix)
  - Supports existing leaf versions and future `OP_SUCCESSx` upgrades

### Transaction Size

- vs. P2TR key path spend: P2MR witnesses are 37 + (32 * tree_depth) bytes larger
- vs. P2TR script path spend: P2MR witnesses are 32 bytes **smaller** (no internal key)
- Minimal tree (depth 0): P2MR witness = 103 bytes vs. P2TR key path = 66 bytes

### Activation Mechanism

Requires activation as a **consensus soft fork**. Depends on:
- BIP 340 (Schnorr signatures)
- BIP 341 (Taproot)
- BIP 342 (TapScript)

Unrecognizing nodes treat SegWit v2 outputs as "anyone-can-spend" but generally will not relay or mine them. No specific activation method (e.g., Speedy Trial, BIP 8) has been proposed yet.

## Migration Path

1. Users create new P2MR addresses in updated wallets
2. Send funds from existing address types to P2MR addresses
3. P2MR outputs can immediately use existing Schnorr/Tapscript for spending (no PQC required day one)
4. When future BIPs define PQC opcodes, P2MR users can add PQC script paths to their Tapscript trees
5. Users can maintain both classical (Schnorr) and PQC script paths simultaneously, paying normal fees for classical spends while having PQC fallback

**Key limitation:** Does NOT protect existing UTXOs. Only newly created P2MR outputs benefit. Funds in P2PK, P2PKH, P2WPKH, P2TR must be actively moved.

**Exposure:** Approximately 6.51 million BTC (~33% of supply) currently reside in quantum-vulnerable addresses (exposed public keys).

## Key Technical Objections Raised

### 1. Insufficient Without Disabling DL Opcodes (Pieter Wuille/sipa)
The most fundamental critique: without simultaneously disabling Discrete Logarithm-based opcodes (OP_CHECKSIG etc. for ECC), the proposal does not achieve genuine quantum safety. An attacker could still exploit vulnerable classical spending paths. The benefit may be limited to users who simply want to avoid key-path spending overhead.

### 2. Redundancy with P2WSH (Community)
Critics argued that P2WSH already provides similar quantum resistance (hides the script behind a hash) without protocol changes. The counter-argument is that P2MR preserves Tapscript's flexibility and upgrade path.

### 3. Privacy Concerns
Removing key path spending undermines Taproot's privacy model, which was designed so that cooperative spends (key path) are indistinguishable from solo spends. P2MR outputs are always identifiable on-chain as script-path spends.

### 4. Premature Algorithm Selection
Early versions were criticized for specifying particular PQC algorithms (FALCON, SQIsign, Dilithium) before the cryptographic community had sufficient confidence. The response was to separate PQC algorithm selection into future BIPs.

### 5. "Just-In-Time" Attack Not Addressed
P2MR protects against "long exposure" attacks (where public keys sit exposed for extended periods) but NOT against "short exposure" attacks during the mempool-to-confirmation window.

### 6. Naming Confusion
Multiple rounds of debate over whether the name should describe what the output type does (commits to a Merkle root) rather than its motivation (quantum resistance). SHA256 is already quantum-resistant, making "quantum-resistant hash" misleading.

## Current Status

As of 2026-02-28:
- **Merged** into the official bitcoin/bips repository on 2026-02-11 by murchandamus
- Remains a **Draft** BIP — merge into the BIP repo does NOT signal endorsement or pending activation
- No Bitcoin Core implementation PR exists yet
- No activation timeline has been proposed
- Community consensus on activation is far from achieved
- Active debate continues on Delving Bitcoin and bitcoin-dev mailing list
- Version 0.11.0 of the BIP text

## Full Timeline

| Date | Event |
|------|-------|
| 2024-06-08 | Initial P2QRH draft posted to Delving Bitcoin by cryptoquick |
| 2024-06-13 | First revision published |
| 2024-09-27 | BIP PR #1670 opened on github.com/bitcoin/bips |
| 2024-09-28-30 | Multiple revisions and initial approvals |
| 2024-10-XX | Additional refinements; status "PR Author action required" |
| 2024-12-18 | BIP version 0.1.0 created |
| 2025-01-02 | Cryptoquick acknowledges preference for conservative approach; renumbered to BIP-360 |
| 2025-01-20 | SQIsign removed from consideration (performance concerns) |
| 2025-03-18 | Commitment structure corrected: Merkle tree to sorted vector hash; descriptor format updated |
| 2025-07-07 | P2QRH redesigned as "P2TR with key path removed" |
| 2025-07-20 | Witness version changed from 3 to 2 |
| 2025-09-17 | Major rewrite for clarity; renamed P2QRH to P2TSH (Pay-to-Tapscript-Hash) |
| 2025-12-XX | Comprehensive "clean sheet rewrite" by Beast, Heilman, Foxen Duke |
| 2026-02-10 | Renamed from P2TSH to P2MR (Pay-to-Merkle-Root) after community feedback |
| 2026-02-11 | PR #1670 merged by murchandamus |

## Naming Evolution

1. **P2QRH** (Pay-to-Quantum-Resistant-Hash) — original, 2024
2. **P2TSH** (Pay-to-Tapscript-Hash) — Sept 2025 rewrite
3. **P2MR** (Pay-to-Merkle-Root) — Feb 2026, final name

## Related Work

- **libbitcoinpqc** — Reference PQC library: https://github.com/cryptoquick/libbitcoinpqc
- **BIP 341** (Taproot) — Foundation P2MR builds upon
- **BIP 342** (TapScript) — Script execution rules reused by P2MR
- **BIP 347** (OP_CAT) — Enables Lamport/Winternitz signatures as alternative PQC path
- **QRAMP** — Complementary migration enforcement proposal by Agustin Cruz

## Sources

- https://github.com/bitcoin/bips/pull/1670
- https://bip360.org/bip360.html
- https://bip360.org/
- https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki
- https://delvingbitcoin.org/t/proposing-a-p2qrh-bip-towards-a-quantum-resistant-soft-fork/956
- https://delvingbitcoin.org/t/changes-to-bip-360-pay-to-quantum-resistant-hash-p2qrh/1811
- https://delvingbitcoin.org/t/major-bip-360-update/2170
- https://blockspace.media/insight/bitcoin-developers-merge-bip-360-in-first-move-to-address-quantum-computing-risks/
- https://groups.google.com/g/bitcoindev/c/oQKezDOc4us
- https://bitcoinmagazine.com/news/bitcoin-advances-toward-quantum-resistance
- https://github.com/cryptoquick/libbitcoinpqc
