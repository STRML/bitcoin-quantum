# Bitcoin Quantum Debate: Personalities Position Matrix

**Last updated:** 2026-02-28
**Confidence shelf-life:** 1 year

## Position Matrix

| Person | Role / Affiliation | Commercial Interest? | Urgency Level | Preferred Solution | Key Source URL |
|--------|-------------------|---------------------|---------------|-------------------|----------------|
| Hunter Beast | Senior Protocol Engineer, MARA; BIP-360 lead author | MARA employee (Bitcoin mining company) | High | BIP-360 (P2MR): remove quantum-vulnerable keypath spends, add PQ signature leaves | https://bip360.org/ |
| Ethan Heilman | Cryptographer, Cloudflare; BIP-360 co-author | Cloudflare researcher (internet security company) | High | BIP-360 + future PQ signature BIP; estimates 7-year migration | https://cointelegraph.com/magazine/bitcoin-7-years-upgrade-post-quantum-bip-360-co-author/ |
| Isabel Foxen Duke | Bitcoin Growth Lead, StarkWare; BIP-360 co-author | StarkWare (ZK-proof company) | High | BIP-360 (communications-focused advocacy) | https://starkware.co/blog/bitcoins-quantum-proposal-features-starkware-co-author/ |
| Nic Carter | Partner, Castle Island Ventures | VC investor in Bitcoin companies | High | No specific technical proposal; raises public alarm | https://unchainedcrypto.com/is-nic-carter-exaggerating-bitcoins-quantum-risk-yes-says-one-core-dev/ |
| Gustavo Banegas | Researcher, Inria Saclay / Ecole Polytechnique | Academic researcher | High (implied) | ECDLP challenge ladder for benchmarking quantum progress | https://arxiv.org/pdf/2508.14011 |
| Matt Corallo | Bitcoin Core contributor, Chaincode Labs | Chaincode Labs (Bitcoin research nonprofit) — low commercial interest | Medium | Two-step approach: (1) PQ key commitments, (2) disable legacy spends later | https://bitcoinist.com/bitcoin-2-steps-quantum-resistant-core-dev/ |
| Tim Ruffing | Applied Cryptographer, Blockstream Research | Blockstream (Bitcoin infrastructure company) — ECDSA-based products | Medium | Taproot script-path as PQ-secure foundation; formal proofs | https://eprint.iacr.org/2025/1307 |
| Mark Webber | Quantum Architect, Universal Quantum / Univ. Sussex | Universal Quantum (quantum hardware startup) | Medium | No Bitcoin-specific proposal; provides qubit estimates (13M-317M) | https://pubs.aip.org/avs/aqs/article/4/1/013801/2835275/ |
| Martin Roetteler | Principal Researcher, Microsoft Research | Microsoft Research (quantum computing investment) | Medium | No Bitcoin-specific proposal; provides ECDLP circuit resource estimates | https://eprint.iacr.org/2017/598.pdf |
| Adam Back | CEO, Blockstream; Hashcash inventor | Blockstream CEO (Bitcoin infrastructure company) — ECDSA-based products | Low | NIST-standardized PQ signatures (SLH-DSA) when needed; 20-40 year runway | https://cryptoslate.com/why-adam-backs-thinks-bitcoins-20-year-quantum-runway-matters-more-than-todays-headlines/ |
| Andrew Poelstra | Director of Research, Blockstream | Blockstream (Bitcoin infrastructure company) — ECDSA-based products | Low | Taproot already adequate via BIP-341 key hashing; no extra layers needed | https://gnusha.org/pi/bitcoindev/YFCygncy/hyxFRWz@camus/ |
| Pieter Wuille | Bitcoin Core Developer, Chaincode Labs | Chaincode Labs (Bitcoin research nonprofit) — low commercial interest | Low | Acknowledges problem; no specific proposal; governance is the bottleneck | https://cybernews.com/crypto/bitcoin-will-become-quantum-resistant-when-it-solves-a-human-problem/ |
| Peter Todd | Independent Protocol Researcher | Independent — no identified commercial stake | Skeptic | Hybrid classical+PQ cryptography (AND, not OR); warns against quantum-only | https://x.com/peterktodd/status/1975003328540238040 |
| Luke Dashjr | Bitcoin Core Developer | Independent — no identified commercial stake | Skeptic | No quantum-specific proposal; prioritizes mining centralization | https://www.coindesk.com/tech/2025/12/19/most-influential-luke-dashjr |

> **Commercial Interest?** Documents whether the person has a financial stake in their stated position. Presence of an interest doesn't invalidate their position — it's context for readers.

## Urgency Distribution

- **High:** 5 (Hunter Beast, Heilman, Foxen Duke, Nic Carter, Banegas)
- **Medium:** 4 (Corallo, Ruffing, Webber, Roetteler)
- **Low:** 3 (Back, Poelstra, Wuille)
- **Skeptic:** 2 (Todd, Dashjr)

## Solution Approaches

| Approach | Advocates |
|----------|-----------|
| BIP-360 (P2MR) — remove keypath, add PQ script leaves | Hunter Beast, Heilman, Foxen Duke, Corallo (supportive) |
| Taproot script-path already PQ-secure — formal proofs | Ruffing, Poelstra |
| NIST PQ standards (SLH-DSA etc.) — adopt when needed | Back |
| Hybrid classical + PQ (AND approach) | Todd |
| No Bitcoin-specific action needed now | Dashjr, Back, Wuille |
| Academic research / threat quantification | Webber, Roetteler, Banegas |

## Key Dynamics

- **Blockstream's dual stance:** Adam Back publicly dismisses urgency ("20-40 years") while his own researchers (Ruffing, Poelstra) produce the most important PQ Bitcoin security research -- Ruffing's 2025 Taproot PQ proof directly enables BIP-360's design. The institution simultaneously funds the solution and downplays the problem.
- **The BIP-360 coalition is small but growing:** The core authorship team (Hunter Beast, Heilman, Foxen Duke) now has Matt Corallo -- one of the most respected Core developers -- actively supporting the direction and framing it as a simple two-step process. This lends credibility that pure advocacy from outsiders like Nic Carter cannot.
- **The skeptic minority is influential but thin on alternatives:** Todd and Dashjr dismiss the threat entirely, but Todd's hybrid-cryptography position (classical AND quantum-resistant) is substantive and aligns with security best practice. Dashjr offers no quantum-specific counter-proposal.
- **Academics set the goalposts, not the agenda:** Webber (13M-317M qubits), Roetteler (~2,330 logical qubits for ECDLP), and Banegas (secp256k1 challenge ladder) provide the quantitative foundation both sides cite, but none advocate specific Bitcoin protocol changes. The gap between Roetteler's logical qubit count and Webber's physical qubit estimates (factoring in error correction) is itself a major source of timeline disagreement.
- **Everyone agrees on the hardest problem:** Across urgency levels, Wuille, Corallo, and even Back acknowledge the real bottleneck is governance and coordination -- getting Bitcoin's notoriously fractious community to agree on and activate a soft fork -- not the cryptography itself.
