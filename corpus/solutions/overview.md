# Post-Quantum Solutions for Bitcoin: Overview

**Confidence shelf-life:** 2 years

This document provides a comparative summary of all proposed post-quantum signature schemes and migration strategies for Bitcoin. See the companion documents for deep dives:

- [Hash-Based Signatures](hash-based.md) — Lamport, WOTS+, XMSS, SPHINCS+/SLH-DSA
- [Lattice-Based Signatures](lattice-based.md) — ML-DSA (Dilithium), FN-DSA (FALCON)
- [Hybrid Approaches](hybrid-approaches.md) — Classical + PQC, Taproot integration, BIP 360
- [Migration Strategies](migration-strategies.md) — QRAMP, QBIP, voluntary vs mandatory sunset

## Signature Scheme Comparison

| Scheme | Type | Sig Size | PK Size | Stateless | NIST Standard | Impl. Complexity | Security Basis |
|--------|------|----------|---------|-----------|---------------|------------------|----------------|
| ECDSA (current) | Elliptic curve | 71 B | 33 B | N/A | — | Simple | ECDLP (quantum-broken) |
| Schnorr (current) | Elliptic curve | 64 B | 32 B | N/A | — | Simple | DLP (quantum-broken) |
| **ML-DSA-44** | Lattice (MLWE) | **2,420 B** | 1,312 B | Yes | FIPS 204 (2024) | Simple | MLWE |
| **ML-DSA-65** | Lattice (MLWE) | **3,293 B** | 1,952 B | Yes | FIPS 204 (2024) | Simple | MLWE |
| **ML-DSA-87** | Lattice (MLWE) | **4,595 B** | 2,592 B | Yes | FIPS 204 (2024) | Simple | MLWE |
| **FN-DSA-512** | Lattice (NTRU) | **666 B** | 897 B | Yes | Draft FIPS 206 | Very Hard | NTRU-SIS |
| **FN-DSA-1024** | Lattice (NTRU) | **1,280 B** | 1,793 B | Yes | Draft FIPS 206 | Very Hard | NTRU-SIS |
| **SLH-DSA-128s** | Hash-based | **7,856 B** | 32 B | Yes | FIPS 205 (2024) | Moderate | Hash functions |
| **SLH-DSA-128f** | Hash-based | **17,088 B** | 32 B | Yes | FIPS 205 (2024) | Moderate | Hash functions |
| **SLH-DSA-256s** | Hash-based | **29,792 B** | 64 B | Yes | FIPS 205 (2024) | Moderate | Hash functions |
| XMSS (h=10) | Hash-based | ~2,500 B | ~64 B | **No** | RFC 8391 | Moderate | Hash functions |

## Size Multiplier vs ECDSA (per transaction input)

| Scheme | Sig + PK | Multiplier vs ECDSA (~104 B) | Tx/block impact |
|--------|----------|------------------------------|-----------------|
| FN-DSA-512 | ~1,563 B | **~15x** | ~85% reduction |
| ML-DSA-44 | ~3,732 B | **~36x** | ~93% reduction |
| ML-DSA-87 | ~7,187 B | **~69x** | ~97% reduction |
| SLH-DSA-128s | ~7,888 B | **~76x** | ~97% reduction |
| SLH-DSA-128f | ~17,120 B | **~165x** | ~99% reduction |

## Recommendation Matrix

### By Priority

| If you prioritize... | Best choice | Why |
|----------------------|-------------|-----|
| **Smallest signatures** | FN-DSA-512 (666 B) | Most compact PQC scheme; closest to classical sizes |
| **Strongest security** | SLH-DSA-128s (7,856 B) | Hash-only assumption; most conservative |
| **Implementation simplicity** | ML-DSA-44 (2,420 B) | Clean code, no FP math, already standardized |
| **Standardization maturity** | ML-DSA-44 or SLH-DSA | FIPS 204/205 finalized (Aug 2024) |
| **Bitcoin throughput** | FN-DSA-512 | Least block space impact of PQC options |
| **Hedge against PQC failure** | Hybrid (Schnorr + any PQC) | Two independent security assumptions |

### The Pragmatic Path

For Bitcoin, the most likely trajectory is:

1. **Near-term (2026–2027)**: BIP 360 (P2MR) activated — removes quantum-vulnerable key-path from Taproot. No PQC signatures yet, but the structural foundation is in place.

2. **Medium-term (2027–2029)**: Follow-on soft fork adding PQC signature verification opcodes. **ML-DSA-44** is the likely first candidate due to standardization maturity and implementation simplicity. **FN-DSA-512** may follow once FIPS 206 is finalized.

3. **Long-term (2029–2035)**: Migration incentives or sunset deadlines for legacy address types. The political battle over Satoshi's coins and mandatory migration.

4. **Contingency**: If lattice assumptions are broken, fall back to **SLH-DSA** (hash-based). This is the "emergency backup" — much larger signatures but unbreakable without breaking hash functions.

## Migration Strategy Comparison

| Strategy | Mechanism | Protects Lost Keys? | Consensus Difficulty | Risk |
|----------|-----------|--------------------|--------------------|------|
| **Voluntary** | New address type, no deadline | No | Low | Millions BTC remain vulnerable |
| **QRAMP** | Mandatory sunset, coins burned | No (burned) | Very High | Seen as confiscation |
| **QBIP** | Phased sunset + ZK recovery | Partially (Phase C) | High | Complex, untested ZK path |
| **Incentivized** | Fee discounts for migration | No | Medium | May be insufficient |
| **Do nothing** | No action on existing coins | No | None | Quantum theft of billions |

## The Core Trade-off

Every solution involves choosing a position on two axes:

**Cryptographic conservatism vs. practicality**:
- Hash-based (SLH-DSA): Maximum security, minimum assumptions, but 76x+ size overhead
- Lattice-based (ML-DSA, FN-DSA): Practical sizes, but younger security assumptions
- Hybrid: Both, at additive cost

**Property rights vs. network security**:
- Voluntary migration: Respects property rights, leaves network vulnerable
- Mandatory migration: Secures the network, violates property rights for lost-key coins
- Do nothing: Preserves status quo, risks catastrophic theft event

There is no solution that is both maximally secure and minimally disruptive. The Bitcoin community must choose which trade-offs it can accept.

## Open Research Problems

1. **PQC signature aggregation**: No production-ready equivalent of MuSig/Schnorr aggregation for PQC schemes. Critical for multisig, CoinJoin, and Lightning.
2. **Block space scaling**: How to maintain transaction throughput with 15–76x larger signatures. Layer-2 (Lightning) helps but doesn't fully solve on-chain demand.
3. **ZK proof of key ownership**: The QBIP Phase C recovery mechanism (proving BIP-39 seed knowledge without revealing the key) is theoretically possible but not yet implemented.
4. **Quantum-safe Lightning**: Channel operations need fast, compact signatures. FN-DSA-512 may be viable; SLH-DSA is likely too large.
5. **Timeline uncertainty**: When will a cryptographically-relevant quantum computer exist? Estimates range from 2030 (optimistic) to 2050+ (pessimistic) to never (for Bitcoin-relevant key sizes).

## Sources

- NIST FIPS 204: ML-DSA (August 2024)
- NIST FIPS 205: SLH-DSA (August 2024)
- NIST FIPS 206: FN-DSA (Draft, submitted August 2025)
- BIP 360: Pay-to-Merkle-Root (February 2026)
- QRAMP: Quantum-Resistant Address Migration Protocol (February 2025)
- QBIP: Post Quantum Migration and Legacy Signature Sunset (qbip.org)
- Project Eleven: Post-quantum proposals analysis
- ePrint 2026/374: WOTS-Tree for post-quantum Bitcoin
- Federal Reserve: "Harvest Now, Decrypt Later" analysis (September 2025)
