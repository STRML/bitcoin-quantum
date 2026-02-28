# Reference Implementations of Post-Quantum Cryptography

**Confidence shelf-life:** 3 months

This document covers the upstream NIST reference implementations and their ecosystem of ports, bindings, and clean implementations that serve as building blocks for Bitcoin PQC work.

---

## CRYSTALS-Dilithium / ML-DSA (FIPS 204)

### Official Reference (pq-crystals/dilithium)

**Repository:** https://github.com/pq-crystals/dilithium
**Language:** C
**Status:** Active (reference for FIPS 204 standard)
**Stars:** ~542

**What it implements:**
The official reference implementation of the Dilithium signature scheme (now standardized as ML-DSA in FIPS 204). Includes both a portable reference implementation and an optimized x86 AVX2 implementation. Supports Dilithium2, Dilithium3, and Dilithium5 parameter sets.

**Key files:**
- `ref/` -- Portable reference C implementation
- `avx2/` -- Optimized AVX2 implementation
- `ref/sign.c` -- Core signing and verification logic
- `ref/poly.c` -- Polynomial arithmetic

**Testing approach:**
Known Answer Tests (KAT vectors) from NIST. Makefile targets for building test binaries.

**Relation to BIP-360:**
libbitcoinpqc uses ML-DSA-44 (the smallest Dilithium parameter set) as specified by BIP-360. The reference implementation here is the upstream source.

### mldsa-native (C90 portable)

**Repository:** https://github.com/pq-code-package/mldsa-native
**Language:** C (C90)
**Status:** Active

**What it implements:**
A secure, fast, and portable C90 implementation of ML-DSA / FIPS 204. Supports all three security levels: ML-DSA-44, ML-DSA-65, ML-DSA-87. Designed for embedded and cross-platform use.

### dilithium-py (Python)

**Repository:** https://github.com/GiacomoPope/dilithium-py
**Language:** Python
**Status:** Active

**What it implements:**
A pure Python implementation of both ML-DSA (FIPS 204) and CRYSTALS-Dilithium. Passes all NIST KAT vectors. Useful for testing and prototyping.

---

## SPHINCS+ / SLH-DSA (FIPS 205)

### Official Reference (sphincs/sphincsplus)

**Repository:** https://github.com/sphincs/sphincsplus
**Language:** C
**Status:** Active (reference for FIPS 205 standard)

**What it implements:**
The official SPHINCS+ reference code, submitted to NIST's PQC project. SPHINCS+ is a stateless hash-based signature scheme standardized as SLH-DSA in FIPS 205. Implements all 12 parameter sets with SHA-256, SHAKE, and Haraka hash functions.

**Key files:**
- `ref/` -- Reference implementation
- `ref/hash_sha2.c`, `ref/hash_shake.c`, `ref/hash_haraka.c` -- Hash function variants
- `ref/sign.c` -- Core signing logic

**Testing approach:**
KAT vectors, Makefile-based test suite.

**Relation to BIP-360:**
libbitcoinpqc implements SLH-DSA-SHAKE-128s (the smallest SPHINCS+ parameter set with SHAKE). BIP-360 includes SLH-DSA as the conservative, hash-based fallback option.

### SLotH (slh-dsa/sloth)

**Repository:** https://github.com/slh-dsa/sloth
**Language:** C
**Status:** Active

**What it implements:**
A portable, self-contained C implementation of all 12 SLH-DSA (FIPS 205) parameter sets. Derived from the SPHINCS+ NIST submission with minor modifications for FIPS compliance.

### slh-dsa-py (Python)

**Repository:** https://github.com/mjosaarinen/slh-dsa-py
**Language:** Python
**Status:** Active

**What it implements:**
A pedagogic Python implementation of SLH-DSA covering all 12 FIPS 205 variants in ~655 lines of code. More readable than the reference C code (~5000+ LOC). Passes all KAT vectors.

---

## FALCON / FN-DSA (FIPS 206 -- Draft)

### Official FALCON Reference

**Website:** https://falcon-sign.info/
**Language:** C
**Status:** Reference implementation available; FIPS 206 draft submitted August 2025, final standard expected late 2026 or early 2027

**What it implements:**
The original FALCON submission package includes specification, source code, scripts, and test vectors. FALCON produces significantly smaller signatures than ML-DSA: FN-DSA-512 signatures are ~666 bytes with ~897-byte public keys.

**Relation to BIP-360:**
BIP-360 does not currently include FALCON/FN-DSA because FIPS 206 has not been finalized. It may be added once the standard is published.

### rust-fn-dsa (Thomas Pornin)

**Repository:** https://github.com/pornin/rust-fn-dsa
**Language:** Rust
**Status:** Active
**Crate:** `fn-dsa` on crates.io

**What it implements:**
A high-quality Rust implementation of FN-DSA (Falcon) by Thomas Pornin, one of the original FALCON designers. Portable, `no_std` compatible, with AVX2 runtime detection. Performance comparable to the C reference. Includes the `ntrugen` key generation implementation.

**Notable contributors:**
Thomas Pornin (original FALCON co-designer)

**Key files:**
- Full crate implementing keygen, sign, verify
- AVX2-optimized inner loops with fallback

**Testing approach:**
NIST KAT test vectors, unit tests

### c-fn-dsa (Thomas Pornin)

**Repository:** https://github.com/pornin/c-fn-dsa
**Language:** C
**Status:** Active

**What it implements:**
C implementation of FN-DSA by the same author. Reference-quality C code with documentation.

### falcon-rust (aszepieniec)

**Repository:** https://github.com/aszepieniec/falcon-rust
**Language:** Rust
**Status:** Active
**Stars:** ~24, 8 forks

**What it implements:**
An independent Rust implementation of Falcon. Notes compatibility concerns with the final FN-DSA standard once published.

---

## PQClean (Multi-Algorithm Clean Implementations)

**Repository:** https://github.com/PQClean/PQClean
**Language:** C
**Status:** Active
**Stars:** ~669, 126 forks

**What it implements:**
Clean, portable, tested C implementations of multiple post-quantum schemes from the NIST PQC project. Includes Dilithium, SPHINCS+, FALCON, Kyber, and others. Designed for easy integration into downstream projects (liboqs, pqcrypto Rust crate, etc.).

**Depends on:**
No external dependencies by design -- implementations are standalone.

**Testing approach:**
Comprehensive test framework with KAT validation, memory safety checks, and CI across multiple compilers and platforms.

**Relation to BIP-360:**
PQClean implementations are the source for the pqcrypto Rust crate and are integrated into liboqs. They provide the vetted C code that libbitcoinpqc's Dilithium and SPHINCS+ implementations are based on.

---

## Open Quantum Safe (liboqs)

**Repository:** https://github.com/open-quantum-safe/liboqs
**Language:** C
**Status:** Active (MIT license)

**What it implements:**
A C library providing a common API for post-quantum key encapsulation and signature algorithms. Wraps implementations from PQClean and NIST submissions. Supports Linux, macOS, Windows on x86_64 and ARM.

**Depends on:**
PQClean implementations, cmake build system

**Key integrations:**
- `oqs-provider` for OpenSSL 3
- `OQS-BoringSSL` for TLS 1.3
- `OQS-OpenSSH` for SSH

**Testing approach:**
CI pipeline, KAT validation, fuzzing

**Relation to BIP-360:**
No direct Bitcoin integration. liboqs is a general-purpose library. Bitcoin-specific work uses libbitcoinpqc instead, which bundles the specific algorithms BIP-360 requires.

### liboqs-rust

**Repository:** https://github.com/open-quantum-safe/liboqs-rust
**Language:** Rust (bindings to C)
**Status:** Active

**What it implements:**
Rust wrappers for the liboqs C library, providing access to all OQS algorithms from Rust code.

---

## Rust PQC Ecosystem (pqcrypto)

**Repository:** https://github.com/rustpq/pqcrypto
**Language:** Rust (wrapping C from PQClean)
**Status:** Active

**What it implements:**
Rust bindings to PQClean implementations. Auto-generated wrappers providing idiomatic Rust APIs. Includes `pqcrypto-falcon` (Falcon-512/1024), `pqcrypto-dilithium`, `pqcrypto-sphincsplus`, and others.

**Key crates:**
- `pqcrypto-falcon` -- Falcon-512/1024 clean implementations
- `pqcrypto-dilithium` -- Dilithium 2/3/5
- `pqcrypto-sphincsplus` -- All SPHINCS+ parameter sets

**Testing approach:**
Generated test suites that validate against PQClean KAT vectors.

**Relation to BIP-360:**
Not directly used by libbitcoinpqc (which has its own C implementation), but available for Rust-based Bitcoin tooling that needs PQC primitives.

---

## Rusty-Falcon (HD Wallet Support)

**Repository:** https://github.com/Quantus-Network/rusty-falcon
**Language:** Rust
**Status:** Active

**What it implements:**
A Rust implementation of FALCON with hierarchical deterministic (HD) wallet support, imitating BIP-32 and BIP-39 (but not BIP-44) for FALCON key derivation. Uses the `rust-fn-dsa` crate internally.

**Testing approach:**
NIST KAT test cases from PQClean Falcon 1024 Padded implementation.

**Relation to BIP-360:**
Demonstrates how PQC key derivation might work in a wallet context, which BIP-360 will need but hasn't yet specified.
