# SLH-DSA (SPHINCS+) / FIPS 205

**Last updated:** 2026-02-28
**Confidence shelf-life:** Stable (NIST FIPS standard)

**Type:** Hash-based (stateless)
**NIST status:** FIPS 205, finalized August 13, 2024
**Security basis:** Security of the underlying hash functions (SHA-256, SHA-512, SHAKE128, SHAKE256)

## Overview

SLH-DSA (Stateless Hash-Based Digital Signature Algorithm) is based on the SPHINCS+ submission. It is fundamentally different from the lattice-based schemes (ML-DSA, FN-DSA) in that its security relies entirely on the properties of hash functions -- collision resistance, preimage resistance, and second-preimage resistance. No algebraic structure is assumed or exploited.

This makes SLH-DSA the most conservative and trust-minimizing PQ signature scheme standardized by NIST. If you trust SHA-256 (which Bitcoin already relies on extensively), you can trust SLH-DSA. There is no "lattice problem could break" risk.

The trade-off: signatures are large and signing is slow.

## Parameter Sets

FIPS 205 standardizes 12 parameter sets across three security levels, two speed/size trade-offs, and two hash function families.

### Naming Convention
`SLH-DSA-{hash}-{level}{variant}` where:
- `hash` = SHA2 or SHAKE
- `level` = 128, 192, or 256 (NIST security level)
- `variant` = s (small signatures, slower signing) or f (fast signing, larger signatures)

### Size Table

| Parameter Set | NIST Level | Public Key | Signature | Hash |
|--------------|------------|------------|-----------|------|
| SLH-DSA-SHA2-128s | 1 | 32 B | 7,856 B | SHA-256 |
| SLH-DSA-SHA2-128f | 1 | 32 B | 17,088 B | SHA-256 |
| SLH-DSA-SHA2-192s | 3 | 48 B | 16,224 B | SHA-512 |
| SLH-DSA-SHA2-192f | 3 | 48 B | 35,664 B | SHA-512 |
| SLH-DSA-SHA2-256s | 5 | 64 B | 29,792 B | SHA-512 |
| SLH-DSA-SHA2-256f | 5 | 64 B | 49,856 B | SHA-512 |
| SLH-DSA-SHAKE-128s | 1 | 32 B | 7,856 B | SHAKE128 |
| SLH-DSA-SHAKE-128f | 1 | 32 B | 17,088 B | SHAKE128 |
| SLH-DSA-SHAKE-192s | 3 | 48 B | 16,224 B | SHAKE256 |
| SLH-DSA-SHAKE-192f | 3 | 48 B | 35,664 B | SHAKE256 |
| SLH-DSA-SHAKE-256s | 5 | 64 B | 29,792 B | SHAKE256 |
| SLH-DSA-SHAKE-256f | 5 | 64 B | 49,856 B | SHAKE256 |

Key observations:
- Public keys are tiny (32-64 bytes) -- comparable to or smaller than ECDSA compressed keys
- "s" variants have roughly 2x smaller signatures than "f" variants at the same security level
- The range is enormous: from 7,856 B (128s) to 49,856 B (256f)

## Sizes vs ECDSA and Schnorr

| Metric | ECDSA DER | Schnorr (Taproot) | SLH-DSA-SHA2-128s | SLH-DSA-SHA2-128f |
|--------|-----------|-------------------|-------------------|-------------------|
| Public key | 33 bytes | 32 bytes | 32 bytes | 32 bytes |
| Signature | 71-72 bytes | 64 bytes | 7,856 bytes | 17,088 bytes |
| vs ECDSA | 1x | 0.89x | 109x larger | 237x larger |
| vs Schnorr | 1.13x | 1x | 122.8x larger | 267x larger |
| Key generation | fast | fast | fast | fast |
| Signing | fast | fast | ~200 ms | ~10 ms |
| Verification | fast | fast | moderate (faster than f) | moderate |

## Performance Benchmarks

### Signing Speed (the bottleneck)

SLH-DSA signing is slow by cryptographic standards because it constructs a Merkle tree of one-time signatures:

| Parameter | Approximate signing time (x86_64) | Hashes computed |
|-----------|----------------------------------|-----------------|
| 128s | ~200 ms | ~2 million |
| 128f | ~10 ms | ~100K |
| 192s | ~400 ms | ~4 million |
| 192f | ~20 ms | ~200K |
| 256s | ~600 ms | ~8 million |
| 256f | ~30 ms | ~400K |

The "f" variants are roughly 20x faster at signing, but produce 2x larger signatures.

### Verification Speed
- "s" variants: faster verification (fewer hashes to recompute)
- "f" variants: slower verification
- In absolute terms: verification is moderate, typically 1-10 ms depending on parameter set. Slower than ML-DSA or FN-DSA verification, but not catastrophically so.

### Hardware Acceleration
The SLotH project (SLH-DSA accelerator) demonstrated that a single hash unit can speed up SLH-DSA by 10-100x, potentially making signing practical even for embedded devices. Bitcoin ASICs already contain SHA-256 engines, which could be repurposed.

## Properties

- **Stateless?:** Yes -- this is SPHINCS+'s key innovation over earlier hash-based schemes (XMSS, LMS). No state tracking between signatures. Critical for Bitcoin wallets.
- **Security level:** NIST Level 1 (128), Level 3 (192), Level 5 (256)
- **Security assumption:** Hash function security only. If SHA-256 (or SHAKE) is secure, SLH-DSA is secure. No lattice, no group theory, no number theory.
- **Constant-time implementation:** Straightforward. Hash functions are the only primitive, and constant-time hash implementations are well-understood.
- **Side-channel resistance:** Excellent. No floating-point arithmetic, no complex algebraic operations. Hash computations have minimal side-channel surface.

## How It Works (Simplified)

SLH-DSA builds a "hypertree" structure:

1. **WOTS+ (Winternitz One-Time Signatures):** At the leaf level, messages are signed with hash-based one-time signatures
2. **Merkle trees:** Multiple WOTS+ keys are organized into Merkle trees, with the root serving as the "few-time" signature public key
3. **Hypertree:** Multiple layers of Merkle trees are stacked, where each layer certifies the next
4. **FORS (Forest of Random Subsets):** A few-time signature scheme that signs the actual message hash

The large signature size comes from including authentication paths through all these tree layers.

## Bitcoin Fit Analysis

**Score: 4/10**

Pros:
- **Most conservative security**: Relies only on hash functions. If SHA-256 is secure (which Bitcoin already assumes), SLH-DSA is secure. No "what if lattices break?" concern
- **Tiny public keys**: 32 bytes at Level 1 -- essentially the same as compressed ECDSA keys. No UTXO set bloat
- **Stateless**: Safe for all wallet types
- **Simple implementation**: Hash functions only. Easiest to audit and implement correctly. Minimal side-channel attack surface
- **Uses SHA-256**: Bitcoin nodes and mining ASICs already have optimized SHA-256 implementations. Hardware acceleration is natural
- **Defense-in-depth**: If lattice-based schemes are later broken, SLH-DSA remains secure. Perfect for a conservative fallback

Cons:
- **Enormous signatures**: 7,856 bytes at minimum (128s). This is 109x larger than ECDSA DER (71-72 B) and 122.8x larger than Schnorr/Taproot (64 B). A single transaction input would consume nearly 8 KB
- **Block space devastation**: Max ~500 simple transactions per block with SLH-DSA-128s. Throughput drops by ~32x vs current ECDSA
- **Slow signing**: ~200 ms for the "s" variant, ~10 ms for the "f" variant. The "s" variant is noticeably slow for interactive use
- **Size/speed dilemma**: Want smaller signatures? Signing is 20x slower (200ms vs 10ms). Want faster signing? Signatures are 2x larger (17 KB vs 8 KB). There is no good middle ground
- **No aggregation**: Cannot aggregate multiple SLH-DSA signatures, compounding the block space problem
- **Verification cost**: Slower verification than lattice schemes, though still practical

**Key concern:** The signature sizes are simply too large for SLH-DSA to serve as Bitcoin's primary signature scheme. At 7,856 bytes minimum, block capacity would collapse. However, SLH-DSA is an excellent candidate for a *secondary* or *fallback* role.

## The Case for SLH-DSA as Bitcoin's "Insurance Policy"

While SLH-DSA is impractical as a primary signature scheme, it has a compelling role as a backup:

### Taproot Script-Path Fallback
A Taproot output could include an SLH-DSA verification leaf alongside the primary (FN-DSA or ML-DSA) key path. In normal operation, the compact lattice-based signature is used. If lattice problems are broken, users can spend via the SLH-DSA script path.

### OP_SLHDSA Proposal
Some proposals suggest a new opcode for SLH-DSA verification, enabling:
- Vault constructions with PQ-safe time-locked recovery
- Multi-sig setups mixing lattice-based (speed) and hash-based (conservatism) signatures
- Emergency migration paths if lattice assumptions fail

### QRL Project Zond
The Quantum Resistant Ledger (QRL) project has adopted SPHINCS+ as their signature scheme, demonstrating that a blockchain can operate with hash-based signatures -- though QRL has different block space economics than Bitcoin.

## Parameter Set Recommendation for Bitcoin

If SLH-DSA is used in Bitcoin (likely in a fallback role):

| Use Case | Recommended Parameter | Rationale |
|----------|----------------------|-----------|
| Taproot fallback leaf | SLH-DSA-SHA2-128s | Minimizes signature size. Signing speed irrelevant (emergency use only). Uses Bitcoin's native SHA-256. |
| Interactive wallet use | SLH-DSA-SHA2-128f | Faster signing (10ms vs 200ms). Larger sigs (17 KB) acceptable if rarely used. |
| Maximum conservatism | SLH-DSA-SHA2-256s | Highest security. 30 KB sigs. Only for high-value cold storage with emergency-only spending. |

## Links
- Official spec: https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf
- NIST page: https://csrc.nist.gov/pubs/fips/205/final
- SPHINCS+ website: https://sphincs.org/
- SLotH accelerator: https://github.com/slh-dsa/sloth
- Smaller SLH-DSA research (NIST 2025): https://csrc.nist.gov/csrc/media/presentations/2025/sphincs-smaller-parameter-sets/sphincs-dang_2.2.pdf

## Sources
- FIPS 205 specification: https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.205.pdf
- DigiCert SLH-DSA overview: https://www.digicert.com/insights/post-quantum-cryptography/sphincs
- SPHINCS+ Wikipedia: https://en.wikipedia.org/wiki/SPHINCS+
- Smaller SLH-DSA research (Fluhrer & Dang): https://eprint.iacr.org/2024/018.pdf
- SLotH accelerator paper: https://eprint.iacr.org/2024/367.pdf
- Making SLH-DSA 10-100x faster: https://conduition.io/code/fast-slh-dsa/
- QRL Project Zond (SPHINCS+ adoption): https://www.theqrl.org/blog/embracing-sphincs-a-strategic-shift-for-qrl-project-zond/
- OP_SLHDSA Bitcoin proposal: https://blog.projecteleven.com/posts/a-look-at-post-quantum-proposals-for-bitcoin
- Utimaco PQC overview: https://utimaco.com/news/blog-posts/nists-final-pqc-standards-are-here-what-you-need-know
