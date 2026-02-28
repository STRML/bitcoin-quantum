# Quantum Resource Estimates for Computing Elliptic Curve Discrete Logarithms

**Last updated:** 2026-02-28
**Confidence shelf-life:** 2 years

**Authors:** Martin Roetteler, Michael Naehrig, Krysta M. Svore, Kristin Lauter
**Year:** 2017 (submitted June 2017, published ASIACRYPT 2017)
**Source:** [arXiv:1706.06752](https://arxiv.org/abs/1706.06752) | [IACR ePrint 2017/598](https://eprint.iacr.org/2017/598) | [Springer](https://link.springer.com/chapter/10.1007/978-3-319-70697-9_9)
**Key claim:** Breaking a 256-bit elliptic curve requires 2,330 logical qubits and approximately 1.26 x 10^11 Toffoli gates.
**Methodology:** The authors provide detailed quantum circuit constructions for Shor's algorithm applied to the elliptic curve discrete logarithm problem (ECDLP) over prime fields. They simulate Toffoli gate networks for controlled elliptic curve point addition using Microsoft's LIQUi|> quantum simulator, providing exact resource counts for NIST standard curves.
**Bitcoin implications:** For a 256-bit curve (same field size as secp256k1), approximately 2,330 logical qubits are needed. This is the logical qubit count only -- physical qubit overhead from error correction multiplies this by 1,000-3,000x, yielding millions of physical qubits. ECC is an easier quantum target than RSA at equivalent classical security levels.
**Criticisms/rebuttals:** The paper counts only logical qubits and Toffoli gates; it does not account for error correction overhead (physical qubits). Subsequent work by Haner et al. (2020) and others has reduced the logical qubit count. The paper's circuits are not necessarily optimal -- windowed arithmetic and other techniques can reduce gate counts.
**Key figures from paper:**
- General formula: at most 9n + 2*ceil(log2(n)) + 10 qubits for n-bit prime field
- P-192: ~1,769 qubits (formula); P-224: ~2,042 qubits; P-256: ~2,330 qubits; P-384: ~3,484 qubits
- Gate count formula: at most 448n^3 * log2(n) + 4090n^3 Toffoli gates
- For n=256: approximately 1.26 x 10^11 Toffoli gates

## Summary

Roetteler et al. (2017) is the foundational paper for concrete quantum resource estimates targeting elliptic curve cryptography over prime fields -- the type of cryptography used in Bitcoin (secp256k1), TLS, and most modern public-key systems. Published by a team from Microsoft Research, this work provides the first precise, circuit-level qubit and gate counts for breaking specific standardized elliptic curves using Shor's algorithm.

The core technical contribution is a complete quantum circuit design for elliptic curve point addition over prime fields, broken down into modular arithmetic subroutines (addition, multiplication, inversion). Each subroutine is implemented as a reversible Toffoli gate network and simulated classically using Microsoft's LIQUi|> framework. The authors then compose these into the full Shor's algorithm circuit and count resources for the NIST curves P-192 through P-521.

The key result for Bitcoin-relevant cryptography: breaking a 256-bit elliptic curve (P-256 or equivalently secp256k1, which has the same field size) requires approximately 2,330 logical qubits. This is purely the algorithmic requirement -- no error correction overhead is included. When surface code error correction is applied (as in Webber et al. 2022), the physical qubit count balloons to millions.

The paper also establishes an important comparative result: elliptic curve cryptography is an easier target for quantum computers than RSA at equivalent classical security levels. A 256-bit ECC key (128-bit classical security) requires fewer qubits than a 3072-bit RSA key (also 128-bit classical security). This finding has influenced the urgency of post-quantum migration planning, since ECC is more widely deployed than RSA in modern systems including Bitcoin.

Subsequent work has improved on these estimates. Haner et al. (2020) reduced the qubit count using windowed arithmetic, and more recent work in 2024-2025 has further optimized both logical and physical resource requirements. However, Roetteler et al. remains the baseline reference that most subsequent papers build upon.

## Sources

- [arXiv:1706.06752](https://arxiv.org/abs/1706.06752)
- [IACR ePrint 2017/598](https://eprint.iacr.org/2017/598)
- [Springer ASIACRYPT 2017](https://link.springer.com/chapter/10.1007/978-3-319-70697-9_9)
