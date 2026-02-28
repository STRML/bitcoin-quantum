# Bitcoin Quantum Threat: Research Corpus

**Last updated:** 2026-02-28
**Corpus status:** Complete — 9 research domains covered

## ⚠️ Completeness & Currency Check
Before citing this corpus, verify:
- All tasks are marked `[x] complete` in [STATUS.md](STATUS.md)
- Check `**Confidence shelf-life:**` fields in specific files — hardware roadmaps go stale in 6 months, BIP status in 3 months

## Quick Reference

**The threat in one paragraph:** Shor's algorithm running on a sufficiently powerful quantum computer can derive Bitcoin private keys from exposed public keys, completely breaking ECDSA (secp256k1). This requires approximately 2,330 logical qubits, which translates to 13 million-317 million physical qubits with current error correction overhead (Webber et al. 2022). Today's largest quantum computers have 100-1,200 qubits — a gap of 100,000x to 2,000,000x. Most researchers estimate cryptographically relevant quantum computers (CRQCs) are 10-20 years away. Approximately 6-7 million BTC (~33% of supply) currently sit in addresses with exposed public keys and would be vulnerable with no time constraint.

**Most urgent concern:** P2PK addresses with permanently exposed public keys, including Satoshi Nakamoto's estimated 1.1 million BTC. These have unlimited attack windows and no migration consensus exists — moving them requires either the original keys (possibly lost) or a controversial forced burn/freeze.

**Leading solution:** BIP-360 proposes P2MR (Pay-to-Merkle-Root), a new SegWit v2 output type that removes Taproot's quantum-vulnerable key path spend. Future follow-up BIPs will add PQC signature opcodes. FN-DSA/FALCON-512 offers the most compact post-quantum signatures at 666 bytes (vs. ECDSA's 71 bytes, a 9x increase). ML-DSA/Dilithium is safer to implement and already NIST-standardized (FIPS 204). SLH-DSA/SPHINCS+ is the most conservative (hash-only security) but at 7,856 bytes is impractical without block space changes.

**Current timeline estimate:** 10-20 years to a cryptographically relevant quantum computer. Current hardware is 100,000x-2,000,000x short of requirements. IBM targets fault-tolerant QC by 2029; IonQ targets 2M physical qubits by 2030 — but neither milestone alone is sufficient.

**State of proposals:** BIP-360 (P2MR) was merged into the bitcoin/bips repository as a Draft on 2026-02-11. No PQC signature opcodes exist in Bitcoin Core. No activation mechanism has been proposed. Community consensus on migration strategy is far from achieved. Estimated 2-4 years minimum to activation even under urgency.

## Corpus Index

### Threat Model (`threat-model/`)
- [overview.md](threat-model/overview.md) — Plain-English threat explanation: Shor's vs. Grover's, who is at risk, key numbers
- [ecdsa-vulnerability.md](threat-model/ecdsa-vulnerability.md) — How Shor's algorithm breaks secp256k1 ECDSA
- [grover-mining.md](threat-model/grover-mining.md) — Mining/SHA-256 threat assessment (minor, self-correcting via difficulty adjustment)
- [address-exposure.md](threat-model/address-exposure.md) — P2PK/P2PKH/P2SH/P2WPKH/P2WSH/P2TR risk tiers and BTC exposure estimates
- **papers/** — Academic paper summaries:
  - [webber-2022.md](threat-model/papers/webber-2022.md) — Physical qubit estimates: 13M (24h) to 317M (1h) for ECDLP
  - [banegas-2021.md](threat-model/papers/banegas-2021.md) — Quantum cryptanalysis of binary elliptic curves
  - [roetteler-2017.md](threat-model/papers/roetteler-2017.md) — Foundational quantum resource estimates: ~2,330 logical qubits for ECDLP
  - [proos-zalka-2003.md](threat-model/papers/proos-zalka-2003.md) — Early Shor's algorithm analysis for elliptic curves
  - [recent-2024-2026.md](threat-model/papers/recent-2024-2026.md) — Recent papers including Pont et al. 2024 (76-day minimum migration)

### NIST PQC Standards (`nist-pqc/`)
- [overview.md](nist-pqc/overview.md) — Competition timeline (2016-2024), all finalized standards, size comparisons vs ECDSA
- [dilithium.md](nist-pqc/dilithium.md) — ML-DSA (FIPS 204): lattice-based, 2,420 B sigs, simplest to implement
- [falcon.md](nist-pqc/falcon.md) — FN-DSA (FIPS 206 draft): lattice-based, 666 B sigs, most compact but complex
- [sphincs-plus.md](nist-pqc/sphincs-plus.md) — SLH-DSA (FIPS 205): hash-based, 7,856 B sigs, most conservative

### Solutions (`solutions/`)
- [overview.md](solutions/overview.md) — Comparative summary of all PQC schemes, recommendation matrix, pragmatic migration path
- [hash-based.md](solutions/hash-based.md) — Lamport, WOTS+, XMSS, SPHINCS+/SLH-DSA deep dive
- [lattice-based.md](solutions/lattice-based.md) — ML-DSA (Dilithium), FN-DSA (FALCON) deep dive
- [hybrid-approaches.md](solutions/hybrid-approaches.md) — Classical + PQC hybrids, Taproot integration, BIP-360 approach
- [migration-strategies.md](solutions/migration-strategies.md) — QRAMP, voluntary vs. mandatory sunset, Satoshi's coins dilemma

### BIPs (`bips/`)
- [overview.md](bips/overview.md) — Table of all 11 quantum-related proposals, relationships, consensus status
- [bip-360-qubit.md](bips/bip-360-qubit.md) — BIP-360 deep dive: P2MR spec, naming evolution, timeline, objections, PR #1670
- [other-proposals.md](bips/other-proposals.md) — QRAMP, BIP-347/OP_CAT, Quantum-Safe Taproot, P2TRH, DASK, commit/reveal, STARKs

### Timeline (`timeline/`)
- [overview.md](timeline/overview.md) — Current hardware vs. requirements, conditional timeline table, expert predictions
- [qubit-estimates.md](timeline/qubit-estimates.md) — Paper-by-paper qubit requirement analysis (logical vs. physical)
- [roadmaps.md](timeline/roadmaps.md) — IBM, Google, IonQ, Microsoft quantum hardware roadmaps

### Personalities (`personalities/`)
- [README.md](personalities/README.md) — Summary table of all profiled figures and their positions
- [positions-matrix.md](personalities/positions-matrix.md) — Cross-reference matrix: who advocates what
- [hunter-beast.md](personalities/hunter-beast.md) — BIP-360 lead author, MARA protocol engineer
- [ethan-heilman.md](personalities/ethan-heilman.md) — BIP-360 and BIP-347 co-author
- [isabel-foxen-duke.md](personalities/isabel-foxen-duke.md) — BIP-360 co-author, technical communications
- [pieter-wuille.md](personalities/pieter-wuille.md) — Key critic: P2MR insufficient without disabling DL opcodes
- [matt-corallo.md](personalities/matt-corallo.md) — Pragmatic two-step roadmap advocate
- [adam-back.md](personalities/adam-back.md) — 20-40 year runway; hash-based signatures preferred
- [peter-todd.md](personalities/peter-todd.md) — Bitcoin Core contributor
- [luke-dashjr.md](personalities/luke-dashjr.md) — Quantum skeptic among Core developers
- [nic-carter.md](personalities/nic-carter.md) — Public alarm-raiser, VC at Castle Island Ventures
- [tim-ruffing.md](personalities/tim-ruffing.md) — Proved Taproot's PQ security as commitment scheme
- [mark-webber.md](personalities/mark-webber.md) — Key qubit requirement estimates (13M-317M physical)
- [martin-roetteler.md](personalities/martin-roetteler.md) — Foundational ECDLP quantum resource estimates
- [gustavo-banegas.md](personalities/gustavo-banegas.md) — Quantum cryptanalysis of secp256k1

### Code (`code/`)
- [overview.md](code/overview.md) — Implementation maturity tiers (foundational libs, Bitcoin-specific, forks)
- [reference-implementations.md](code/reference-implementations.md) — NIST reference code, PQClean, liboqs, fn-dsa, libbitcoinpqc
- [forks-experiments.md](code/forks-experiments.md) — pqc-bitcoin, BTQ Quantum Core, quantum-bitcoin demos

### Debates (`debates/`)
- [overview.md](debates/overview.md) — Major fault lines: urgency, algorithm choice, Satoshi's coins, governance
- [mailing-list.md](debates/mailing-list.md) — bitcoin-dev and Delving Bitcoin discussion threads
- [reddit-twitter.md](debates/reddit-twitter.md) — Public discourse on social media platforms
- [skeptics.md](debates/skeptics.md) — Arguments against urgency and counter-arguments

## Recommended Reading Order

For a newcomer to the Bitcoin quantum debate:

0. **[EXECUTIVE-BRIEF.md](EXECUTIVE-BRIEF.md)** — 3-minute overview — start here
1. **[threat-model/overview.md](threat-model/overview.md)** — Start here: what is the threat?
2. **[timeline/overview.md](timeline/overview.md)** — How far away is it?
3. **[threat-model/address-exposure.md](threat-model/address-exposure.md)** — What is already at risk?
4. **[nist-pqc/overview.md](nist-pqc/overview.md)** — What cryptographic tools are available?
5. **[solutions/overview.md](solutions/overview.md)** — What can be done?
6. **[bips/bip-360-qubit.md](bips/bip-360-qubit.md)** — The leading formal proposal
7. **[debates/overview.md](debates/overview.md)** — Why hasn't it happened yet?

## Key Numbers at a Glance

| Metric | Value |
|--------|-------|
| Logical qubits needed | ~2,330 (Roetteler et al. 2017) |
| Physical qubits needed | 13M-317M (Webber et al. 2022) |
| Current largest QC | ~1,000-1,200 qubits |
| Gap to CRQC | ~100,000x-2,000,000x |
| Timeline estimate | 10-20 years (moderate consensus) |
| BTC with exposed public keys | ~6-7M BTC (~33% of supply) |
| Satoshi's exposed P2PK BTC | ~1.1M BTC |
| Best PQC sig candidate (size) | FN-DSA/FALCON-512: 666 B (vs. ECDSA 71 B) |
| Most conservative PQC sig | SLH-DSA-128s: 7,856 B (hash-only security) |
| Safest to implement PQC sig | ML-DSA-44: 2,420 B (NIST FIPS 204, finalized) |
| BIP-360 status | Draft; merged into bitcoin/bips 2026-02-11 |
| Bitcoin Core PQC PRs | 0 |
| Minimum migration time | 76 days (Pont et al. 2024) |

## File Count

| Directory | Files |
|-----------|-------|
| threat-model/ | 4 + 5 papers = 9 |
| nist-pqc/ | 4 |
| solutions/ | 5 |
| bips/ | 3 |
| timeline/ | 3 |
| personalities/ | 16 (README + matrix + 14 profiles) |
| code/ | 3 |
| debates/ | 4 |
| **Total** | **48 files** (including this README) |
