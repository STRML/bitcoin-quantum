# Key Personalities in the Bitcoin Quantum Debate

**Last updated:** 2026-02-28
**Confidence shelf-life:** 1 year

This directory profiles the major figures shaping the debate around quantum computing threats to Bitcoin and the proposals to address them.

## Summary Table

| Name | Urgency | Role |
|------|---------|------|
| Hunter Beast | High | BIP-360 lead author; primary quantum-resistance advocate |
| Ethan Heilman | High | BIP-360 co-author; 7-year migration timeline |
| Isabel Foxen Duke | High | BIP-360 co-author; technical communications |
| Nic Carter | High | Public alarm-raiser; VC at Castle Island Ventures |
| Tim Ruffing | Medium | Proved Taproot's PQ security as commitment scheme |
| Matt Corallo | Medium | Pragmatic two-step roadmap for PQ Bitcoin |
| Mark Webber | Medium | Key qubit requirement estimates (13M-317M) |
| Martin Roetteler | Medium | Foundational quantum ECDLP resource estimates |
| Gustavo Banegas | High (implied) | Quantum cryptanalysis of secp256k1; ECDLP challenges |
| Adam Back | Low | 20-40 year runway; dismisses urgency |
| Andrew Poelstra | Low | Taproot already adequate; avoids public debate |
| Pieter Wuille | Low | Acknowledges threat but no urgency |
| Peter Todd | Skeptic | Questions if quantum computers scale at all; NSA concerns |
| Luke Dashjr | Skeptic | "Quantum isn't a real threat"; other priorities |

---

## Bitcoin Core Developers

- **[Hunter Beast](hunter-beast.md)** — BIP-360 (P2MR) lead author; senior protocol engineer at MARA; primary advocate for quantum-resistant Bitcoin upgrades
- **[Pieter Wuille](pieter-wuille.md)** — Taproot author, libsecp256k1 co-author; acknowledges quantum risk but sees no urgency; estimated 7M BTC in exposed-key addresses
- **[Matt Corallo](matt-corallo.md)** — Chaincode Labs; outlined practical two-step approach to quantum-resistant Bitcoin; supportive of BIP-360 direction
- **[Peter Todd](peter-todd.md)** — Independent researcher; skeptical that quantum computers scale; warns about NSA backdoors in PQ cryptography
- **[Luke Dashjr](luke-dashjr.md)** — Core developer who explicitly dismisses quantum as "not a real threat"; prioritizes mining centralization
- **[Ethan Heilman](ethan-heilman.md)** — BIP-360 co-author; cryptographer (BU, Cloudflare); estimates 7 years for full PQ migration

## Blockstream Researchers

- **[Adam Back](adam-back.md)** — Blockstream CEO, Hashcash inventor; states quantum threat is 20-40 years away; dismisses urgency while supporting research
- **[Andrew Poelstra](andrew-poelstra.md)** — Blockstream research director; argues Taproot already provides adequate quantum resistance; avoids public quantum debate
- **[Tim Ruffing](tim-ruffing.md)** — Blockstream applied cryptographer; published formal proof of Taproot's post-quantum security as commitment scheme (2025)

## Academics & Technical Researchers

- **[Mark Webber](mark-webber.md)** — University of Sussex / Universal Quantum; lead author of key 2022 paper estimating 13M-317M qubits needed to break Bitcoin
- **[Gustavo Banegas](gustavo-banegas.md)** — Inria Saclay / Ecole Polytechnique; quantum cryptanalysis of ECDLP on secp256k1; ECDLP challenge ladder co-author
- **[Martin Roetteler](martin-roetteler.md)** — Microsoft Research; foundational 2017 paper on quantum resource estimates for elliptic curve discrete logarithms

## Other Notable Voices

- **[Isabel Foxen Duke](isabel-foxen-duke.md)** — StarkWare; BIP-360 co-author focused on technical communications
- **[Nic Carter](nic-carter.md)** — Castle Island Ventures partner; public alarm-raiser whose quantum warnings drew sharp pushback from developers

---

## Key Dynamics

**The urgency spectrum:** The debate ranges from "act now" (Hunter Beast, Heilman) through "it's coming but we have time" (Back, Corallo) to "not a real threat" (Todd, Dashjr). The technical middle ground (Ruffing, Corallo) appears to be winning: do the research, build the tools, but don't panic.

**BIP-360 coalition:** Hunter Beast (lead), Ethan Heilman, and Isabel Foxen Duke form the core authorship team. Matt Corallo is the most prominent Core developer actively supporting the direction.

**Blockstream's dual stance:** Adam Back publicly downplays urgency while his researchers (Ruffing, Poelstra) do foundational PQ security work. This creates an interesting tension where Blockstream simultaneously argues "not urgent" and publishes the most important PQ Bitcoin research.

**Academic inputs:** Webber (qubit estimates), Roetteler (circuit requirements), and Banegas (secp256k1 cryptanalysis) provide the quantitative foundation that both sides cite.
