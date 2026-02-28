# Lattice-Based Signature Schemes for Bitcoin

**Confidence shelf-life:** 2 years

Lattice-based cryptography builds security on the hardness of problems in high-dimensional lattices — specifically the difficulty of finding short vectors in structured lattice spaces. Unlike hash-based schemes (which rely only on hash function properties), lattice schemes make algebraic hardness assumptions. In exchange, they offer dramatically smaller signatures.

## Mathematical Foundations

### Learning With Errors (LWE)

The core hard problem: given a system of approximate linear equations over a finite field — `b ≈ As + e` where `s` is a secret vector and `e` is a small "error" vector — recover `s`. Without the error term, this is simple linear algebra. The error makes it hard, even for quantum computers.

### Module-LWE (MLWE)

A structured variant that works over polynomial rings (modules) rather than plain vectors. This structure enables much smaller keys and faster operations while (conjecturally) preserving hardness. MLWE is the foundation of CRYSTALS-Dilithium / ML-DSA.

### NTRU Lattices

An older (1996) lattice construction based on polynomial rings. The secret key is a short polynomial `f` such that `h = g/f mod q` for another short polynomial `g`. Security rests on the Short Integer Solution (SIS) problem over NTRU lattices — finding short vectors in the lattice defined by the public key `h`. NTRU lattices are the foundation of FALCON / FN-DSA.

### Key Distinction: MLWE vs NTRU

Both are lattice problems, but they differ in structure and security analysis:
- **MLWE** has stronger worst-case to average-case reductions (better theoretical foundations)
- **NTRU** enables more compact signatures but has a weaker theoretical security story — the secret key `(f, g)` is likely the shortest vector in the public lattice, making it structurally vulnerable to lattice reduction (though current parameters are believed safe)

## CRYSTALS-Dilithium / ML-DSA (NIST FIPS 204)

The primary NIST-standardized post-quantum signature scheme, finalized August 2024.

### How It Works

ML-DSA uses a Fiat-Shamir with Aborts framework over Module-LWE:

1. **Key generation**: Sample secret vectors `s1, s2` with small coefficients. Compute `t = As1 + s2` where `A` is a public matrix. Public key is `(A, t)`.
2. **Signing**: Sample a masking vector `y`, compute `w = Ay`, hash the high-order bits of `w` with the message to get challenge `c`. Compute `z = y + cs1`. **Rejection sampling**: if `z` would leak information about `s1` (too large), abort and retry. This "abort" mechanism is key to security — it ensures signatures don't leak the secret key.
3. **Verification**: Check that `Az - ct` has the correct high-order bits matching the hash.

### Parameter Sets

| Parameter Set | Security Level | Public Key | Private Key | Signature | Operations |
|--------------|---------------|------------|-------------|-----------|------------|
| ML-DSA-44 | NIST Level 2 (128-bit) | 1,312 B | 2,528 B | **2,420 B** | Fastest |
| ML-DSA-65 | NIST Level 3 (192-bit) | 1,952 B | 4,000 B | **3,293 B** | Medium |
| ML-DSA-87 | NIST Level 5 (256-bit) | 2,592 B | 4,864 B | **4,595 B** | Slowest |

### Bitcoin Comparison

| Metric | ECDSA | ML-DSA-44 | ML-DSA-87 |
|--------|-------|-----------|-----------|
| Signature | 71 B | 2,420 B | 4,595 B |
| Public key | 33 B | 1,312 B | 2,592 B |
| Total per input | ~104 B | ~3,732 B | ~7,187 B |
| Size multiplier | 1x | ~36x | ~69x |

### Strengths

- **Stateless**: No state management required — signs and verify without counters.
- **Fast**: Signing and verification are very fast (microsecond range on modern hardware).
- **Moderate size**: Signatures are roughly 1/3 the size of SPHINCS+ (smallest parameter set).
- **Simple implementation**: No floating-point arithmetic, no complex sampling. Clean, auditable code.
- **Strong theoretical foundation**: MLWE has well-studied worst-case to average-case reductions.
- **NIST standardized**: FIPS 204, finalized August 2024. Production-ready.

### Weaknesses

- **Still large for Bitcoin**: 2.4 KB signatures are ~34x larger than ECDSA. Significant throughput impact.
- **Algebraic assumptions**: Security rests on MLWE hardness, which is less conservative than hash-based security. A breakthrough in lattice algorithms could break it.
- **Key sizes**: Public keys (1.3–2.6 KB) are much larger than ECDSA (33 bytes), impacting address formats and UTXO set size.

## FALCON / FN-DSA (NIST FIPS 206)

The most compact post-quantum signature scheme. Selected by NIST specifically for bandwidth-constrained use cases. Expected final standardization in late 2026 or early 2027.

### How It Works

FALCON uses the GPV (Gentry-Peikert-Vaikuntanathan) framework over NTRU lattices:

1. **Key generation**: Generate short polynomials `f, g, F, G` satisfying `fG - gF = q` (the NTRU equation). The secret key is the basis `(f, g, F, G)` of a lattice. The public key is `h = g/f mod q`.
2. **Signing**: Hash the message to a point in the lattice. Use **Fast Fourier Sampling** (a tree-based discrete Gaussian sampler operating in the Fourier domain) to find a short lattice vector close to that point. This short vector is the signature.
3. **Verification**: Check that the signature vector is short (below a norm bound) and maps to the correct hash point.

### Parameter Sets

| Parameter Set | Security Level | Public Key | Signature | Status |
|--------------|---------------|------------|-----------|--------|
| FN-DSA-512 | NIST Level 1 (~128-bit) | 897 B | **666 B** | Draft FIPS 206 |
| FN-DSA-1024 | NIST Level 5 (~256-bit) | 1,793 B | **1,280 B** | Draft FIPS 206 |

### Bitcoin Comparison

| Metric | ECDSA | FN-DSA-512 | FN-DSA-1024 |
|--------|-------|------------|-------------|
| Signature | 71 B | 666 B | 1,280 B |
| Public key | 33 B | 897 B | 1,793 B |
| Total per input | ~104 B | ~1,563 B | ~3,073 B |
| Size multiplier | 1x | ~15x | ~30x |

FN-DSA-512 produces the most compact post-quantum signatures of any NIST-selected scheme — roughly **4x smaller than ML-DSA-44** and **12x smaller than SLH-DSA-128s**.

### The Implementation Complexity Problem

FALCON is notoriously difficult to implement correctly. NIST itself has acknowledged this:

**Gaussian sampling over NTRU lattices**: The core signing operation requires discrete Gaussian sampling using floating-point arithmetic in the Fourier domain (Fast Fourier Transform over the complex numbers). This is mathematically intricate and error-prone.

**Floating-point precision issues**: The Gaussian sampler relies on floating-point arithmetic for performance. Rounding errors accumulate during computation and can:
- Produce invalid signatures (correctness failure)
- Leak information about the secret key through error patterns (security failure)

A 2024 paper ("Do Not Disturb a Sleeping Falcon," ePrint 2024/1709) demonstrated that floating-point errors in the Falcon sampler can have security consequences, and a 2019 bug in the reference implementation was shown to be exploitable.

**Timing side channels**: The reference implementation's Gaussian sampler is **not constant-time** — execution time depends on the output value, creating a timing side channel. An attacker observing signing time can extract information about the secret key.

**Power analysis**: Even with timing-attack mitigations, the implementation is vulnerable to power analysis attacks. Research has identified leakage sources in the Gaussian sampling routines that enable secret key recovery through power trace analysis (ePrint 2025/351).

**Constant-time implementations exist** (Thomas Pornin's implementation) but add complexity and performance overhead. The fundamental challenge: implementing cryptographically-correct floating-point Gaussian sampling on diverse hardware (x86, ARM, embedded) without side channels is extremely difficult.

### FIPS 206 Standardization Status

- August 2025: NIST submitted the draft standard for FN-DSA (FIPS 206) for approval
- Expected final standard: Late 2026 or early 2027
- Note: FIPS 206 is not yet finalized, unlike FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA)

### Strengths

- **Most compact signatures**: 666 bytes at Level 1 — closest to classical ECDSA of any PQC scheme.
- **Fast verification**: Verification is very efficient.
- **Stateless**: No state management required.
- **Small total transaction overhead**: ~15x for FN-DSA-512 vs ~36x for ML-DSA-44.

### Weaknesses

- **Implementation complexity**: The hardest PQC scheme to implement correctly and securely.
- **Side-channel vulnerability**: Floating-point Gaussian sampling creates inherent side-channel risk.
- **Not yet standardized**: FIPS 206 is still in draft. Cannot be deployed in production until finalized.
- **NTRU security margin**: NTRU lattice problems are less well-studied than MLWE.
- **Hardware requirements**: Needs floating-point unit (or expensive emulation) for efficient signing.

## CRYSTALS-Kyber / ML-KEM (FIPS 203)

**Important note**: ML-KEM is a **Key Encapsulation Mechanism** (KEM), not a signature scheme. It is used for key exchange / encryption, not for signing transactions.

ML-KEM is relevant to Bitcoin only indirectly:
- It could be used in Lightning Network or other layer-2 protocols for quantum-resistant key exchange.
- It is NOT applicable to on-chain transaction signing.

Including it here only for completeness — ML-KEM should not be confused with ML-DSA when discussing Bitcoin's quantum-resistance needs.

## Cryptanalysis Status and Known Weaknesses

### Lattice Problem Hardness

The security of all lattice-based schemes ultimately rests on the presumed hardness of lattice problems (LWE, MLWE, NTRU-SIS). The current state:

**No polynomial-time quantum attacks known**: Unlike factoring (Shor's algorithm breaks RSA) or discrete log (Shor's algorithm breaks ECDSA), no efficient quantum algorithm is known for lattice problems. The best known quantum speedup for lattice reduction is modest (Grover-like square root speedup on some subroutines).

**Best classical attacks**: Lattice reduction algorithms (BKZ 2.0, progressive BKZ) with sieving subroutines. These are well-studied and parameter sizes are chosen to make them infeasible.

**Concerns**:
1. **Concrete security gaps**: For practical NTRU parameters, meaningful reduction-based security guarantees are not known. Security arguments rely on the absence of known attacks rather than proofs.
2. **NTRU structural vulnerability**: The secret key vector `(f, g)` is likely the shortest vector in the public lattice. If lattice reduction algorithms improve enough to find it efficiently, NTRU breaks. Current parameters are believed safe, but this structural property is a concern.
3. **Algebraic structure exploitation**: Module-LWE and NTRU use algebraic structure (polynomial rings) for efficiency. This structure might enable attacks not possible on unstructured lattices. No such attacks are currently known, but it remains an active research area.
4. **Parameter margin**: NIST security levels are calibrated against known attacks. A significant algorithmic breakthrough could require parameter increases, which would increase signature sizes further.

### Recent Developments (2024–2025)

- No practical breaks of NIST-selected lattice schemes have been published.
- A comprehensive survey (ePrint 2025/304) covers the state-of-the-art lattice attacks on NIST finalists and concludes current parameters are safe against known attacks.
- Active research continues on both attack and defense sides. The security landscape is considered stable but not static.

## Comparative Summary

| Scheme | Sig Size | PK Size | Stateless | Standardized | Implementation | Bitcoin Fit |
|--------|----------|---------|-----------|--------------|----------------|-------------|
| ML-DSA-44 | 2,420 B | 1,312 B | Yes | FIPS 204 (2024) | Simple | Good |
| ML-DSA-87 | 4,595 B | 2,592 B | Yes | FIPS 204 (2024) | Simple | Moderate |
| FN-DSA-512 | 666 B | 897 B | Yes | Draft FIPS 206 | **Very hard** | Best (if impl.) |
| FN-DSA-1024 | 1,280 B | 1,793 B | Yes | Draft FIPS 206 | **Very hard** | Good (if impl.) |

## Key Takeaway

Lattice-based signatures offer the best size/performance trade-off for Bitcoin among post-quantum candidates. FN-DSA-512 (666 B signatures) is the most compact option — "only" ~9x larger than ECDSA signatures — but comes with severe implementation complexity and is not yet standardized. ML-DSA-44 (2,420 B) is simpler, already standardized, and a pragmatic default choice. The main risk is that lattice hardness assumptions, while well-studied, are younger and less conservative than hash-based security. A breakthrough in lattice algorithms would require emergency migration to hash-based alternatives.

## Sources

- NIST FIPS 204: Module-Lattice-Based Digital Signature Standard (August 2024).
- NIST FIPS 206 (Draft): FN-DSA / FALCON, submitted for approval August 2025.
- ePrint 2024/1709: "Do Not Disturb a Sleeping Falcon: Floating-Point Error Sensitivity."
- ePrint 2025/351: "Thorough Power Analysis on Falcon Gaussian Sampling."
- ePrint 2025/304: "Lattice-based Cryptography: A survey on the security of the lattice-based NIST finalists."
- Pornin, T. "New Efficient, Constant-Time Implementations of Falcon." 2019.
- falcon-sign.info — FALCON specification and reference implementation.
