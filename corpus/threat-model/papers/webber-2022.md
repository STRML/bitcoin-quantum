# The Impact of Hardware Specifications on Reaching Quantum Advantage in the Fault Tolerant Regime

**Last updated:** 2026-02-28
**Confidence shelf-life:** 2 years

**Authors:** Mark Webber, Vincent Elfving, Sebastian Weidt, Winfried K. Hensinger
**Year:** 2022 (submitted August 2021, published January 25, 2022)
**Source:** [AVS Quantum Science, Vol. 4, No. 1, 013801](https://pubs.aip.org/avs/aqs/article/4/1/013801/2835275/) | [arXiv:2108.12371](https://arxiv.org/abs/2108.12371)
**Key claim:** Breaking Bitcoin's 256-bit elliptic curve encryption requires approximately 317 million physical qubits to accomplish within one hour.
**Methodology:** The authors model the physical qubit overhead for fault-tolerant quantum computation under realistic hardware parameters (code cycle time, reaction time, physical gate error rates), using surface code error correction with AutoCCZ magic state factories for T-gate distillation.
**Bitcoin implications:** To break 256-bit elliptic curve encryption (as used in Bitcoin): ~317 million physical qubits within 1 hour, ~13 million physical qubits within 1 day. Current state-of-the-art quantum computers have 50-1,000+ qubits, placing this target 4-5 orders of magnitude away.
**Criticisms/rebuttals:** Assumes surface code error correction, which is not the only (or necessarily the most efficient) approach. Later work on QLDPC codes and alternative architectures has suggested lower physical qubit counts may be achievable. The estimates are also hardware-dependent -- improvements in gate error rates or code cycle times could reduce requirements significantly.
**Key figures from paper:**
- 317 million physical qubits (1-hour attack window)
- 13 million physical qubits (1-day attack window)
- Hardware assumptions: 1 microsecond code cycle time, 10 microsecond reaction time, 10^-3 physical gate error rate
- Prior estimate (2019): ~1 billion physical qubits for RSA-2048; reduced to ~20 million with architectural improvements

## Summary

Webber et al. (2022) is one of the most widely cited papers on the practical hardware requirements for cryptographically relevant quantum computing. Published by researchers at the University of Sussex, the paper bridges the gap between abstract algorithmic qubit counts (logical qubits) and the actual physical hardware needed when accounting for quantum error correction overhead.

The central contribution is a parametric model that maps hardware specifications -- physical gate error rates, code cycle times, and reaction times -- to the total number of physical qubits required for specific computational tasks. They apply this model to two benchmark problems: simulating the FeMoco molecule (relevant to nitrogen fixation catalysis) and breaking RSA-2048 and 256-bit elliptic curve encryption.

For Bitcoin's elliptic curve cryptography specifically, the results are stark: even with optimistic hardware parameters, an attacker would need approximately 317 million physical qubits to derive a private key from a public key within the ~10-minute Bitcoin block confirmation window (they use a 1-hour window as the benchmark). Relaxing the time constraint to one full day still requires ~13 million physical qubits. These numbers assume surface code error correction, which is currently the most mature approach but carries substantial overhead (roughly 1,000-3,000 physical qubits per logical qubit depending on the target error rate).

The paper also demonstrates that hardware improvements can dramatically change the calculus. By comparing different hardware parameter regimes, the authors show that improvements in gate fidelity or code cycle time can reduce physical qubit requirements by orders of magnitude. This means the timeline for quantum threats depends not just on scaling qubit counts but also on improving qubit quality -- a point often lost in popular reporting.

The paper's estimates for Bitcoin have been widely cited in both academic and industry contexts to argue that Bitcoin is safe from quantum attacks for the foreseeable future, while simultaneously underscoring that the threat is real and preparations should begin well in advance.

## Sources

- [arXiv preprint](https://arxiv.org/abs/2108.12371)
- [Published version (AVS Quantum Science)](https://pubs.aip.org/avs/aqs/article/4/1/013801/2835275/)
- [University of Sussex press release](https://www.sussex.ac.uk/broadcast/read/57183)
