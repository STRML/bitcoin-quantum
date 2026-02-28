# Qubit Estimates for Breaking Bitcoin's ECDSA

**Confidence shelf-life:** 6 months

## The Core Problem

Bitcoin uses ECDSA with the secp256k1 curve (256-bit). Shor's algorithm can solve the elliptic curve discrete logarithm problem (ECDLP) in polynomial time on a sufficiently large quantum computer, recovering private keys from public keys. The question is: how large is "sufficiently large"?

Different research groups give wildly different numbers. Understanding why requires distinguishing between **logical qubits** (error-free abstract qubits used in algorithms) and **physical qubits** (noisy hardware qubits that must be combined for error correction).

## Key Papers and Their Estimates

### Roetteler et al. (2017) — Microsoft Research

**Paper**: "Quantum Resource Estimates for Computing Elliptic Curve Discrete Logarithms" (arXiv:1706.06752)

**Logical qubit estimate**: For an n-bit prime field, the algorithm requires at most `9n + 2*ceil(log2(n)) + 10` qubits. For Bitcoin's 256-bit curve, this yields approximately **2,330 logical qubits**.

**Gate count**: At most `448*n^3*log2(n) + 4090*n^3` Toffoli gates — roughly **1.26 x 10^11 Toffoli gates** for 256-bit curves.

**Key contribution**: Provided the first detailed, optimized circuit-level resource estimates for ECDLP on specific NIST curves (P-192 through P-521). The analysis is based on reversible modular arithmetic circuits (addition, multiplication, inversion) and controlled elliptic curve point addition.

**Limitations**: Estimates are for logical qubits only — no physical qubit overhead calculated. No specific time-constraint analysis.

### Banegas et al. (2021)

**Logical qubit estimate**: Approximately **2,330–2,619 logical qubits** depending on circuit optimizations, with some estimates going to ~740 qubits using different circuit decompositions and space-time tradeoffs.

**Key contribution**: Explored different circuit models and optimization strategies, showing how algorithmic choices significantly affect qubit requirements.

### Webber et al. (2022) — University of Sussex / Universal Quantum

**Paper**: "The impact of hardware specifications on reaching quantum advantage in the fault tolerant regime" (AVS Quantum Science, Editor's Choice)

**Physical qubit estimates** (the headline numbers):
- **317 million physical qubits** to break 256-bit ECC within **1 hour**
- **13 million physical qubits** to break it within **24 hours**
- Assumes physical gate error rate of 0.1% (10^-3)

**Why this paper matters**: It is the first to translate logical qubit requirements into physical qubit requirements using realistic error correction overhead, and to parametrize results by attack time window. It also explored how qubit connectivity (the ability to perform operations between distant qubits) affects total resource requirements.

**Key insight**: The time constraint is critical. A faster attack requires exponentially more qubits because error correction codes must be run at higher distances for reliability within shorter windows.

## Why Estimates Vary So Widely

### 1. Circuit Model Differences
- **Toffoli gate decomposition**: Roetteler uses Toffoli-based circuits. Others use different universal gate sets (T-gates, Clifford+T). The choice of gates affects both qubit count and depth.
- **Space-time tradeoffs**: You can use fewer qubits with deeper circuits (more time) or more qubits with shallower circuits (less time). Different papers optimize for different points on this tradeoff curve.
- **Arithmetic optimizations**: Modular multiplication and inversion can be implemented many ways. Karatsuba multiplication, Montgomery reduction, and other techniques change resource requirements significantly.

### 2. Error Correction Assumptions
- **Surface codes**: The most-studied approach, encoding one logical qubit into a d x d grid of physical qubits (2d^2 - 1 total). At code distance d=27, one logical qubit requires ~1,457 physical qubits. This is the dominant overhead.
- **Physical error rates**: Assumed error rates range from 10^-3 (current best) to 10^-4 (near-future target). Lower error rates mean smaller codes and fewer physical qubits per logical qubit.
- **LDPC codes**: Newer low-density parity-check codes can reduce overhead ~10x compared to surface codes. IBM demonstrated codes where 288 physical qubits preserve 12 logical qubits, vs ~3,000 physical qubits needed with surface codes for the same performance.
- **Topological qubits**: Microsoft's approach promises built-in error protection, potentially reducing overhead further, but remains experimentally unproven at scale.

### 3. Attack Window Assumptions
- **1-hour window**: Webber's most conservative estimate (317M physical qubits). The idea is an attacker must extract a key while a transaction sits in the mempool or before a block is mined.
- **24-hour window**: More relaxed (13M physical qubits). Relevant if the attacker targets addresses with already-exposed public keys (reused addresses, P2PK outputs).
- **No time constraint**: The logical qubit estimates (~2,330) assume unlimited time. Relevant for attacking long-dormant coins with exposed keys (e.g., Satoshi's ~1.1M BTC in P2PK format).

### 4. Connectivity Assumptions
- **All-to-all connectivity**: Trapped-ion systems (IonQ, Quantinuum) can perform gates between any pair of qubits. This reduces routing overhead.
- **Nearest-neighbor connectivity**: Superconducting systems (Google, IBM) can only interact with adjacent qubits. This requires SWAP operations to move data, increasing circuit depth and qubit count.
- Webber explicitly modeled the impact of connectivity, showing it can change estimates by 2-10x.

## Current Best Estimates (Synthesis)

| Parameter | Estimate | Source |
|-----------|----------|--------|
| Logical qubits needed | ~2,330 (Shor's algorithm for secp256k1) | Roetteler 2017 |
| Physical qubits (1-hour attack) | ~317 million | Webber 2022 |
| Physical qubits (24-hour attack) | ~13 million | Webber 2022 |
| Physical qubits (with LDPC codes, optimistic) | ~1-3 million | Estimated from IBM LDPC results |
| Current best physical qubit count | ~105-156 (Google/IBM) | As of 2025 |
| Current surface code overhead | ~1,000-1,500 physical per logical | Google Willow, distance-7 demos |
| Projected LDPC overhead | ~100-250 physical per logical | IBM research 2024 |

## The Attack Window Problem

### Mempool Exposure (~10 minutes)
When a Bitcoin transaction is broadcast, the sender's public key is revealed in the mempool. An attacker has roughly 10 minutes (one block interval) to:
1. Extract the public key from the transaction
2. Run Shor's algorithm to derive the private key
3. Construct and broadcast a competing transaction with higher fees

This is the most constrained attack scenario, requiring the most qubits and lowest latency.

### Reused Address Exposure (Indefinite)
Approximately **6 million BTC (~28.6% of supply)** currently sits at addresses with exposed public keys:
- **P2PK outputs**: Early Bitcoin transactions (including Satoshi's coins) directly expose public keys. These are vulnerable with no time constraint.
- **Reused P2PKH addresses**: Any address that has sent a transaction has its public key recorded on-chain. If funds are later received at the same address, those new funds are vulnerable indefinitely.

### Mining Attack (Longer Window)
A quantum attacker could also attempt to mine blocks by breaking SHA-256 using Grover's algorithm, though this provides only a quadratic speedup and is generally considered a lesser threat than ECDSA attacks. (Covered in separate threat model documents.)

## Key Takeaway

The gap between current hardware (~100-150 physical qubits) and what's needed (~13-317 million physical qubits) is **5-6 orders of magnitude**. This is not a gap that closes gradually — it requires fundamental breakthroughs in manufacturing, error rates, and connectivity. However, the gap narrows significantly if:
1. LDPC codes or topological qubits reduce error correction overhead by 10x+
2. Physical error rates improve from 10^-3 to 10^-5
3. The attacker has no time constraint (targeting exposed keys)

Under optimistic assumptions (LDPC codes, improved error rates, no time constraint), the requirement could drop to ~1-3 million physical qubits — still far from current capabilities but potentially achievable in the 2030s-2040s.

## References

- Roetteler, M., Naehrig, M., Svore, K.M., Lauter, K. (2017). "Quantum resource estimates for computing elliptic curve discrete logarithms." arXiv:1706.06752
- Webber, M., Elfving, V., Weidt, S., Hensinger, W.K. (2022). "The impact of hardware specifications on reaching quantum advantage in the fault tolerant regime." AVS Quantum Science.
- Banegas, G. et al. (2021). Various circuit optimizations for ECDLP.
- Google Quantum AI (2024). "Quantum error correction below the surface code threshold." Nature.
- IBM Research (2024). LDPC codes for quantum error correction.
