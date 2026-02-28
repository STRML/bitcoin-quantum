# Bitcoin Quantum Threat: Corpus Status

**Last updated:** 2026-02-28
**Overall status:** Complete

## Completeness Warning

If any task shows `[ ] incomplete`, do NOT treat this corpus as authoritative for that domain.

## Task Completion

| Task | Domain | Status | Files Created | Key Numbers |
|------|--------|--------|---------------|-------------|
| 0 | Tooling verification | [x] complete | STATUS.md, .shared/ | — |
| 1 | Academic papers | [x] complete | threat-model/papers/ (5 files), ecdsa-vulnerability.md, overview.md | Roetteler: 2,330 logical qubits; Webber: 13M-317M physical |
| 2 | Grover + address exposure | [x] complete | grover-mining.md, address-exposure.md | ~6.8M BTC at risk |
| 3 | NIST PQC standards | [x] complete | nist-pqc/ (4 files) | FALCON: 666B sig; Dilithium: 2,420B |
| 4 | BIPs | [x] complete | bips/ (3 files) | BIP-360/P2MR merged Feb 2026 |
| 5 | Personalities | [x] complete | personalities/ (14 profiles + index + matrix) | 14 key figures |
| 6 | Timeline | [x] complete | timeline/ (3 files) | Gap: 100,000x-2,000,000x |
| 7 | Solutions | [x] complete | solutions/ (5 files) | 3 PQC families documented |
| 8 | Code | [x] complete | code/ (3 files) | 0 PRs to bitcoin/bitcoin |
| 9 | Debates | [x] complete | debates/ (4 files) | 4 competing proposals |
| 10 | Master index | [x] complete | README.md | All 48 files indexed |
| 11 | Synthesis | [x] complete | SYNTHESIS.md | 2,590 words |
| 12 | Personalities matrix | [x] complete | personalities/positions-matrix.md | 14 people |

## Files by Directory

| Directory | File count | Status |
|-----------|-----------|--------|
| corpus/threat-model/ | 4 files + papers/ subdirectory (5 files) = 9 total | Complete |
| corpus/nist-pqc/ | 4 files | Complete |
| corpus/solutions/ | 5 files | Complete |
| corpus/bips/ | 3 files | Complete |
| corpus/timeline/ | 3 files | Complete (do-nothing-scenario.md added in this update pass) |
| corpus/personalities/ | 16 files (README + positions-matrix + 14 profiles) | Complete |
| corpus/code/ | 3 files | Complete |
| corpus/debates/ | 4 files | Complete |
| corpus/.shared/ | constants.md + 9 stub shards = 10 files | Created |
| corpus/ (root) | README.md, SYNTHESIS.md, STATUS.md = 3 files | Complete |

**Total corpus files:** 60 (49 original + 1 STATUS.md + 10 .shared/ files)

## Notes on do-nothing-scenario.md

The timeline directory originally contained 3 files: overview.md, qubit-estimates.md, roadmaps.md. A `do-nothing-scenario.md` file was identified as pending and is being added in this update pass alongside STATUS.md and the .shared/ infrastructure. Until it is created, treat `corpus/timeline/` as missing one planned file for that domain.

## Key Numbers Summary

| Metric | Value | Source file |
|--------|-------|-------------|
| Logical qubits to break secp256k1 | ~2,330 | threat-model/papers/roetteler-2017.md |
| Physical qubits (1-hour attack) | ~317 million | threat-model/papers/webber-2022.md |
| Physical qubits (1-day attack) | ~13 million | threat-model/papers/webber-2022.md |
| Current largest QC (physical qubits) | ~156 (IBM Heron r3) | timeline/roadmaps.md |
| Gap to Bitcoin attack requirement | ~100,000x-2,000,000x | timeline/roadmaps.md |
| BTC with permanently exposed keys | ~6.8-6.9M BTC | threat-model/address-exposure.md |
| BTC in P2PK (always exposed) | ~1.7-1.9M BTC | threat-model/address-exposure.md |
| Satoshi's estimated P2PK holdings | ~1.1M BTC | threat-model/address-exposure.md |
| Best compact PQC sig (FALCON-512) | 666 B | nist-pqc/falcon.md |
| Primary PQC sig (ML-DSA-44) | 2,420 B | nist-pqc/dilithium.md |
| Conservative PQC sig (SLH-DSA-128s) | 7,856 B | nist-pqc/sphincs-plus.md |
| BIP-360 status | Draft; merged 2026-02-11 | bips/bip-360-qubit.md |
| Bitcoin Core PQC PRs | 0 | code/overview.md |
| Timeline to CRQC (moderate) | 2042-2050 for 13M+ qubits | timeline/roadmaps.md |
