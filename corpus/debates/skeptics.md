# Skeptical Positions on Bitcoin's Quantum Threat

**Confidence shelf-life:** 6 months

## Overview

Skepticism about the quantum threat to Bitcoin spans a spectrum from "not yet a concern" to "will never be a concern." This document catalogs the major skeptical positions, who holds them, their reasoning, and the counterarguments.

---

## Position 1: "The Threat Is 20-40+ Years Away"

### Who Holds This View

- **Adam Back (Blockstream CEO):** Most prominent voice. Stated Bitcoin faces "probably not" any quantum vulnerability for 20-40 years. Called quantum computing concerns "ridiculously early" and "riddled with unresolved research problems."
- **Most Bitcoin Core developers:** Survey of developer sentiment found the majority consider quantum computing a distant, manageable risk.

### Reasoning

- Current quantum computers have ~1,000 qubits (IBM's largest). Breaking ECDSA-256 requires an estimated 2,500-10,000 *logical* qubits, which translates to millions of *physical* qubits given current error rates.
- IBM's roadmap targets only a few thousand qubits by 2033 -- still orders of magnitude short.
- Error correction remains an unsolved engineering challenge. Each logical qubit may require 1,000-10,000 physical qubits.
- No quantum computer has factored a number larger than 21 (3 x 7) using Shor's algorithm on real hardware.
- Google's Willow chip (105 qubits, December 2024) demonstrated error correction progress but is nowhere near cryptographically relevant.

### Counterarguments

- **Migration takes a decade.** Even proponents of the 20-year timeline (like Lopp) argue that implementing and activating PQC in Bitcoin, plus migrating all funds, could take 5-10 years. If the threat materializes in 15 years, preparation must begin now.
- **Classified programs.** State-sponsored quantum computing programs (NSA, Chinese military) may be years ahead of public knowledge. The "harvest now, decrypt later" strategy means exposed public keys are already being collected.
- **Exponential progress.** Quantum computing has seen non-linear advances: Google's Sycamore (2019), IBM Eagle/Condor (2023), Google Willow (2024), Amazon Ocelot and Microsoft Majorana 1 (2025). PsiQuantum raised $750M in Q1 2025.
- **NIST is already acting.** The U.S. government finalized PQC standards (ML-KEM, ML-DSA, SLH-DSA) in August 2024 and a January 2025 White House executive order directed federal agencies to begin transitioning away from classical public-key cryptography by mid-2030s.

---

## Position 2: "Quantum Computers May Never Scale to This Level"

### Who Holds This View

- Some physicists and quantum computing skeptics in the broader scientific community.
- A minority of Bitcoin developers who view the entire quantum computing field as overhyped.
- Some retail Bitcoin holders on Reddit and Twitter.

### Reasoning

- Building a fault-tolerant, million-qubit quantum computer may be physically impossible or economically infeasible.
- Decoherence and error rates may not be solvable -- there could be fundamental physics barriers.
- Quantum computing has been "10 years away" for 30 years, similar to fusion energy.
- The useful applications of quantum computers may be limited to chemistry/materials simulation, not general cryptanalysis.

### Counterarguments

- **Hardware progress is accelerating.** Multiple companies (Google, IBM, Amazon, Microsoft, PsiQuantum) are investing billions and making measurable progress. Error correction milestones are being achieved.
- **Only one breakthrough needed.** A single unexpected advance (e.g., a new qubit topology, better error correction code) could compress the timeline dramatically.
- **Conservative cryptographic practice.** In security, you plan for the worst case, not the best case. NIST standardized PQC precisely because they take the risk seriously.
- **Nation-state incentives.** Breaking ECDSA would compromise not just Bitcoin but military communications, banking, and critical infrastructure -- there are trillion-dollar incentives to succeed.

---

## Position 3: "Difficulty Adjustment Handles the Mining Threat"

### Who Holds This View

- Some Bitcoiners who confuse quantum attacks on mining (Grover's algorithm on SHA-256) with attacks on signatures (Shor's algorithm on ECDSA).
- Casual observers who don't distinguish between the two attack vectors.

### Reasoning

- Grover's algorithm provides only a quadratic speedup (equivalent to halving the hash bit security from 256 to 128 bits).
- 128-bit security is still considered strong.
- Bitcoin's difficulty adjustment algorithm would compensate for any quantum mining advantage.

### Counterarguments

- **This addresses the wrong threat.** The existential risk is not Grover's attack on mining but Shor's attack on ECDSA signatures, which enables stealing funds from addresses with exposed public keys.
- **Mining attack is real but manageable.** Correct that difficulty adjustment mostly handles Grover's quadratic speedup. But signature vulnerability has no such automatic defense.
- **Conflation is dangerous.** People who believe "difficulty adjustment solves it" may resist necessary ECDSA migration because they think it's already handled.

---

## Position 4: "Bitcoin Will Adapt When the Threat Materializes"

### Who Holds This View

- **Adam Back:** Implied by his statement that NIST PQC standards can be integrated "long before CRQCs arrive."
- **General Bitcoin maximalist community:** Faith in Bitcoin's antifragility and track record of upgrading (SegWit, Taproot).
- Common Reddit/Twitter position.

### Reasoning

- Bitcoin has successfully upgraded before (SegWit in 2017, Taproot in 2021).
- When the threat becomes concrete, market incentives will drive rapid adoption.
- "Don't fix what isn't broken" -- premature changes risk introducing new vulnerabilities.
- PQC algorithms themselves are relatively new and may have undiscovered weaknesses.

### Counterarguments

- **Activation is glacially slow.** SegWit took years of bitter debate ("Blocksize Wars") and nearly split the network. Taproot took 4 years from proposal to activation. A quantum-resistance upgrade is far more complex and contentious.
- **No emergency fast-path exists.** Bitcoin has no mechanism for emergency upgrades. Even if quantum computers appeared tomorrow, achieving 90%+ consensus for a soft fork would take years.
- **"Harvest now, decrypt later."** Adversaries are collecting exposed public keys today. By the time CRQCs exist, the attack surface is already prepared.
- **Migration, not just activation.** Even after a PQC soft fork is activated, every user must individually migrate their funds. Users who are dead, lost keys, incapacitated, or simply unaware will not migrate. This cannot be done reactively.
- **Tail risk is catastrophic.** If Bitcoin fails to prepare and quantum arrives faster than expected, the result is not a minor setback but potentially the theft of millions of BTC and collapse of network trust.

---

## Position 5: "The Migration Problem Is Unsolvable Anyway (Satoshi Coins)"

### Who Holds This View

- Pragmatic skeptics who accept the quantum threat but doubt the community can solve the hardest part.
- Some Bitcoin Core developers who see the Satoshi coins dilemma as a political impossibility.

### Reasoning

- ~1 million BTC attributed to Satoshi Nakamoto sit in P2PK addresses with exposed public keys. These are maximally quantum-vulnerable.
- An estimated 3.5-5.5 million BTC (17-28% of circulating supply) have exposed public keys that cannot be migrated because the owners are dead, have lost keys, or are unreachable.
- Any deadline that burns/freezes unmigrated coins is politically toxic -- it looks like confiscation and could split the network.
- Any approach that doesn't address these coins leaves a massive attack surface.
- Therefore, full quantum resistance is impossible no matter what.

### Counterarguments

- **Partial protection is better than none.** Even if Satoshi's coins are lost to quantum, protecting 75-83% of the supply is vastly better than protecting none.
- **Lopp's phased approach:** Phase A and B create strong incentives for active holders to migrate, while Phase C (ZK proof of seed) offers a recovery path for those who can prove ownership.
- **QSAVE alternative:** The QSAVE proposal offers custodial protection for vulnerable coins rather than burning them.
- **Network effects:** If most BTC migrates to quantum-safe addresses, the stolen Satoshi coins would be a finite, known quantity that markets can price in.
- **Precedent for doing hard things:** Bitcoin has navigated contentious upgrades before. The Blocksize War was considered "unsolvable" too.

---

## Position 6: "Premature Optimization -- Other Problems Are More Urgent"

### Who Holds This View

- **Luke Dashjr (Bitcoin Core developer):** Explicitly stated: "Quantum isn't a real threat. Bitcoin has much bigger problems to address."
- Bitcoin developers focused on scaling, privacy, or other near-term protocol issues.
- Developers working on Ordinals/inscriptions controversy, mempool management, etc.

### Reasoning

- Developer bandwidth is finite. Working on quantum resistance diverts resources from pressing issues.
- Bitcoin has real, current problems: fee market instability, mining centralization, privacy, scalability.
- PQC algorithms are young; rushing to implement them risks deploying something that later proves weak.
- The opportunity cost of quantum preparation is real development work on current needs.

### Counterarguments

- **Parallel development is possible.** BIP-360 work has not visibly impacted other Bitcoin Core development streams.
- **Preparation != deployment.** Research, proposals, and draft implementations can proceed without activating anything on mainnet.
- **10-year lead time.** Even if the threat is 15-20 years away, preparation must begin now to hit the timeline. The Quantum Bitcoin Summit made this point emphatically.
- **PQC maturation.** ML-DSA (Dilithium) and ML-KEM were standardized by NIST in August 2024. These are not experimental anymore.

---

## Position 7: "If Quantum Breaks Bitcoin, It Breaks Everything"

### Who Holds This View

- Common Reddit/Twitter deflection.
- Some developers who view Bitcoin as no more vulnerable than the rest of the internet.

### Reasoning

- ECDSA is used across the entire internet (TLS, SSH, code signing, banking).
- If quantum computers can break Bitcoin, they can also break HTTPS, military encryption, banking systems, etc.
- Governments and enterprises will solve the quantum problem for their own systems, and Bitcoin can adopt those solutions.
- Therefore, Bitcoin doesn't need to lead the way -- it can follow.

### Counterarguments

- **Bitcoin is uniquely vulnerable.** Unlike banks (which can reverse transactions) or TLS (which has centralized certificate rotation), Bitcoin transactions are irreversible and addresses with exposed public keys are permanently vulnerable.
- **"Harvest now, decrypt later" is Bitcoin-specific.** The public ledger means every exposed public key is available to any attacker. Traditional systems don't have this.
- **Governments ARE preparing.** The January 2025 White House executive order directs PQC migration for federal systems. Bitcoin has no equivalent authority to drive migration.
- **No rollback mechanism.** If someone steals BTC via quantum, there is no fraud department, no reversal, no recourse. This makes the cost of being late uniquely catastrophic for Bitcoin.

---

## Notable Skeptical Quotes

| Person | Quote | Date |
|--------|-------|------|
| Adam Back | "Ridiculously early and riddled with unresolved research problems" | 2025 |
| Adam Back | Bitcoin faces no quantum threat for 20-40 years | Dec 2024 |
| Luke Dashjr | "Quantum isn't a real threat. Bitcoin has much bigger problems to address." | Dec 2025 |
| (Common Reddit) | "If quantum breaks Bitcoin, it breaks the whole internet" | Recurring |
| (Common Reddit) | "Satoshi will just move his coins" | Recurring |

## The Skeptic Spectrum

```
Full denial ←──────────────────────────────────────→ Cautious urgency

Luke Dashjr     Adam Back     Most Core devs     Lopp/Hunter Beast     Willy Woo
"Not a real     "20-40 yrs"   "Real but          "Start now, it       "Top priority
 threat"                       distant"            takes a decade"       for Bitcoin"
```

## Assessment

The skeptics are largely correct on one point: **quantum computers cannot break Bitcoin today, and probably cannot for at least a decade.** Where they diverge from the "prepare now" camp is on risk management philosophy. The debate is not about whether quantum computers will ever threaten Bitcoin (most agree they eventually will) but about when preparation should begin relative to the threat horizon, and whether the governance challenge is solvable at all.
