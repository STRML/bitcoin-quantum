# Bitcoin and Quantum Computing: What You Need to Know

**Last updated:** 2026-02-28
**Reading time:** 3 minutes

---

**The threat is real but not imminent.** Quantum computers can theoretically break the cryptography securing Bitcoin's signatures using Shor's algorithm. Breaking Bitcoin's 256-bit elliptic curve requires approximately 2,330 logical qubits operating with low error rates. The best current machines have ~100–156 physical qubits. The gap is enormous — roughly 100,000x to 2,000,000x — but hardware is improving.

**Timeline estimates range from 10 to 30+ years.** Optimistic scenarios (with breakthroughs in error correction) put a cryptographically-relevant quantum computer at 2035. Conservative estimates say 2050 or later. No one knows. What's certain is that Bitcoin's protocol change process takes 7–14 years for contested upgrades — meaning the preparation window is now, not when hardware arrives.

**~33% of all Bitcoin already has its public key exposed.** Early Bitcoin used "Pay-to-Public-Key" (P2PK) addresses where the public key is permanently visible on-chain, including an estimated 1.1 million BTC in addresses attributed to Satoshi. The 2021 Taproot upgrade inadvertently added to this problem by exposing public keys at address creation rather than at spend time. An attacker with sufficient quantum hardware could steal these coins without the owner taking any action.

**Solutions exist but none are deployed in Bitcoin.** Three post-quantum signature schemes were standardized by NIST in 2024: FALCON (most compact at 666 bytes per signature vs. 64 bytes for Schnorr), Dilithium (larger but safer to implement), and SPHINCS+ (most conservative). BIP-360, merged as a draft in February 2026, proposes a new address type (P2MR) that removes one quantum vulnerability — but it does not yet add post-quantum signatures. Those require future proposals that don't exist yet. Zero lines of post-quantum cryptography code have been proposed to Bitcoin Core.

**The debate is active but far from consensus.** A community of developers, cryptographers, and researchers is actively debating urgency, algorithm choice, and migration strategy. The most contentious question is what to do about the ~1.1M exposed Satoshi coins: freezing or burning them is seen as confiscation; doing nothing risks their theft. No proposal commands majority support.

**The biggest obstacle is governance, not cryptography.** Bitcoin can solve the technical problem. The cryptographic tools exist. The hard part is achieving the broad consensus required for a protocol change of this magnitude — touching every wallet, every exchange, and requiring a politically explosive decision about coins that have never moved.

---

**-> Read [SYNTHESIS.md](SYNTHESIS.md) for the full 2,500-word analysis.**

**Start here for technical depth:**
1. [threat-model/overview.md](threat-model/overview.md) — What is the threat?
2. [timeline/overview.md](timeline/overview.md) — How far away?
3. [timeline/do-nothing-scenario.md](timeline/do-nothing-scenario.md) — Cost of inaction
4. [solutions/overview.md](solutions/overview.md) — What can be done?
5. [bips/bip-360-qubit.md](bips/bip-360-qubit.md) — The leading proposal
6. [debates/overview.md](debates/overview.md) — State of the debate
