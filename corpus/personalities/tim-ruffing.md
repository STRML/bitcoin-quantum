# Tim Ruffing

**Last updated:** 2026-02-28

**Role/Affiliation:** Applied Cryptographer, Blockstream Research
**Background:** Cryptographer who obtained his doctoral degree from Saarland University researching cryptographic aspects of cryptocurrencies. Works at Blockstream on cryptographic protocols for Bitcoin. Contributor to MuSig2, FROST, and other multi-signature schemes. Published the key paper proving Taproot's post-quantum security as a commitment scheme.
**GitHub:** https://github.com/real-or-random
**DBLP:** https://dblp.org/pid/136/8340.html

## Position on Bitcoin Quantum Threat
**Urgency level:** Medium (technical engagement, not alarmist)
**Summary:** Ruffing takes the quantum threat seriously enough to publish rigorous cryptographic research on it. His 2025 paper demonstrated that Taproot script-path spends remain post-quantum secure, providing a formal foundation for Bitcoin's quantum migration strategy. He is engaged in the technical solution space without being alarmist about timelines.

## Key Writings & Talks
- [2025-07-17] "The Post-Quantum Security of Bitcoin's Taproot as a Commitment Scheme" — https://eprint.iacr.org/2025/1307 — Proved Taproot script-path spends are post-quantum secure with concrete security bounds
- [2025-08-01] Bitcoin Optech Newsletter #365 coverage — https://bitcoinops.org/en/newsletters/2025/08/01/ — Community discussion of the paper's implications

## Notable Quotes
> "Taproot, when restricted to script-path spends, is post-quantum secure." — eprint paper, July 2025

> [On security bounds]: "A quantum attacker needs to perform at least 2^81 evaluations of SHA256 to create a Taproot output and be able to open it to an unexpected Merkle root with probability 1/2." — eprint paper, July 2025

## Engagement with BIP-360
Ruffing's paper directly supports BIP-360's approach. BIP-360 proposes removing Taproot's keypath spend (which is quantum-vulnerable) and retaining only script-path spends. Ruffing's formal proof that script-path spends are post-quantum secure provides the cryptographic justification for this design. His work at Blockstream Research has been cited by Matt Corallo as part of the ongoing post-quantum Bitcoin work.

## Sources
- https://eprint.iacr.org/2025/1307
- https://bitcoinops.org/en/newsletters/2025/08/01/
- https://cointelegraph.com/news/bitcoin-quantum-resistant-bip-360-post-quantum-signatures-taproot
- https://github.com/real-or-random
- https://blog.blockstream.com/blockstream-research-the-focus/
