# Bitcoin & Quantum Computing: Research Corpus

**Browse online → [strml.github.io/bitcoin-quantum](https://strml.github.io/bitcoin-quantum/)**

A comprehensive research corpus on the quantum computing threat to Bitcoin: academic papers, NIST PQC standards, active proposals (BIP-360), key personalities, code survey, and the ongoing governance debate.

## What's inside

| Domain | Files |
|--------|-------|
| Threat model (Shor's vs Grover's, address exposure, papers) | 9 |
| NIST PQC standards (ML-DSA, FN-DSA, SLH-DSA) | 4 |
| Solutions (lattice, hash-based, hybrid, migration) | 5 |
| BIPs (BIP-360/P2MR, QRAMP, QSAVE, others) | 3 |
| Timeline (hardware roadmaps, qubit estimates, do-nothing scenario) | 4 |
| Personalities (14 profiles + positions matrix) | 16 |
| Code (reference implementations, forks, experiments) | 3 |
| Debates (mailing list, social media, skeptics) | 4 |
| **Total** | **48 files** |

## Key numbers

- **2,330 logical qubits** needed to break secp256k1 (Roetteler 2017)
- **13M–317M physical qubits** required (Webber 2022) — current best: ~156
- **~6.5M BTC** (~33% of supply) has permanently exposed public keys
- **BIP-360** merged into bitcoin/bips as Draft on 2026-02-11
- **0 PRs** to bitcoin/bitcoin implementing post-quantum cryptography

## Structure

```
corpus/
├── EXECUTIVE-BRIEF.md   ← start here (3-minute read)
├── SYNTHESIS.md         ← full 2,500-word analysis
├── README.md            ← full index with reading order
├── threat-model/
├── nist-pqc/
├── solutions/
├── bips/
├── timeline/
├── personalities/
├── code/
└── debates/
```

## Browsing

Open `index.html` locally or visit the [live site](https://strml.github.io/bitcoin-quantum/). The browser is fully self-contained — no server required.
