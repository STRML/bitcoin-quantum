# Concrete Quantum Cryptanalysis of Binary Elliptic Curves

**Last updated:** 2026-02-28
**Confidence shelf-life:** 2 years

**Authors:** Gustavo Banegas, Daniel J. Bernstein, Iggy van Hoof, Tanja Lange
**Year:** 2021 (received October 2020, published TCHES 2021, Issue 1, pp. 451-472)
**Source:** [IACR ePrint 2020/1296](https://eprint.iacr.org/2020/1296) | [TCHES 2021](https://tches.iacr.org/index.php/TCHES/article/view/8741)
**Key claim:** Provides optimized quantum circuit constructions for computing discrete logarithms on binary elliptic curves, reducing qubit requirements to 7n + floor(log2(n)) + 9 for curves over GF(2^n).
**Methodology:** The authors design and optimize reversible quantum circuits for all subroutines of Shor's algorithm applied to binary elliptic curves (curves over GF(2^n)), including field arithmetic, point addition, and scalar multiplication. They optimize primarily for qubit count (circuit width) with Toffoli gate count as a secondary target.
**Bitcoin implications:** Not directly applicable to Bitcoin. Bitcoin uses secp256k1, a prime field curve over GF(p), not a binary curve over GF(2^n). However, the optimization techniques (particularly for reversible arithmetic) have influenced subsequent work on prime field curves. The paper's methodology demonstrates the state of the art in concrete quantum cryptanalysis.
**Criticisms/rebuttals:** The focus on binary curves limits direct applicability to deployed systems, since binary curves have fallen out of favor (removed from TLS 1.3, not used in Bitcoin or most modern protocols). Some of the optimizations are specific to binary field arithmetic and do not transfer directly to prime fields.
**Key figures from paper:**
- Qubit formula: 7n + floor(log2(n)) + 9 logical qubits for curves over GF(2^n)
- Toffoli gates: 48n^3 + 8n^(log2(3)+1) + 352n^2*log2(n) + 512n^2 + O(n^log2(3))
- For n=256 binary curve: ~1,801 logical qubits (significantly fewer than prime field equivalent)

## Summary

Banegas et al. (2021) provides the most detailed concrete quantum resource analysis for attacking binary elliptic curve cryptography. The paper is authored by a team including Daniel J. Bernstein and Tanja Lange, two of the most prominent researchers in post-quantum cryptography, lending significant authority to its findings.

The core contribution is a complete, optimized set of reversible quantum circuits for every subroutine needed to run Shor's discrete logarithm algorithm on binary elliptic curves. The authors optimize primarily for circuit width (number of qubits), since qubit count is the most constrained resource on near-term and mid-term quantum computers. Their key result is that a binary curve over GF(2^n) can be attacked with just 7n + floor(log2(n)) + 9 logical qubits -- notably fewer than the 9n + 2*ceil(log2(n)) + 10 qubits required for prime field curves of the same bit-size (per Roetteler et al. 2017).

While the paper's focus on binary curves means it is not directly applicable to Bitcoin's secp256k1 (a prime field curve), it is relevant to the broader quantum threat landscape for several reasons. First, it demonstrates that the quantum cryptanalysis community continues to find optimizations that reduce resource requirements, suggesting that current estimates for prime field curves may also improve over time. Second, the reversible arithmetic techniques developed in this paper (particularly for multiplication and inversion in finite fields) have influenced subsequent work on prime field implementations. Third, the paper reinforces the general finding that elliptic curve cryptography is an attractive quantum target relative to other cryptographic primitives.

The paper also spawned follow-up work, including "Another Concrete Quantum Cryptanalysis of Binary Elliptic Curves" (ePrint 2022/501) and a 2024 extension using addition chains to further reduce gate counts. This line of research continues to push down the resource requirements for quantum attacks on ECC, even as the specific binary curve variants it targets have become less relevant to practice.

## Sources

- [IACR ePrint 2020/1296](https://eprint.iacr.org/2020/1296)
- [TCHES 2021, Issue 1](https://tches.iacr.org/index.php/TCHES/article/view/8741)
- [Follow-up: ePrint 2022/501](https://eprint.iacr.org/2022/501)
