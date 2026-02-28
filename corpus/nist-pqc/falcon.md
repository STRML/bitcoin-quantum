# FN-DSA (FALCON) / FIPS 206

**Last updated:** 2026-02-28
**Confidence shelf-life:** Stable (NIST FIPS standard)

**Type:** Lattice-based (NTRU lattices)
**NIST status:** FIPS 206, draft pending (~2025). Selected for standardization in July 2022.
**Security basis:** Hardness of the Short Integer Solution (SIS) problem over NTRU lattices

## Overview

FN-DSA (FFT over NTRU-Lattice-Based Digital Signature Algorithm) is based on the FALCON submission, which stands for FAst Fourier Lattice-based COmpact signatures over NTRU. It produces the most compact signatures among all NIST PQ digital signature finalists, making it the most frequently cited candidate for bandwidth-constrained applications like Bitcoin.

FN-DSA uses a "hash-and-sign" paradigm with trapdoor sampling over NTRU lattices. The key innovation is using fast Fourier transforms (FFT) over the ring of integers modulo a cyclotomic polynomial to enable efficient Gaussian sampling during signing.

## Parameter Sets

| Parameter Set | NIST Level | Public Key | Private Key | Signature |
|--------------|------------|------------|-------------|-----------|
| FN-DSA-512 (logn=9) | 1 (128-bit) | 897 B | 1,281 B | 666 B |
| FN-DSA-1024 (logn=10) | 5 (256-bit) | 1,793 B | 2,305 B | 1,280 B |

Note: Unlike ML-DSA which has three parameter sets, FN-DSA has only two. There is no Level 3 option.

## Sizes vs ECDSA and Schnorr

| Metric | ECDSA DER | Schnorr (Taproot) | FN-DSA-512 | FN-DSA-1024 |
|--------|-----------|-------------------|------------|-------------|
| Public key | 33 bytes | 32 bytes | 897 bytes | 1,793 bytes |
| Signature | 71-72 bytes | 64 bytes | 666 bytes | 1,280 bytes |
| vs ECDSA | 1x | 0.89x | 9.25x larger | 17.8x larger |
| vs Schnorr | 1.13x | 1x | 10.4x larger | 20.0x larger |
| Key generation | fast | fast | ~5.7 ms | ~16.8 ms |
| Signing | fast | fast | ~0.2 ms | ~2.0 ms |
| Verification | fast | fast | <0.1 ms | <0.1 ms |

## Performance Benchmarks

Performance data from reference implementations on modern x86_64 CPUs:

- **Key generation**: Relatively expensive. FN-DSA-512: ~5.7 ms; FN-DSA-1024: ~16.8 ms. Involves computing an NTRU basis and its Gram-Schmidt orthogonalization. This is a one-time cost per key.
- **Signing**: FN-DSA-512: ~0.2 ms (210 us average); FN-DSA-1024: ~2.0 ms. Uses discrete Gaussian sampling via the FFT tree. Probabilistic -- some attempts may be rejected.
- **Verification**: Exceptionally fast. Uses only integer arithmetic (no floating point). Under 100 microseconds on modern CPUs. Comparable to RSA-2048 verification speed.

On embedded systems (STM32F4): FN-DSA-512 signing takes ~126 ms, still practical for hardware wallets.

## Properties

- **Stateless?:** Yes -- safe for Bitcoin HD wallets and hardware wallets
- **Security level:** NIST Level 1 (FN-DSA-512), Level 5 (FN-DSA-1024)
- **Security assumption:** NTRU lattice hardness (SIS problem). NTRU has been studied since 1996, providing ~30 years of cryptanalysis
- **Deterministic signatures:** Internally uses randomness for Gaussian sampling, but the scheme can be made deterministic with derandomization
- **Constant-time implementation:** Difficult. The core challenge (see below)

## Implementation Complexity: The Elephant in the Room

FN-DSA has been described by its own creators as "by far the most complicated cryptographic algorithm" among the PQC finalists. The complexity stems from several factors:

### Gaussian Sampling
- Signing requires sampling from a discrete Gaussian distribution over a lattice
- The sampler must be constant-time to resist side-channel attacks
- The Gaussian sampler accounts for ~58% of the cycle count during signing
- Getting the precision and timing right is a known source of implementation bugs

### Floating-Point Arithmetic
- FN-DSA uses floating-point FFT (not the integer-based NTT used by ML-DSA)
- IEEE 754 double-precision floating-point rounding can introduce side channels
- On platforms without hardware FPU (some embedded systems), floating-point emulation adds complexity and potential vulnerabilities

### Known Side-Channel Attacks

The "FALCON Down" attack (2021) demonstrated that side-channel leakage from floating-point multiplications during FFT can be exploited to recover the secret key:
- Targets the multiplication between known FFT(c) and secret FFT(f) coefficients
- Uses an "extend-and-prune" strategy to extract sign, mantissa, and exponent
- As of 2024, there is no fully secure hardware implementation against this attack class
- Software masking countermeasures exist but still show "significant first-order leakages" in empirical validation

### Implications for Bitcoin Hardware Wallets
Hardware wallets are prime targets for side-channel attacks (physical access). The difficulty of implementing FN-DSA securely in constrained environments is a serious concern for Bitcoin adoption.

## Bitcoin Fit Analysis

**Score: 7/10**

Pros:
- **Most compact PQ signatures**: 666 bytes at Level 1 is only ~9x larger than ECDSA DER (71-72 B) and ~10.4x larger than Schnorr/Taproot (64 B). This is the single most important advantage for Bitcoin
- **Compact combined overhead**: Pubkey (897 B) + sig (666 B) = 1,563 B total. Only ~15x current ECDSA, vs 36x for ML-DSA-44
- **Fast verification**: Critical for node performance. Integer-only verification means easy optimization
- **Stateless**: Safe for all Bitcoin wallet architectures
- **Practical on embedded**: 126 ms signing on STM32F4 is acceptable for hardware wallets
- **NTRU heritage**: 30 years of cryptanalysis on the underlying problem

Cons:
- **Implementation complexity**: The most complex PQ scheme to implement correctly. Bugs are likely in early implementations
- **Side-channel vulnerability**: Floating-point FFT creates attack surface. "FALCON Down" attack demonstrated key recovery. Not yet fully mitigated in hardware
- **Standard not finalized**: FIPS 206 is still in draft. Bitcoin cannot adopt a non-finalized standard
- **No Level 3**: Only Level 1 and Level 5 available. If Bitcoin wants Level 3 security, FN-DSA cannot provide it
- **Key generation cost**: ~5.7 ms for FN-DSA-512 is slower than ML-DSA, though acceptable
- **Still 9-10x larger than classical signatures**: 9.25x vs ECDSA DER, 10.4x vs Schnorr (Taproot). Even the "compact" signatures would reduce block throughput by ~6-7x

**Key concern:** The tension between FN-DSA's size advantage and its implementation complexity. For Bitcoin -- where correctness is existential and code runs on hardware wallets with physical attack surfaces -- the side-channel vulnerabilities in floating-point Gaussian sampling are a significant risk. A flawed implementation could lose funds.

## Why FALCON Is Often Called "The Bitcoin Candidate"

Several factors make FN-DSA the most discussed PQ option for Bitcoin:

1. **Block space is Bitcoin's scarcest resource**. FN-DSA's 666-byte signatures minimize the throughput impact
2. **Algorand chose FALCON** for their PQ upgrade, providing a real-world blockchain implementation reference
3. **Combined key+sig at 1,563 B** keeps simple transactions under 2 KB
4. **Verification is fast enough** to not bottleneck IBD or block propagation

However, the Bitcoin community's emphasis on implementation simplicity and auditability (Bitcoin Core's conservative review process) works against FN-DSA's complexity.

## Comparison with ML-DSA

| Factor | FN-DSA-512 | ML-DSA-44 | Winner for Bitcoin |
|--------|------------|-----------|-------------------|
| Signature size | 666 B | 2,420 B | FN-DSA (3.6x smaller) |
| Public key size | 897 B | 1,312 B | FN-DSA (1.5x smaller) |
| Total overhead | 1,563 B | 3,732 B | FN-DSA (2.4x smaller) |
| Verification speed | <0.1 ms | Very fast | Tie |
| Implementation ease | Hard | Moderate | ML-DSA |
| Side-channel resistance | Difficult | Straightforward | ML-DSA |
| Standard maturity | Draft | Finalized | ML-DSA |
| Security level options | 1, 5 | 2, 3, 5 | ML-DSA (more flexible) |

## Links
- FALCON project: https://falcon-sign.info/
- NIST FIPS 206 presentation: https://csrc.nist.gov/presentations/2025/fips-206-fn-dsa-falcon
- Rust implementation (by FALCON co-creator Thomas Pornin): https://github.com/pornin/rust-fn-dsa
- FALCON Down attack paper: https://eprint.iacr.org/2021/772
- Algorand FALCON integration: https://algorand.co/blog/technical-brief-quantum-resistant-transactions-on-algorand-with-falcon-signatures

## Sources
- FALCON official site: https://falcon-sign.info/
- FIPS 206 status update (NIST 2025): https://csrc.nist.gov/csrc/media/presentations/2025/fips-206-fn-dsa-(falcon)/images-media/fips_206-perlner_2.1.pdf
- DigiCert FN-DSA overview: https://www.digicert.com/blog/quantum-ready-fndsa-nears-draft-approval-from-nist
- FALCON Down (side-channel attack): https://eprint.iacr.org/2021/772
- Masking FALCON's floating-point in hardware: https://tches.iacr.org/index.php/TCHES/article/view/11800
- Constant-time Gaussian sampling research: https://tprest.github.io/pdf/pub/simple-fast-gaussian.pdf
- Blockchain PQ impact analysis: https://arxiv.org/abs/2510.09271
- PQ signatures performance analysis in blockchain: https://arxiv.org/abs/2601.17785
