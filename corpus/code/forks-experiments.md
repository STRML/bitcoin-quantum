# Bitcoin Forks, Experiments, and Integration Projects

**Confidence shelf-life:** 3 months

This document covers projects that integrate post-quantum cryptography into Bitcoin or Bitcoin-like systems, including forks, testnet experiments, and Bitcoin-specific libraries.

---

## libbitcoinpqc (BIP-360 Reference Library)

**Repository:** https://github.com/cryptoquick/libbitcoinpqc
**Language:** C (with Rust, Python, and Node.js bindings)
**Status:** Active development
**Last commit:** Ongoing (69 commits as of early 2026, created March 2025)
**Stars/forks:** 27 / 8

**What it implements:**
The official cryptographic library for BIP-360 (P2QRH / QuBit soft fork). Implements ML-DSA-44 (formerly CRYSTALS-Dilithium) and SLH-DSA-SHAKE-128s (formerly SPHINCS+) with a unified C API. Provides bindings for Rust, Python, and Node.js to enable cross-language integration.

**Depends on:**
- sphincsplus reference (commit 7ec789a)
- dilithium reference (commit 444cdcc)

**Notable contributors:**
Hunter Beast (cryptoquick) -- lead author of BIP-360; Ethan Heilman -- co-author of BIP-360 (also authored BIP 347); Isabel Foxen Duke -- co-author; Jon Atack, Murch, D++, Ava Chow -- contributors

**Key files:**
- `src/` -- Core C implementation of signing/verification
- `include/libbitcoinpqc/` -- Public API headers
- `python/` -- Python bindings
- `nodejs/` -- Node.js bindings
- `fuzz/` -- Fuzzing targets (keypair gen, signing, cross-algorithm)
- `benches/` -- Performance benchmarks

**Testing approach:**
Comprehensive fuzzing via cargo-fuzz with three targets. Unit tests for key generation, signing, and verification. Cross-algorithm testing.

**Relation to BIP-360:**
This IS the BIP-360 reference implementation library. It provides the cryptographic primitives that a future Bitcoin Core PR would use for P2QRH output validation.

---

## pqc-bitcoin (QBlockQ Fork)

**Repository:** https://github.com/QBlockQ/pqc-bitcoin
**Language:** C++ (65%), Python (20.1%), C (10.9%)
**Status:** Proof of concept
**Last commit:** ~26 commits total
**Stars/forks:** 18 / 3

**What it implements:**
A full fork of Bitcoin Core with integrated PQC signature schemes. Supports four signature algorithms (SPHINCS+, CRYSTALS-Dilithium, FALCON, SQIsign) and three key encapsulation mechanisms (Kyber, FrodoKEM, NTRU). Features a HybridKey class for managing both classical and PQC keys simultaneously.

**Depends on:**
GCC 7+, CMake 3.13+, OpenSSL 1.1+, Boost 1.70+, Bitcoin Core codebase

**Key files:**
- `src/` -- Modified Bitcoin Core source with PQC integration
- `doc/pqc.md` -- PQC-specific documentation
- `test/` -- Validation suite

**Testing approach:**
Regression testing via `make check`. PQC key generation validation through `bitcoin-cli pqc-keygen`. Algorithm selection via CLI flags (`-pqc=1 -pqcalgo=kyber,ntru`).

**Relation to BIP-360:**
Not directly related to BIP-360. This is an independent experimental fork that takes a broader approach (more algorithms, KEMs) than BIP-360 specifies.

---

## BTQ Bitcoin Quantum Core

**Repository:** https://github.com/bitcoinq (also https://github.com/BitcoinQ)
**Website:** https://www.bitcoinq.xyz/
**Language:** C++ (Bitcoin Core fork)
**Status:** Active -- public testnet launched January 2026
**Last commit:** Ongoing

**What it implements:**
A fork of Bitcoin Core that completely replaces ECDSA with ML-DSA (FIPS 204). Release 0.2 supports the full lifecycle: wallet creation, transaction signing, verification, and mining using quantum-resistant cryptography. Earlier versions used XMSS (Extended Merkle Signature Scheme); the project has since standardized on ML-DSA.

**Key modifications from Bitcoin Core:**
- Block size increased to 64 MiB (from 1 MB) to accommodate larger PQ signatures
- Script limits increased for PQ signature verification
- Full ECDSA replacement (not hybrid)
- FIPS 204 standardized ML-DSA providing 128-bit post-quantum security

**Testing approach:**
Public testnet for wallet/transaction/mining validation. Chain allows external participation for testing wallets, nodes, and tooling.

**Relation to BIP-360:**
Not directly aligned with BIP-360. BTQ takes a "full replacement" approach (remove ECDSA entirely) whereas BIP-360 proposes a hybrid approach with new P2QRH output types alongside existing address types. BTQ is also a separate chain, not a soft fork proposal for Bitcoin mainnet.

**Commercial roadmap (announced):**
- Q4 2025: Testnet launch (completed January 2026)
- Q1 2026: Enterprise pilot programs
- Q2 2026: Mainnet launch with migration tools

---

## quantum-bitcoin (10d9e)

**Repository:** https://github.com/10d9e/quantum-bitcoin
**Language:** Rust (100%)
**Status:** Educational / proof of concept
**Stars/forks:** 21 / 3

**What it implements:**
A modular Bitcoin-like framework demonstrating how to swap in Dilithium (lattice-based) signatures in place of secp256k1. Defines a `SigningAlgorithm` trait that abstracts cryptographic operations, with `Wallet<T>` and `Transaction<T>` types generic over the signing algorithm. Includes a basic Proof-of-Work mining implementation.

**Key files:**
- `src/` -- Core library with trait-based signing abstraction
- `examples/bitcoin` -- Traditional secp256k1 transaction demo
- `examples/quantum_bitcoin` -- Dilithium-based transaction demo

**Testing approach:**
Example binaries demonstrating wallet creation, transaction signing/verification, and block mining with difficulty adjustment.

**Relation to BIP-360:**
Not related to BIP-360. This is an independent educational project demonstrating the concept of algorithm-agile Bitcoin. Argues that Bitcoin's difficulty adjustment already provides natural resilience to quantum mining advantages.

**Associated paper:**
"Towards Post-Quantum Bitcoin Blockchain using Dilithium Signature" (published at CiC / IACR)

---

## Rusty-Falcon (HD Wallet Experiment)

**Repository:** https://github.com/Quantus-Network/rusty-falcon
**Language:** Rust
**Status:** Active

**What it implements:**
A FALCON implementation with BIP-32/BIP-39-compatible hierarchical deterministic key derivation. Demonstrates how PQC wallets might derive keys from a mnemonic seed phrase, analogous to how current Bitcoin wallets work with secp256k1.

**Depends on:**
`rust-fn-dsa` crate (Thomas Pornin's implementation)

**Testing approach:**
NIST KAT vectors from PQClean Falcon 1024 Padded

**Relation to BIP-360:**
Explores wallet-layer concerns that BIP-360 will eventually need to address: How do you derive PQC keys hierarchically? BIP-360 does not yet specify this.

---

## Bitcoin Core / secp256k1 PQC Status

**Repository:** https://github.com/bitcoin/bitcoin
**secp256k1:** https://github.com/bitcoin-core/secp256k1

**Status:** No PQC pull requests exist

As of early 2026:
- **No PRs to bitcoin/bitcoin** touch post-quantum cryptography
- **No PRs to bitcoin-core/secp256k1** add PQC algorithms
- **BIP-360** was merged into the bitcoin/bips repository (PR #1670) as a specification, but no corresponding code PR exists for Bitcoin Core
- The Chaincode Labs analysis (May 2025) noted all Bitcoin PQC initiatives "remain at an early and exploratory stage"

The gap between BIP-360 (specification) and Bitcoin Core (implementation) has not been bridged. Hunter Beast has indicated that three full-time engineers were hired to accelerate BIP-360 technical objectives, which may include preparing a Bitcoin Core PR.

---

## Project Eleven

**Website:** https://blog.projecteleven.com/
**Status:** Active (raised $6M seed round, June 2025; followed by Series A)

**What it does:**
Not a code implementation per se, but a company focused on Bitcoin quantum readiness. Published analyses of PQC proposals for Bitcoin, including comparisons of BIP-360 (P2QRH), taproot-based just-in-time upgrades, and NTC witness aggregation. Noted that no Rust PQC implementation has been professionally audited.

**Key publications:**
- "A look at post quantum proposals for Bitcoin" -- comparative analysis of BIP-360, taproot PQ upgrade, and NTC aggregation
- "The State of Post-Quantum Cryptography in Rust: The Belt is Vacant" -- assessment of Rust PQC audit status

**Relation to BIP-360:**
Independent analysis and advocacy. Not a competing proposal.

---

## Notable Altcoin/Adjacent Experiments

### Quantum Resistant Ledger (QRL)
- Not a Bitcoin fork; separate blockchain built from scratch with XMSS
- Has been running mainnet since 2018
- Demonstrates that PQC blockchains can work in practice

### Ethereum PQC Proposals
- "Hybrid Post-Quantum Signatures for Bitcoin and Ethereum" paper (2025) proposes protocol-level integration for both chains
- Separate effort from Bitcoin-specific work

---

## Summary Table

| Project | Type | Algorithm(s) | BIP-360 Aligned | Network | Maturity |
|---------|------|--------------|-----------------|---------|----------|
| libbitcoinpqc | Library | ML-DSA-44, SLH-DSA-128s | Yes (IS the ref impl) | N/A | Early |
| pqc-bitcoin | Core fork | SPHINCS+, Dilithium, FALCON, SQIsign | No | None | PoC |
| BTQ Quantum Core | Core fork | ML-DSA (full replacement) | No | Testnet | Alpha |
| quantum-bitcoin | Demo | Dilithium | No | None | Educational |
| rusty-falcon | Wallet | FALCON (HD derivation) | Partial | None | Experimental |
| Bitcoin Core | Upstream | None | Pending | Mainnet | N/A |
