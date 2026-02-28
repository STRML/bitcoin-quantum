# The Quantum Threat to Bitcoin: An Overview

**Last updated:** 2026-02-28
**Confidence shelf-life:** 2 years

## What Is the Threat?

Bitcoin relies on two types of cryptography: digital signatures (ECDSA) to prove ownership of coins, and hash functions (SHA-256) to secure the mining process. Quantum computers threaten both, but in very different ways and on very different timelines.

The serious threat is to **digital signatures**. When you send Bitcoin, you prove you own it by producing a mathematical signature that anyone can verify using your public key, but that only you can create using your private key. This works because deriving the private key from the public key requires solving a math problem that would take a classical computer longer than the age of the universe. A sufficiently powerful quantum computer, running an algorithm discovered by Peter Shor in 1994, could solve that same problem in hours or minutes.

The threat to **mining** (SHA-256) is far less severe. Grover's algorithm gives quantum computers a quadratic speedup for searching -- reducing SHA-256's security from 2^256 to 2^128 operations. But 2^128 is still an astronomically large number. Even a quantum computer performing ten billion operations per second would need 10^29 years to brute-force a SHA-256 hash. Bitcoin's mining difficulty also adjusts automatically every two weeks, so any quantum mining advantage would be temporary and self-correcting.

## How Bad Is It, Concretely?

Researchers have spent two decades estimating exactly how powerful a quantum computer needs to be to break Bitcoin's signatures. The key numbers:

- **Logical qubits needed:** About 2,330 error-free quantum bits, based on detailed circuit analysis by Roetteler et al. (2017). This is the raw algorithmic requirement.
- **Physical qubits needed:** Because real quantum bits are noisy and error-prone, each logical qubit requires hundreds to thousands of physical qubits for error correction. Webber et al. (2022) estimated that breaking a Bitcoin key within one hour would require roughly **317 million physical qubits**, or about **13 million** if the attacker can wait a full day.
- **Current state of the art:** The largest quantum computers today have around 1,000-1,200 qubits. That is roughly 10,000 to 300,000 times fewer than what would be needed.

The gap is enormous, but it is closing. IBM projects 500-1,000 logical qubits by 2029. New error correction techniques (QLDPC codes) could reduce physical qubit requirements by 10-100x. Most researchers estimate that cryptographically relevant quantum computers are **10-20 years away**, with some optimistic projections suggesting as few as 5-10 years.

## Who Is at Risk Right Now?

Not all Bitcoin is equally vulnerable. The critical factor is whether an address's public key has been revealed:

- **Most at risk (~2 million BTC):** Early Bitcoin (2009-2010) used an address format called P2PK that stores the public key directly on the blockchain. These coins -- including Satoshi Nakamoto's estimated 1 million BTC -- have their public keys permanently exposed. A quantum attacker could work on cracking these with no time pressure.
- **Also at risk (~2-2.5 million BTC):** Addresses that have been reused (spent from and then received to again) have their public keys exposed from the earlier spending transaction.
- **At risk only when spending:** Modern address formats (P2PKH, P2WPKH) hide the public key behind a hash until the moment you spend. An attacker would need to crack the key during the roughly 10-minute window between when a transaction is broadcast and when it is confirmed in a block.
- **Total:** Approximately 4-4.5 million BTC (about 25% of all Bitcoin) have permanently exposed public keys and would be vulnerable to a sufficiently powerful quantum computer today, without any time-pressure constraint.

## The ECDSA Threat vs. the SHA-256 Threat

| | ECDSA (Signatures) | SHA-256 (Mining) |
|---|---|---|
| **Algorithm** | Shor's algorithm | Grover's algorithm |
| **Speedup** | Exponential (breaks the problem) | Quadratic (speeds up search) |
| **Security reduction** | 128-bit -> 0 (completely broken) | 256-bit -> 128-bit (still very hard) |
| **Impact** | Steal funds from exposed addresses | Modest mining advantage |
| **Mitigation** | Replace signature scheme (hard) | Difficulty adjustment (automatic) |
| **Timeline** | 10-20 years (consensus estimate) | Not a practical threat |

## What Happens Next?

The Bitcoin community is actively working on post-quantum cryptography solutions, including new signature schemes that resist quantum attacks (based on hash functions or lattice problems). The challenge is that post-quantum signatures are much larger than ECDSA signatures, which creates scaling and compatibility issues for Bitcoin's blockchain.

Key research by Pont et al. (2024) estimates that migrating Bitcoin to quantum-safe cryptography would require at minimum 76 days of cumulative network coordination -- and that the process should begin well before quantum computers become powerful enough to pose a real threat.

The consensus among researchers: Bitcoin is safe today, but the community needs to start preparing now. The migration will take years to plan, implement, and deploy, and it must be completed before quantum computers cross the critical threshold.

## Sources

- [Roetteler et al. 2017 — Quantum resource estimates for ECDLP](https://arxiv.org/abs/1706.06752)
- [Webber et al. 2022 — Hardware specifications for quantum advantage](https://arxiv.org/abs/2108.12371)
- [Proos & Zalka 2003 — Shor's algorithm for elliptic curves](https://arxiv.org/abs/quant-ph/0301141)
- [Banegas et al. 2021 — Quantum cryptanalysis of binary ECC](https://eprint.iacr.org/2020/1296)
- [Pont et al. 2024 — Downtime required for Bitcoin quantum-safety](https://arxiv.org/abs/2410.16965)
- [Deloitte — Quantum computers and the Bitcoin blockchain](https://www.deloitte.com/nl/en/services/consulting-risk/perspectives/quantum-computers-and-the-bitcoin-blockchain.html)
