# Gustavo Banegas

**Last updated:** 2026-02-28

**Role/Affiliation:** Researcher at Inria Saclay & LIX, Ecole Polytechnique (formerly Qualcomm France)
**Background:** Post-quantum cryptography researcher who completed his PhD at Eindhoven University of Technology under Tanja Lange and Daniel J. Bernstein. His doctoral work focused on constructive and destructive approaches to post-quantum cryptography. Previously a post-doc at INRIA (GRACE Team) and Chalmers University of Technology. Was an ECRYPT-NET fellow funded by the EU's Horizon 2020 program. Expertise spans isogeny-based, code-based, lattice-based, and hash-based cryptography, as well as quantum cryptanalysis.
**Website:** https://www.cryptme.in/
**Google Scholar:** https://scholar.google.com/citations?user=0AIDhMwAAAAJ
**IACR:** https://iacr.org/cryptodb/data/author.php?authorkey=11643

## Position on Bitcoin Quantum Threat
**Urgency level:** High (implied by research focus)
**Summary:** Banegas's research directly targets the cryptographic primitives underlying Bitcoin. His work on quantum cryptanalysis of elliptic curve discrete logarithm problems (ECDLP) and optimization of quantum circuits for binary elliptic curves provides concrete attack estimates. While not primarily a Bitcoin researcher, his cryptanalytic work directly informs the threat assessment against secp256k1.

## Key Writings & Talks
- [PhD thesis] "Selected constructive and destructive approaches to post-quantum cryptography" — Eindhoven University of Technology — Comprehensive study of PQC attack and defense strategies
- [Research] Analysis and optimization of quantum circuits for computing discrete logarithms on binary elliptic curves — Direct relevance to Bitcoin's secp256k1
- [2025] "Brace for impact: ECDLP challenges for quantum cryptanalysis" — https://arxiv.org/pdf/2508.14011 — Co-authored; introduces difficulty-graded ECDLP challenge ladder based on Bitcoin's secp256k1 curve
- [Research] Compressed verification for post-quantum signatures with long-term public keys — Practical PQC implementation work
- [Research] Disorientation attacks on CSIDH — Fault-injection attacks against isogeny-based schemes

## Notable Quotes
No direct public quotes on Bitcoin quantum threat found. His research speaks through its findings rather than public commentary.

## Key Research Contributions
- Quantum circuit optimization for ECDLP on elliptic curves (directly relevant to breaking secp256k1)
- ECDLP challenge ladder spanning 6-bit to full 256-bit secp256k1 — provides a benchmarking framework for tracking quantum progress
- Under aggressive assumptions, projects "a few x 10^4" physical qubits might suffice to crack secp256k1 (significantly lower than Webber's estimates)
- Post-quantum signature implementations for embedded/IoT devices

## Engagement with BIP-360
No direct engagement with BIP-360 found. Banegas's work is on the attack side — providing the estimates and benchmarks that justify the urgency of proposals like BIP-360. His ECDLP challenge ladder specifically uses Bitcoin's secp256k1 curve, making the research directly actionable for Bitcoin's threat assessment.

## Sources
- https://www.cryptme.in/
- https://arxiv.org/pdf/2508.14011
- https://scholar.google.com/citations?user=0AIDhMwAAAAJ
- https://research.tue.nl/en/publications/selected-constructive-and-destructive-approaches-to-post-quantum-
