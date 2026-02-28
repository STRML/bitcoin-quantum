# NIST Post-Quantum Cryptography Standards: Overview

**Last updated:** 2026-02-28
**Confidence shelf-life:** Stable (NIST FIPS standard)

## Why NIST Ran This Competition (2016-2024)

In 2016, NIST initiated the Post-Quantum Cryptography Standardization process in response to the growing threat that large-scale quantum computers pose to current public-key cryptographic systems. RSA, ECC (including Bitcoin's secp256k1), and Diffie-Hellman key exchange all rely on the hardness of integer factorization or discrete logarithm problems -- problems that Shor's algorithm can solve in polynomial time on a sufficiently powerful quantum computer.

### Timeline

| Date | Milestone |
|------|-----------|
| Dec 2016 | NIST announces call for proposals |
| Nov 2017 | 82 submissions received; 69 deemed complete for Round 1 |
| Jan 2019 | Round 2: 26 algorithms advance |
| Jul 2020 | Round 3: 7 finalists + 8 alternates |
| Jul 2022 | First winners announced (CRYSTALS-Kyber, CRYSTALS-Dilithium, FALCON, SPHINCS+) |
| Aug 2024 | FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) published as final standards |
| 2025 (est.) | FIPS 206 (FN-DSA / FALCON) draft expected |
| Mar 2025 | HQC selected as fifth algorithm (KEM, Round 4 winner) |

## Finalized Signature Standards

Three digital signature standards were selected and finalized. A fourth (FALCON) is pending.

| Property | ML-DSA (FIPS 204) | FN-DSA (FIPS 206) | SLH-DSA (FIPS 205) |
|----------|-------------------|-------------------|---------------------|
| **Basis** | CRYSTALS-Dilithium | FALCON | SPHINCS+ |
| **Type** | Lattice (Module-LWE) | Lattice (NTRU) | Hash-based |
| **Status** | Final (Aug 2024) | Draft pending (~2025) | Final (Aug 2024) |
| **Stateless?** | Yes | Yes | Yes |
| **Smallest pubkey** | 1,312 B (ML-DSA-44) | 897 B (FN-DSA-512) | 32 B (SLH-DSA-128s) |
| **Smallest sig** | 2,420 B (ML-DSA-44) | 666 B (FN-DSA-512) | 7,856 B (SLH-DSA-128s) |
| **Verification speed** | Very fast (~20x faster than ECDSA) | Very fast (<0.1 ms) | Moderate (s variants faster than f) |
| **Signing speed** | Fast (~75 us at Level 5) | Fast (~0.2 ms for 512) | Slow (~0.2s for 128s, slower for higher levels) |
| **Implementation complexity** | Moderate | High (floating-point FFT, Gaussian sampling) | Low (hash functions only) |
| **Security assumption** | Module-LWE hardness | NTRU lattice hardness | Hash function security only |
| **Trust model** | Trust lattice math | Trust lattice math + complex implementation | Trust only hash functions (most conservative) |

## Comparison: Sizes vs Bitcoin's Current Signature Schemes

| Metric | ECDSA DER | Schnorr (Taproot) | ML-DSA-44 | FN-DSA-512 | SLH-DSA-128s |
|--------|-----------|-------------------|-----------|------------|--------------|
| Public key | 33 B | 32 B | 1,312 B | 897 B | 32 B |
| Signature | 71-72 B | 64 B | 2,420 B | 666 B | 7,856 B |
| vs ECDSA | 1x | 0.89x | 33.6x | 9.25x | 109x |
| vs Schnorr | 1.13x | 1x | 37.8x | 10.4x | 122.8x |
| **Combined (key+sig)** | **~105 B** | **~96 B** | **~3,732 B** | **~1,563 B** | **~7,888 B** |
| Combined bloat vs ECDSA | 1x | 0.91x | 36x | 15x | 75x |
| Combined bloat vs Schnorr | 1.09x | 1x | 38.9x | 16.3x | 82.2x |

## Bitcoin-Specific Considerations

### Block Space Impact

Bitcoin blocks are limited to ~4 MB (with SegWit weight). A typical transaction today uses ~1 input with ~105 bytes of signature + pubkey data.

| Scheme | Per-input overhead | Typical 1-in-2-out tx size | Max txs per block (est.) |
|--------|-------------------|---------------------------|-------------------------|
| ECDSA (current) | ~105 B | ~225 B | ~16,000 |
| FN-DSA-512 | ~1,563 B | ~1,683 B | ~2,400 |
| ML-DSA-44 | ~3,732 B | ~3,852 B | ~1,040 |
| SLH-DSA-128s | ~7,888 B | ~8,008 B | ~500 |

FN-DSA-512 reduces throughput by ~6-7x. ML-DSA-44 reduces it by ~15x. SLH-DSA-128s reduces it by ~32x.

### Node Validation Overhead

- **ML-DSA**: Verification is extremely fast (potentially faster than current ECDSA). Nodes would not bottleneck on signature checks.
- **FN-DSA**: Verification uses only integer arithmetic and is very fast (<0.1 ms). Minimal impact on IBD (Initial Block Download).
- **SLH-DSA**: Verification is moderate but not a major bottleneck. The real cost is bandwidth and storage from larger signatures.

### Wallet Compatibility

All three schemes are stateless, which is critical for Bitcoin. Stateful schemes (like XMSS/LMS) require tracking which one-time keys have been used -- a dangerous property for HD wallets, hardware wallets, and backup/restore scenarios.

### Taproot and Future Upgrades

Post-quantum schemes could be integrated via:
- **New SegWit version** (e.g., v2) with PQ-specific witness programs
- **Taproot script paths** adding a PQ verification leaf alongside existing Schnorr
- **New opcodes** (e.g., OP_SLHDSA as proposed) for verifying PQ signatures in Script

## Recommendation Matrix

| If Bitcoin prioritizes... | Best choice | Rationale |
|--------------------------|-------------|-----------|
| **Minimal block space impact** | FN-DSA-512 | Smallest combined pubkey+sig at 1,563 B. Only ~15x current overhead. |
| **Implementation simplicity & safety** | ML-DSA-44 | Simpler to implement correctly. No floating-point pitfalls. Well-understood. |
| **Maximum security conservatism** | SLH-DSA-128s | Relies only on hash function security. No lattice assumptions that could break. |
| **Fastest verification (node performance)** | ML-DSA-44 | Verification potentially 20x faster than current ECDSA. |
| **Pragmatic near-term deployment** | FN-DSA-512 | Best balance of size, speed, and security. Most often cited as top Bitcoin candidate. |
| **Defense in depth (hybrid)** | SLH-DSA-128s + ECDSA | Use hash-based as fallback alongside existing ECDSA in Taproot script paths. |

### The Likely Path for Bitcoin

Most analysis points to a **layered approach**:

1. **FN-DSA-512** (or ML-DSA-44) as the primary PQ signature scheme, replacing ECDSA/Schnorr for new address types
2. **SLH-DSA** as an optional conservative fallback in Taproot script paths
3. A **migration period** where both classical and PQ signatures coexist (hybrid mode)

The dominant concern is block space: even the most compact PQ scheme (FN-DSA-512) reduces throughput by ~6-7x. This makes signature aggregation, batching, and potential block size adjustments critical companion research areas.

## Sources
- NIST PQC Standardization: https://csrc.nist.gov/projects/post-quantum-cryptography
- FIPS 204 (ML-DSA): https://csrc.nist.gov/pubs/fips/204/final
- FIPS 205 (SLH-DSA): https://csrc.nist.gov/pubs/fips/205/final
- FIPS 206 (FN-DSA): https://csrc.nist.gov/presentations/2025/fips-206-fn-dsa-falcon
- NIST announcement (Aug 2024): https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
- Wikipedia timeline: https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization
- Blockchain PQ impact analysis: https://arxiv.org/abs/2510.09271
- Bitcoin PQ proposals survey: https://blog.projecteleven.com/posts/a-look-at-post-quantum-proposals-for-bitcoin
