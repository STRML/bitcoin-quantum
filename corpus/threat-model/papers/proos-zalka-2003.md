# Shor's Discrete Logarithm Quantum Algorithm for Elliptic Curves

**Last updated:** 2026-02-28
**Confidence shelf-life:** 2 years

**Authors:** John Proos, Christof Zalka
**Year:** 2003 (submitted January 25, 2003; revised January 22, 2004)
**Source:** [arXiv:quant-ph/0301141](https://arxiv.org/abs/quant-ph/0301141) | Quantum Information and Computation, Vol. 3, No. 4, pp. 317-344 (2003)
**Key claim:** Shor's algorithm can be adapted to break elliptic curve cryptography, and ECC requires fewer qubits to break than RSA at equivalent security levels -- approximately 1,000 qubits for a 160-bit curve vs. 2,000 qubits for 1024-bit RSA.
**Methodology:** The authors provide a detailed implementation of Shor's discrete logarithm algorithm for elliptic curves over GF(p) (prime fields), including reversible modular arithmetic circuits and handling of the "quantum halting problem" arising from Euclid's GCD algorithm having input-dependent runtime. They analyze qubit requirements and gate counts for various curve sizes.
**Bitcoin implications:** Established that ECC is fundamentally more vulnerable to quantum attack than RSA per bit of classical security. For a 160-bit curve (~80-bit classical security), approximately 1,000 logical qubits suffice. By extrapolation, 256-bit curves (Bitcoin's secp256k1) require roughly 1,500-2,500 logical qubits, depending on implementation details.
**Criticisms/rebuttals:** The qubit estimates are rough and have been superseded by the more precise analysis of Roetteler et al. (2017). The paper focuses on GF(p) curves only, not binary curves. The analysis predates modern error correction schemes, so physical qubit estimates were not provided.
**Key figures from paper:**
- 160-bit ECC: ~1,000 logical qubits
- 1024-bit RSA (equivalent classical security): ~2,000 logical qubits
- ECC requires roughly half the qubits of security-equivalent RSA
- Key technical challenge: implementing modular inversion (Euclid's algorithm) reversibly

## Summary

Proos and Zalka (2003) is the seminal paper that first worked out in detail how Shor's quantum algorithm for discrete logarithms applies specifically to elliptic curve groups. While Shor's original 1994 paper established that quantum computers could break both integer factorization (RSA) and discrete logarithms in polynomial time, the adaptation to elliptic curves required substantial additional work due to the more complex group arithmetic involved.

The paper's central technical challenge was implementing elliptic curve point addition as a reversible quantum circuit. This requires reversible modular arithmetic -- addition, multiplication, and crucially, modular inversion. The modular inversion step is problematic because it relies on Euclid's GCD algorithm, which has a runtime that depends on the input values. On a quantum computer, where all inputs are in superposition, this creates what the authors call the "quantum halting problem" -- different branches of the superposition finish at different times. They address this by padding the computation to handle the worst-case runtime.

The paper's most significant finding for cryptographic practice is the quantitative comparison between ECC and RSA vulnerability. A 160-bit elliptic curve (providing roughly 80 bits of classical security) can be broken with approximately 1,000 logical qubits, while a 1024-bit RSA modulus (also providing roughly 80 bits of classical security) requires about 2,000 qubits. This means ECC is roughly twice as efficient to attack quantumly per bit of classical security, making it a more attractive quantum target.

For Bitcoin specifically, secp256k1 is a 256-bit curve. While Proos and Zalka did not analyze this specific curve size, their methodology and scaling analysis provided the foundation for later, more precise estimates by Roetteler et al. (2017), who determined approximately 2,330 logical qubits are needed for a 256-bit curve. Proos and Zalka's work established the theoretical framework that all subsequent quantum cryptanalysis of ECC builds upon.

This paper remains historically important as the first concrete resource analysis for quantum attacks on ECC, and its key insight -- that ECC is more vulnerable per classical security bit than RSA -- continues to inform post-quantum migration priorities.

## Sources

- [arXiv:quant-ph/0301141](https://arxiv.org/abs/quant-ph/0301141)
- [Quantum Information and Computation, Vol. 3, No. 4 (2003)](https://dl.acm.org/doi/10.5555/2011528.2011531)
