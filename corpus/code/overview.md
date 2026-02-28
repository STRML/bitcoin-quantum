# Bitcoin Post-Quantum Code Work: Overview

**Confidence shelf-life:** 3 months

## State of Implementation Maturity

The landscape of Bitcoin post-quantum code work is **early-stage and experimental**. No production-ready, fully integrated Bitcoin node exists with post-quantum cryptography (PQC). The work divides into three tiers:

### Tier 1: Foundational Libraries (Most Mature)
- **NIST reference implementations** (pq-crystals/dilithium, sphincs/sphincsplus, falcon-sign.info) are well-tested, KAT-validated, and form the bedrock for all downstream work.
- **PQClean** (669 stars) provides clean, portable C implementations used by liboqs, pqcrypto Rust crate, and others.
- **liboqs** (Open Quantum Safe) wraps these in a unified C API with bindings for Rust, Python, and more. Explicitly marked "not for production."
- **fn-dsa** (Thomas Pornin) provides a high-quality Rust implementation of FALCON/FN-DSA with AVX2 optimizations.

### Tier 2: Bitcoin-Specific Libraries (Active Development)
- **libbitcoinpqc** (Hunter Beast / cryptoquick) is the official BIP-360 cryptographic library. Implements ML-DSA-44 and SLH-DSA-SHAKE-128s in C with Rust/Python/Node.js bindings. Has fuzzing infrastructure. 27 stars, 69 commits as of early 2026. This is the most important Bitcoin-specific PQC library.

### Tier 3: Forks and Experiments (Proof of Concept)
- **pqc-bitcoin** (QBlockQ) is a Bitcoin Core fork with SPHINCS+, Dilithium, FALCON, and SQIsign. 18 stars, 26 commits. Proof-of-concept quality.
- **BTQ Bitcoin Quantum Core** replaces ECDSA entirely with ML-DSA. Launched a public testnet in January 2026. Commercially backed but not upstream Bitcoin.
- **quantum-bitcoin** (10d9e) is a Rust demo of modular Dilithium signing in a Bitcoin-like framework. Educational, 21 stars.

## What Code Exists

| Category | Project | Status | Production Ready? |
|----------|---------|--------|-------------------|
| PQC primitives | NIST refs, PQClean, liboqs | Mature | No (research only) |
| Bitcoin PQC library | libbitcoinpqc | Active dev | No |
| Bitcoin Core fork | pqc-bitcoin | PoC | No |
| Bitcoin Core fork | BTQ Quantum Core | Testnet | No |
| Modular demo | quantum-bitcoin | Educational | No |
| Rust FALCON | fn-dsa, falcon-rust, pqcrypto-falcon | Various | No |
| Rust PQC | pqcrypto, liboqs-rust | Usable | No (unaudited) |

## What Code is Missing

### Critical Gaps
1. **No Bitcoin Core PR for PQC** -- There is no pull request to bitcoin/bitcoin implementing post-quantum signatures. BIP-360 exists as a specification only, with libbitcoinpqc as a separate library, but no integration into Core.
2. **No secp256k1 PQC extension** -- The bitcoin-core/secp256k1 library has no PRs or branches adding post-quantum algorithms.
3. **No audited PQC library for Bitcoin** -- No Rust or C implementation of PQC for Bitcoin has undergone a professional cryptographic audit (as noted by Project Eleven).
4. **No FALCON in libbitcoinpqc** -- BIP-360's library implements ML-DSA and SLH-DSA but not FALCON/FN-DSA (FIPS 206 is still in draft).
5. **No witness aggregation code** -- The NTC proposal (compressing PQ signatures via STARK proofs) has no public implementation.
6. **No migration tooling** -- No tools exist for migrating existing Bitcoin UTXOs to quantum-resistant address types.

### Needed but Not Yet Built
- Bitcoin Core consensus changes for P2QRH output type
- Wallet software supporting PQC key generation and address derivation
- Block validation rules for hybrid classical+PQC signatures
- Testnet/signet with BIP-360 address types (BTQ's testnet is a separate chain, not a Bitcoin signet)
- Performance benchmarks of PQC signature verification at Bitcoin's transaction throughput

## Is There a Working PQC Bitcoin Node?

**Not for Bitcoin mainnet.** The closest are:
- **BTQ Quantum Core 0.2** launched a public testnet in January 2026 with ML-DSA replacing ECDSA entirely. This is a separate chain, not a Bitcoin soft fork.
- **pqc-bitcoin** can theoretically run as a modified node but is not deployed on any network.
- BIP-360 specifies the protocol changes but no node implementation exists yet.

## Overall Assessment

The code ecosystem is in the **"library and specification" phase**. The cryptographic primitives are available (NIST standards, PQClean, liboqs), and the Bitcoin-specific specification exists (BIP-360 + libbitcoinpqc), but the integration into Bitcoin Core has not begun. The gap between "we have a crypto library" and "we have a deployable soft fork" remains large.

The hiring of three full-time engineers for BIP-360 (announced May 2025) and Ethan Heilman joining as co-author suggest the pace will accelerate, but as of early 2026, no Bitcoin Core PR for PQC exists.
