# Quantum Threat to Bitcoin: Timeline Overview

**Confidence shelf-life:** 6 months

## The Question in Plain English

Can a quantum computer steal Bitcoin? The short answer is: **not today, and not for at least a decade, but probably eventually**. The longer answer requires understanding the gap between current quantum hardware and what's needed, and why this gap is both reassuringly large and disturbingly uncertain.

Bitcoin's security relies on the mathematical difficulty of two problems:
1. **ECDSA (secp256k1)**: Deriving a private key from a public key. A sufficiently powerful quantum computer running Shor's algorithm can break this.
2. **SHA-256 (mining/hashing)**: Grover's algorithm provides only a quadratic speedup (equivalent to halving the key length), which is manageable. SHA-256 is **not** the primary concern.

The real threat is to ECDSA. The question is: when will quantum computers be powerful enough to run Shor's algorithm against 256-bit elliptic curves?

## Current Hardware vs. Requirements

**Today's best quantum computers**: ~100-156 physical qubits (Google Willow: 105, IBM Heron r3: 156, China's Zuchongzhi: 107, Quantinuum: 56 trapped-ion)

**What's needed to break Bitcoin's ECDSA**:
- ~2,330 perfect (logical) qubits — but perfect qubits don't exist
- ~13 million physical qubits for a 24-hour attack (with current error rates)
- ~317 million physical qubits for a 1-hour attack

**The gap**: Current hardware is roughly **100,000x to 2,000,000x** short of what's needed. This is not a gap that closes with incremental annual improvements.

## Who Is Vulnerable Today?

Nobody — from quantum computers. But ~6 million BTC (~28.6% of circulating supply) sits at addresses with **already-exposed public keys**:
- **P2PK outputs** (Pay-to-Public-Key): Used in Bitcoin's earliest days, including Satoshi's ~1.1 million BTC. These permanently expose the public key.
- **Reused addresses**: Any address that has sent a transaction has its public key on the blockchain. Future deposits to that address are vulnerable once quantum computers are powerful enough — with no time constraint.

The remaining ~71% of supply uses hashed addresses (P2PKH, P2SH, P2WSH, P2TR) where the public key is only revealed at spend time, creating a narrow ~10-minute attack window.

## Timeline Estimates

### Conditional Timeline Table

| If This Happens... | ...Then Bitcoin Is At Risk By |
|---|---|
| IonQ achieves 2M physical qubits by 2030 (their stated goal) | ~2033-2035 (needs error correction maturity) |
| IBM achieves fault-tolerant quantum computing by 2029 (their stated goal) | ~2040-2045 (fault-tolerant =/= millions of qubits) |
| Error correction overhead drops 10x via LDPC/topological codes | Accelerates all timelines by ~5-10 years |
| Microsoft's topological qubits work as claimed | ~2035-2040 (most disruptive scenario) |
| Current pace of progress continues without breakthroughs | ~2045-2055 |
| A fundamental engineering barrier is hit at ~10,000 qubits | 2060+ or effectively never |
| Nation-state Manhattan Project-level investment | Could compress any timeline by 5-10 years |

### Expert Predictions

**Optimistic (threat within 10-15 years)**:
- **David Carvalho** (CEO, Naoris Protocol): Quantum computers could compromise Bitcoin's security "within 2-3 years" — widely considered an outlier view
- **Theau Peronnin** (CEO, Alice & Bob, Nvidia quantum partner): "Bitcoin needs to fork by 2030" to prepare, with the actual threat arriving somewhat later
- **Project Eleven**: Maintains a "Quantum Doomsday Clock" suggesting potential threat by 2028 — based on aggressive extrapolation

**Moderate (threat in 15-30 years)**:
- **CoinShares Research**: "Any significant threat is still 10 to 20 years away"
- **Consensus among major quantum researchers**: Cryptographically relevant quantum computers are likely in the 2040s
- **NIST**: Has been standardizing post-quantum cryptography since 2016, finalized first standards in 2024, implying a multi-decade preparation window is appropriate

**Conservative (threat in 30+ years or uncertain)**:
- **Many quantum physicists**: Scaling to millions of qubits faces fundamental engineering challenges that may not follow exponential scaling curves
- **Historical precedent**: Quantum computing has consistently progressed slower than optimistic predictions but faster than dismissive ones
- **Gil Kalai** (mathematician): Has argued that quantum error correction may face fundamental physical limitations that prevent large-scale fault-tolerant computing

### The Honest Assessment

**Nobody knows.** The range of credible expert predictions spans from ~2030 to "never." This uncertainty itself is the problem. The specific factors that make prediction difficult:

1. **No Moore's Law for quantum**: Classical computing scaled predictably because transistor miniaturization followed physical laws. Quantum computing has no equivalent predictable scaling curve. Progress has been lumpy — long plateaus followed by sudden breakthroughs (like Google's error correction milestone in 2024).

2. **Error correction is the wildcard**: The physical-to-logical qubit ratio could be anywhere from 24:1 (optimistic LDPC) to 1,500:1 (conservative surface codes). This single variable changes the timeline by 10-20 years.

3. **Breakthroughs are inherently unpredictable**: Microsoft's topological qubits, if they work, could be a paradigm shift. But they might not work. A new algorithm could reduce qubit requirements. Or a new physical barrier could be discovered.

4. **Economic and geopolitical factors matter**: A quantum arms race driven by national security concerns could compress timelines. Alternatively, if commercial applications don't materialize, investment could dry up.

## Why Bitcoin Should Care Now

Even if the most likely threat timeline is 20+ years out, there are compelling reasons for urgency:

### 1. Protocol Changes Are Slow
Bitcoin's consensus mechanism is deliberately conservative. Adding post-quantum cryptography requires:
- Research and standardization of quantum-resistant signature schemes
- Bitcoin Improvement Proposal (BIP) drafting and review
- Community debate and consensus-building
- Soft fork or hard fork implementation
- Wallet software updates across the ecosystem
- User migration to new address types

The last major consensus change (Taproot) took ~4 years from proposal to activation. A post-quantum migration is significantly more complex. **Estimates suggest 5-10 years from decision to completion.**

### 2. Harvest Now, Decrypt Later
A well-funded adversary (nation-state) could:
- Record all Bitcoin transactions and exposed public keys today
- Wait for quantum computers to become available
- Attack exposed keys at leisure

This is not theoretical — intelligence agencies are known to collect encrypted communications for future decryption. The same logic applies to blockchain data, which is permanently and publicly available.

### 3. Long-Tail Holders
Coins held for 10+ years include:
- Satoshi's ~1.1 million BTC (P2PK, public keys permanently exposed)
- Early adopter coins in P2PK format
- Lost coins at reused addresses
- Institutional cold storage that may not be actively managed

These holders cannot retroactively protect their coins once quantum computers arrive. Any protection mechanism must be deployed **before** the threat materializes.

### 4. Market Confidence
Even before quantum computers can actually break Bitcoin, the **perception** of vulnerability could trigger market instability. A credible demonstration of quantum advantage against a simplified cryptographic problem could cause panic selling, regardless of whether Bitcoin is actually at risk.

### 5. The Asymmetry of Preparedness
- **Cost of preparing too early**: Modest engineering effort, slightly larger transactions, migration inconvenience
- **Cost of preparing too late**: Potential loss of billions of dollars in Bitcoin, existential threat to the network's credibility

The risk-reward calculus overwhelmingly favors early preparation.

## Summary

The quantum threat to Bitcoin is real but not imminent. Current quantum computers are roughly 100,000x too small to threaten Bitcoin's cryptography. The most credible estimates place the threat window between 2035 and 2055, with enormous uncertainty in both directions.

Bitcoin's response should be driven not by the most likely timeline, but by the worst-case scenario that falls within the realm of possibility. Given that protocol upgrades take 5-10 years, and the earliest credible threat estimates begin around 2035, the window for beginning serious preparation is **now through the early 2030s**.

The key numbers to remember:
- **~2,330 logical qubits** needed (Shor's algorithm for secp256k1)
- **~13-317 million physical qubits** needed (with current error correction technology)
- **~100-156 physical qubits** exist today
- **~6 million BTC** already has exposed public keys
- **~5-10 years** needed for Bitcoin protocol upgrade
- **~10-30 years** most likely quantum threat timeline

## References

- Webber, M. et al. (2022). "The impact of hardware specifications on reaching quantum advantage in the fault tolerant regime." AVS Quantum Science.
- Roetteler, M. et al. (2017). "Quantum resource estimates for computing elliptic curve discrete logarithms." arXiv:1706.06752.
- CoinDesk (2025). "Bitcoin isn't under quantum threat yet, but upgrading it could take 5-10 years."
- CoinShares (2025). "Quantum Vulnerability in Bitcoin: A Manageable Risk."
- CoinTelegraph (2025). "Bitcoin vs. the quantum computer threat: Timeline and solutions (2025-2035)."
- Fortune (2025). "Quantum computers could be powerful enough to decrypt Bitcoin sometime after 2030."
- Project Eleven (2025). "Quantum vulnerability of Bitcoin addresses."
