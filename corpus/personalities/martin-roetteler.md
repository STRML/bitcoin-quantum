# Martin Roetteler

**Last updated:** 2026-02-28

**Role/Affiliation:** Principal Researcher, Microsoft Research (Quantum Architectures and Computation)
**Background:** Quantum computing researcher at Microsoft specializing in quantum algorithms for cryptography. Lead author of the seminal 2017 paper providing precise quantum resource estimates for breaking elliptic curve cryptography using Shor's algorithm. His work provides the foundational resource estimates that inform Bitcoin quantum threat timelines.
**Microsoft Research:** https://www.microsoft.com/en-us/research/people/martinro/
**GitHub (project):** https://github.com/microsoft/QuantumEllipticCurves

## Position on Bitcoin Quantum Threat
**Urgency level:** Medium (technical researcher, not activist)
**Summary:** Roetteler's research provides precise, quantitative estimates for the quantum resources needed to break elliptic curve cryptography. While not a Bitcoin-specific researcher, his work is among the most-cited in Bitcoin quantum threat discussions. His estimates are more optimistic (from the attacker's perspective) than some others, suggesting fewer qubits needed than initially feared.

## Key Writings & Talks
- [2017] "Quantum resource estimates for computing elliptic curve discrete logarithms" — https://eprint.iacr.org/2017/598.pdf — ASIACRYPT 2017; foundational paper on quantum ECDLP attacks (with Naehrig, Svore, Lauter)
- [2020] "Improved quantum circuits for elliptic curve discrete logarithms" — PQCrypto 2020; reduced quantum circuit requirements for Shor's algorithm on ECC
- [Ongoing] Microsoft QuantumEllipticCurves project — https://github.com/microsoft/QuantumEllipticCurves — Q# implementations of quantum circuits for elliptic curve arithmetic

## Notable Quotes
No direct public quotes on Bitcoin specifically found. His research provides the numbers that others quote.

## Key Research Findings
- Elliptic curve discrete logarithms on an n-bit prime field can be computed with at most **9n + 2ceil(log2(n)) + 10 qubits**
- For a 256-bit curve (like secp256k1), this translates to approximately **2,330 logical qubits**
- The quantum circuit requires at most **448 n^3 log2(n) + 4090 n^3 Toffoli gates**
- These are *logical* qubit counts; physical qubit requirements depend on error correction overhead (typically 1000x-10000x multiplier)
- Later improved circuits (2020) further reduced the quantum resource requirements

## Engagement with BIP-360
No direct engagement with BIP-360. Roetteler's work is foundational academic research that quantifies the threat. His qubit estimates are frequently cited in discussions about how soon quantum computers could threaten Bitcoin, making his research a key input to the urgency debate around proposals like BIP-360.

## Sources
- https://eprint.iacr.org/2017/598.pdf
- https://www.microsoft.com/en-us/research/publication/quantum-resource-estimates-computing-elliptic-curve-discrete-logarithms/
- https://github.com/microsoft/QuantumEllipticCurves
- https://arxiv.org/abs/1706.06752
