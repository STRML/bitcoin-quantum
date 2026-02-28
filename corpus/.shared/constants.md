# Bitcoin Quantum Threat: Canonical Constants

**Last updated:** 2026-02-28
**Source:** Merged from corpus research tasks

---

## Qubit Requirements to Break Bitcoin secp256k1

### Logical qubits (Roetteler 2017 formula)

- **Value:** ~2,330 logical qubits for 256-bit ECC (secp256k1)
- **Source 1:** corpus/threat-model/papers/roetteler-2017.md
- **Source 2:** corpus/threat-model/ecdsa-vulnerability.md
- **Source 3:** corpus/timeline/qubit-estimates.md
- **Confidence shelf-life:** 2 years (academic paper)
- **Notes:** Formula: 9n + 2*ceil(log2(n)) + 10 for n-bit prime field curves. For n=256: 9(256) + 2*ceil(log2(256)) + 10 = 2,304 + 16 + 10 = 2,330.

### Logical qubits by curve (Roetteler 2017)

- P-192: ~1,769 logical qubits
- P-224: ~2,042 logical qubits
- P-256 / secp256k1: ~2,330 logical qubits
- P-384: ~3,484 logical qubits

### Physical qubits (Webber 2022, surface code error correction)

- **1-hour attack window:** ~317 million physical qubits
- **1-day (24-hour) attack window:** ~13 million physical qubits
- **Source:** corpus/threat-model/papers/webber-2022.md
- **Confidence shelf-life:** 2 years (hardware-dependent; improves with error correction advances)
- **Notes:** Assumes surface code error correction with 1 microsecond code cycle time, 10 microsecond reaction time, 10^-3 physical gate error rate. ~317M figure is the most commonly cited in popular press.

### Physical qubits (optimistic LDPC codes estimate)

- **Value:** ~1-3 million physical qubits (no time constraint)
- **Source:** corpus/timeline/qubit-estimates.md
- **Confidence shelf-life:** 1 year (frontier research, not yet demonstrated at scale)
- **Notes:** Derived from IBM LDPC research showing ~10x overhead reduction vs surface codes. Applies only to long-exposure attacks with no time constraint.

### Banegas et al. (2021) — binary curves, for context

- **Value:** 7n + floor(log2(n)) + 9 logical qubits for GF(2^n) curves
- **For n=256 binary curve:** ~1,801 logical qubits
- **Source:** corpus/threat-model/papers/banegas-2021.md
- **Notes:** NOT directly applicable to Bitcoin. Bitcoin uses secp256k1, a prime field curve. Banegas covers binary field curves, which are not used in Bitcoin. Fewer qubits than prime field because binary field arithmetic is more efficient.

---

## Current Quantum Hardware State (2025-2026)

- **Google Willow chip:** 105 superconducting qubits (December 2024)
- **IBM Heron r3:** 156 superconducting qubits (2025)
- **Quantinuum H2-1:** 56 trapped-ion qubits, 99.9% two-qubit fidelity (2025)
- **China Zuchongzhi 3.2:** 107 qubits (2025)
- **Microsoft Majorana 1:** 8 topological qubits (February 2025)
- **Source:** corpus/timeline/roadmaps.md
- **Confidence shelf-life:** 6 months (hardware progress is rapid)
- **Notes:** Best physical qubit count is ~156. Gap to Bitcoin attack is ~100,000x-2,000,000x in physical qubits.

### Gap analysis

| Metric | Current Best (2025) | Needed for Attack | Gap |
|--------|-------------------|-------------------|-----|
| Physical qubits | ~156 (IBM Heron r3) | 13M-317M | ~100,000x-2,000,000x |
| Logical qubits demonstrated | ~12 (small demos) | ~2,330 | ~200x |

---

## Bitcoin at Quantum Risk

### P2PK (permanently exposed public key)

- **Value:** ~1.7-1.9 million BTC
- **Source 1:** corpus/threat-model/address-exposure.md (Project Eleven: ~1.7M; CryptoQuant: ~1.9M)
- **Source 2:** corpus/threat-model/ecdsa-vulnerability.md (~2M BTC in P2PK outputs)
- **Confidence shelf-life:** 6 months (on-chain data changes slowly)
- **Notes:** Includes an estimated ~1.1 million BTC attributed to Satoshi Nakamoto. These coins have never moved. Attack requires no time pressure — public key permanently on-chain.

### Satoshi's estimated P2PK holdings

- **Value:** ~1.1 million BTC
- **Source:** corpus/threat-model/address-exposure.md
- **Confidence shelf-life:** Stable (coins unmoved since 2009-2010)
- **Notes:** Widely presumed dormant or lost. Cannot be migrated without revealing Satoshi's identity. A theft would be historically unprecedented and market-disrupting.

### Reused P2PKH addresses (exposed public keys)

- **Value:** ~4.9 million BTC
- **Source:** corpus/threat-model/address-exposure.md (CoinShares 2025)
- **Confidence shelf-life:** 6 months

### Total permanently exposed (quantum-vulnerable at any time)

- **Broad estimate:** ~6.8-6.9 million BTC (~34% of supply)
- **Source:** corpus/threat-model/address-exposure.md (CryptoQuant CEO Ki Young Ju, Feb 2026)
- **Narrower estimate (P2PK only):** ~1.7 million BTC (Project Eleven 2025)
- **Source 2:** corpus/threat-model/ecdsa-vulnerability.md (~4-4.5 million BTC permanently exposed, ~25% of supply)
- **Confidence shelf-life:** 6 months
- **Notes:** The wide range (~1.7M vs ~6.8M) reflects methodology differences — some sources count only P2PK, others include all reused addresses across all address types.

### Total supply reference

- **Value:** ~19.8 million BTC
- **Source:** corpus/threat-model/address-exposure.md

---

## Signature Sizes: ECDSA vs Post-Quantum

### Baseline: ECDSA (secp256k1, current Bitcoin)

- **DER-encoded signature:** 71-72 bytes (variable; max 73 bytes including sighash type)
- **Schnorr signature (Taproot):** 64 bytes (fixed)
- **Compressed public key:** 33 bytes
- **Source:** corpus/nist-pqc/falcon.md, corpus/nist-pqc/dilithium.md

### FALCON / FN-DSA (NIST FIPS 206, draft)

| Parameter Set | NIST Level | Public Key | Signature |
|--------------|------------|------------|-----------|
| FN-DSA-512 (logn=9) | 1 (128-bit) | 897 B | 666 B |
| FN-DSA-1024 (logn=10) | 5 (256-bit) | 1,793 B | 1,280 B |

- **Source:** corpus/nist-pqc/falcon.md
- **Confidence shelf-life:** 2 years (FIPS 206 still draft as of 2026)
- **Notes:** FN-DSA-512 signature (666 B) is ~9x larger than ECDSA DER (72 B). Combined pubkey+sig overhead at Level 1: 1,563 B, vs ~105 B for ECDSA. Most compact PQ signature option. Standard not yet finalized.

### ML-DSA / Dilithium (NIST FIPS 204, finalized August 2024)

| Parameter Set | NIST Level | Public Key | Signature |
|--------------|------------|------------|-----------|
| ML-DSA-44 | 2 (128-bit) | 1,312 B | 2,420 B |
| ML-DSA-65 | 3 (192-bit) | 1,952 B | 3,309 B |
| ML-DSA-87 | 5 (256-bit) | 2,592 B | 4,627 B |

- **Source:** corpus/nist-pqc/dilithium.md
- **Confidence shelf-life:** 3 years (finalized standard)
- **Notes:** ML-DSA-44 signature (2,420 B) is ~34x larger than ECDSA DER (72 B). Simple 1-in-2-out transaction grows from ~225 B to ~3,852 B — ~15x throughput reduction. FIPS 204 is the finalized standard; ready for adoption today.

### SLH-DSA / SPHINCS+ (NIST FIPS 205, finalized August 2024)

| Parameter Set | NIST Level | Public Key | Signature |
|--------------|------------|------------|-----------|
| SLH-DSA-SHA2-128s | 1 | 32 B | 7,856 B |
| SLH-DSA-SHA2-128f | 1 | 32 B | 17,088 B |
| SLH-DSA-SHA2-192s | 3 | 48 B | 16,224 B |
| SLH-DSA-SHA2-256s | 5 | 64 B | 29,792 B |

- **Source:** corpus/nist-pqc/sphincs-plus.md
- **Confidence shelf-life:** 3 years (finalized standard)
- **Notes:** Smallest option (SLH-DSA-SHA2-128s) at 7,856 B signature is ~109x larger than ECDSA. Public keys are tiny (32 B) — comparable to ECDSA. Security relies only on hash functions (SHA-256 or SHAKE). Most conservative option; impractical as primary scheme due to signature size.

### Size comparison summary (Level 1, 128-bit security)

| Scheme | Signature | Public Key | Combined | vs ECDSA (sig) |
|--------|-----------|------------|----------|----------------|
| ECDSA secp256k1 (DER) | 72 B | 33 B | 105 B | 1x |
| Schnorr (Taproot) | 64 B | 32 B | 96 B | 0.9x |
| FN-DSA-512 (FALCON) | 666 B | 897 B | 1,563 B | ~9x |
| ML-DSA-44 (Dilithium) | 2,420 B | 1,312 B | 3,732 B | ~34x |
| SLH-DSA-SHA2-128s | 7,856 B | 32 B | 7,888 B | ~109x |
| SLH-DSA-SHA2-128f | 17,088 B | 32 B | 17,120 B | ~237x |

---

## Timeline Estimates

### Roadmap-based projections (corpus/timeline/roadmaps.md)

| Milestone | Optimistic | Moderate | Conservative |
|-----------|-----------|----------|-------------|
| 1,000 physical qubits | 2026-2027 | 2027-2028 | 2028-2030 |
| 10,000 physical qubits | 2028-2029 | 2030-2032 | 2033-2035 |
| 100,000 physical qubits | 2030-2032 | 2033-2037 | 2038-2045 |
| 1,000,000 physical qubits | 2032-2035 | 2037-2042 | 2045-2055+ |
| 13M+ qubits (Bitcoin threat) | 2035-2040 | 2042-2050 | 2055+ / never |

- **Source:** corpus/timeline/roadmaps.md
- **Confidence shelf-life:** 1 year (roadmaps change frequently)
- **Notes:** These assume continued exponential progress. Moore's Law-like scaling has not been established for quantum computing. Optimistic scenario requires breakthrough in error correction (LDPC or topological qubits at scale).

### Long-exposure vs mempool attack windows

- **Long-exposure attack** (P2PK / reused addresses, unlimited time): potentially within 10-15 years under moderate scenario
- **Mempool interception attack** (~10-minute window, ~317M physical qubits): estimated 20-30+ years, likely after long-exposure attacks by a decade or more
- **Source:** corpus/threat-model/address-exposure.md

---

## Toffoli Gate Requirements (Roetteler 2017)

- **Formula:** at most 448n^3 * log2(n) + 4090n^3 Toffoli gates for n-bit prime field
- **For n=256 (secp256k1):** approximately 1.26 x 10^11 Toffoli gates
- **Source:** corpus/threat-model/papers/roetteler-2017.md
- **Notes:** Gate count is for the logical circuit only; physical gate count is multiplied by error correction overhead.
