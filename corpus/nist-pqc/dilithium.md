# ML-DSA (CRYSTALS-Dilithium) / FIPS 204

**Last updated:** 2026-02-28
**Confidence shelf-life:** Stable (NIST FIPS standard)

**Type:** Lattice-based (Module Learning With Errors)
**NIST status:** FIPS 204, finalized August 13, 2024
**Security basis:** Hardness of the Module Learning With Errors (Module-LWE) problem

## Overview

ML-DSA (Module-Lattice-Based Digital Signature Algorithm) is NIST's primary post-quantum digital signature standard. Originally developed as CRYSTALS-Dilithium, it was renamed ML-DSA upon standardization. It is based on the Fiat-Shamir with Aborts framework over module lattices, using the Module-LWE and Module-SIS (Short Integer Solution) problems for security.

ML-DSA is considered the "default" PQ signature scheme by NIST -- recommended for most applications. It offers a good balance of security, performance, and implementation simplicity.

## Parameter Sets

| Parameter Set | NIST Level | Public Key | Private Key | Signature |
|--------------|------------|------------|-------------|-----------|
| ML-DSA-44 | 2 (128-bit) | 1,312 B | 2,560 B | 2,420 B |
| ML-DSA-65 | 3 (192-bit) | 1,952 B | 4,032 B | 3,309 B |
| ML-DSA-87 | 5 (256-bit) | 2,592 B | 4,866 B | 4,627 B |

## Sizes vs ECDSA and Schnorr

| Metric | ECDSA DER | Schnorr (Taproot) | ML-DSA-44 | ML-DSA-65 | ML-DSA-87 |
|--------|-----------|-------------------|-----------|-----------|-----------|
| Public key | 33 bytes | 32 bytes | 1,312 bytes | 1,952 bytes | 2,592 bytes |
| Signature | 71-72 bytes | 64 bytes | 2,420 bytes | 3,309 bytes | 4,627 bytes |
| vs ECDSA | 1x | 0.89x | 33.6x larger | 45.9x larger | 64.3x larger |
| vs Schnorr | 1.13x | 1x | 37.8x larger | 51.7x larger | 72.3x larger |
| Key generation | ~fast | ~fast | ~fast | ~fast | ~fast |
| Signing | ~fast | ~fast | ~fast (~75 us) | ~fast | ~fast (~75 us) |
| Verification | ~fast | ~fast | Very fast (potentially 20x faster than ECDSA) | Very fast | Very fast |

## Performance Benchmarks

Performance data from liboqs / reference implementations on modern x86_64 CPUs:

- **Key generation**: Fast for all parameter sets. Comparable to ECDSA.
- **Signing**: Uses rejection sampling (Fiat-Shamir with Aborts). On average, a few iterations are needed. ML-DSA-44 signing takes approximately 108 microseconds per operation. ML-DSA-87 approximately 75 microseconds (with AVX2 optimizations).
- **Verification**: Extremely fast -- involves only matrix-vector multiplication and hashing. Benchmarks show verification can be ~20x faster than ECDSA P-256 verification.

Key takeaway: ML-DSA is one of the fastest PQ signature schemes. Verification speed is a major advantage for Bitcoin nodes processing blocks.

## Properties

- **Stateless?:** Yes -- critical for Bitcoin wallets. No state tracking needed between signatures.
- **Security level:** NIST Level 2 (ML-DSA-44), Level 3 (ML-DSA-65), Level 5 (ML-DSA-87)
- **Security assumption:** Module-LWE / Module-SIS hardness. These are well-studied lattice problems with decades of cryptanalysis, but they are not information-theoretically secure -- a novel algorithmic breakthrough could weaken them.
- **Deterministic signatures:** Yes (by default). Avoids nonce-reuse vulnerabilities that plague ECDSA.
- **Constant-time implementation:** Straightforward. Unlike FN-DSA, no floating-point arithmetic is needed, making side-channel resistant implementations simpler.

## How It Works (Simplified)

1. **Key generation**: Sample secret vectors `s1`, `s2` from a small distribution. Compute `t = A * s1 + s2` where `A` is a public matrix derived from a seed. Public key is `(seed, t)`.
2. **Signing**: Hash the message, sample a masking vector `y`, compute `w = A * y`, derive a challenge `c`, compute `z = y + c * s1`. If `z` or the hint would reveal the secret, reject and retry (this is the "abort" step).
3. **Verification**: Check that `A * z - c * t` matches the hint, and that the challenge is consistent.

## Bitcoin Fit Analysis

**Score: 6/10**

Pros:
- **Stateless**: Safe for HD wallets, hardware wallets, backup/restore
- **Fast verification**: Potentially the fastest PQ scheme for node validation. Critical for IBD and block propagation
- **Simple implementation**: No floating-point arithmetic. Easier to audit and implement in constrained environments
- **Deterministic**: Eliminates nonce-reuse risk (a real concern with hardware wallet ECDSA)
- **Well-studied**: Module-LWE is one of the most analyzed lattice problems
- **Finalized standard**: FIPS 204 is published and ready for adoption

Cons:
- **Large signatures**: 2,420 bytes at Level 2 -- 33.6x ECDSA DER (71-72 B) and 37.8x Schnorr/Taproot (64 B). This is the dominant concern for Bitcoin
- **Block space cost**: A simple 1-in-2-out transaction would grow from ~225 B to ~3,852 B, reducing max block throughput by ~15x
- **Public key size**: 1,312 bytes at Level 2 (40x ECDSA). Impacts UTXO set size if keys are stored
- **Lattice assumption**: If Module-LWE breaks (e.g., via a new algebraic attack), all ML-DSA signatures become forgeable. This is a single-assumption risk
- **No aggregation**: ML-DSA signatures cannot be aggregated like Schnorr signatures. Each input needs its own full signature

**Key concern:** The 2,420-byte signatures would severely constrain Bitcoin block capacity. With typical multi-input transactions, a single transaction could consume tens of kilobytes. Without signature aggregation or block size increases, throughput drops dramatically.

## Comparison with FN-DSA (FALCON)

| Aspect | ML-DSA-44 | FN-DSA-512 |
|--------|-----------|------------|
| Signature size | 2,420 B | 666 B |
| Public key size | 1,312 B | 897 B |
| Combined overhead | 3,732 B | 1,563 B |
| Verification speed | Very fast | Very fast |
| Implementation difficulty | Moderate | High |
| Standard status | Finalized (FIPS 204) | Draft pending (FIPS 206) |
| Side-channel resistance | Easier | Harder (floating-point FFT) |

For Bitcoin, FN-DSA wins on size (which matters most), but ML-DSA wins on implementation safety and standard maturity.

## Links
- Official spec: https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf
- NIST page: https://csrc.nist.gov/pubs/fips/204/final
- Reference implementation: https://github.com/pq-crystals/dilithium
- liboqs integration: https://openquantumsafe.org/liboqs/algorithms/sig/ml-dsa.html

## Sources
- FIPS 204 specification: https://nvlpubs.nist.gov/nistpubs/fips/nist.fips.204.pdf
- liboqs ML-DSA page: https://openquantumsafe.org/liboqs/algorithms/sig/ml-dsa.html
- Benchmark comparison vs ECDSA: https://medium.com/@moeghifar/post-quantum-digital-signatures-the-benchmark-of-ml-dsa-against-ecdsa-and-eddsa-d4406a5918d9
- Blockchain PQ impact study: https://arxiv.org/abs/2510.09271
- Hacken Web3 analysis: https://hacken.io/insights/ml-dsa-crystals-dilithium/
- ML-DSA for Bitcoin analysis: https://cic.iacr.org/p/2/3/3
