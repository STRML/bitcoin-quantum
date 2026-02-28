# Bitcoin Developer Mailing List & Forum Discussions on Quantum Resistance

**Confidence shelf-life:** 6 months

## Overview

Developer discussion of quantum resistance was nearly silent from 2018-2024, then exploded in 2025. The share of bitcoindev mailing list messages discussing quantum resistance has consistently remained above 10% since June 2025. The first Quantum Bitcoin Summit was held in San Francisco on July 17-18, 2025, with 80 handpicked attendees including researchers, developers, and policy analysts.

## Key Mailing List Threads

### 1. "Proposing a P2QRH BIP towards a quantum resistant soft fork" (June 2024)

**Platform:** bitcoindev mailing list, cross-posted to Delving Bitcoin
**URL:** https://groups.google.com/g/bitcoindev/c/Aee8xKuIC2s
**Delving Bitcoin:** https://delvingbitcoin.org/t/proposing-a-p2qrh-bip-towards-a-quantum-resistant-soft-fork/956

**Author:** Hunter Beast (cryptoquick)

**Proposal:** BIP-360 (Pay to Quantum Resistant Hash / P2QRH) -- a soft fork introducing quantum-resistant address types using PQC signature algorithms (FALCON, ML-DSA/Dilithium).

**Key argument:** "Bitcoin development and activation is slow, so it's important that those with low time preference start discussing this as a serious possibility sooner rather than later."

**Participants and positions:**
- **cryptoquick (Hunter Beast):** Advocated for proactive preparation; proposed new SegWit v3 output type committing to a Merkle root of hidden script tree, with no public key on-chain until spend time.
- **conduition (October 2024):** Cautioned against rushing; proposed "Digests as Secret Keys" (DASK) framework using hash-based signatures as an emergency fallback. Preferred delaying standardization until cryptographic science matured.
- **sipa (Pieter Wuille, February 2025):** Challenged the approach, questioning how individual quantum-safe outputs help if millions of vulnerable outputs remain spendable. Argued the proposal lacked substance without disabling Discrete Logarithm opcodes.
- **0xfffffffa (February 2025):** Presented Layer-2 alternative (BitcoinQS) using ML-DSA/Dilithium as a parallel chain that could become primary if quantum attacks occur.
- **vazertuche (February 2025):** Advocated gradual, non-disruptive strategy: embedding Lamport signature paths within existing Taproot addresses now, enabling quantum transitions without immediate consensus changes.

**Status:** BIP-360 received its BIP number. Near end of 2025, renamed to P2TSH (Pay to TapScript Hash) for generality.

### 2. "Changes to BIP-360 -- Pay to Quantum Resistant Hash (P2QRH)" (July 2025)

**Platform:** Delving Bitcoin
**URL:** https://delvingbitcoin.org/t/changes-to-bip-360-pay-to-quantum-resistant-hash-p2qrh/1811
**Date:** July 7-19, 2025

**Key changes discussed:**
- Redesigned as script-spend-only Taproot (P2TR) without quantum-vulnerable key-spend paths
- PQ signatures moved to separate future BIP
- Uses SegWit version 3, creating addresses starting with "bc1r" (r for resistant)
- Commits directly to tapleaf merkle root, reusing Taproot infrastructure

**Participants and positions:**
- **EthanHeilman:** Advocated quantum-resistance branding and version 3 usage for user clarity -- users need to distinguish vulnerable (bc1p) from resistant (bc1r) addresses.
- **stevenroose:** Suggested renaming to "Pay-to-TapScript" (P2TSH), arguing quantum-focused naming could delay adoption. Noted broader utility beyond quantum.
- **sipa (Pieter Wuille):** Questioned whether the proposal was substantive enough without disabling classical signature opcodes.
- **moonsettler:** Engaged in technical discussion about implementation details.
- **cryptoquick:** Created PR implementing P2TSH rename as compromise.

**Core disagreements:**
1. Naming: quantum-resistance branding vs. generic TapScript naming
2. Whether to disable classical signature schemes within P2QRH scripts
3. Whether quantum-safe outputs should coexist with vulnerable alternatives or require mandatory migration

### 3. "A Post Quantum Migration Proposal" (July-August 2025)

**Platform:** bitcoindev mailing list
**URL:** https://groups.google.com/g/bitcoindev/c/uEaf4bj07rE
**gnusha mirror:** https://gnusha.org/pi/bitcoindev/CADL_X_cgqHUOU6V9+GsEKz--ekxmgyYJwOg4BeLajAr_cTVN_g@mail.gmail.com/

**Author:** Jameson Lopp (co-authored with five other developers)
**Published:** July 14, 2025
**Website:** https://qbip.org/

**Proposal:** "Post-Quantum Migration and Legacy Signature Sunset" -- a phased retirement of all outputs protected by ECDSA and Schnorr signatures.

**Three phases:**
- **Phase A (3 years after P2QRH goes live):** Disallows sending funds to quantum-vulnerable addresses, forcing new coins toward quantum-safe scripts.
- **Phase B (2 years after Phase A):** Flag day when nodes reject transactions relying on ECDSA/Schnorr keys, rendering legacy outputs unspendable.
- **Phase C (optional):** Could enable owners who missed the deadline to recover funds via zero-knowledge proof of BIP-39 seed possession.

**Participants:**
- **Jameson Lopp:** Argued this is a necessary incentive mechanism -- "fail to upgrade and you will certainly lose access to your funds."
- **Saint Wenhao:** Discussed migration logistics.
- **Marc Johnson:** Praised the comprehensive proposal, acknowledged the quantum threat as existential.

**Status:** As of July 30, 2025, no formal BIP number. Remains in draft form under review.

### 4. "Proposal for Quantum-Resistant Address Migration Protocol (QRAMP)" (February-April 2025)

**Platform:** bitcoindev mailing list
**URL:** https://groups.google.com/g/bitcoindev/c/8PM6iZCeDMc
**gnusha mirror:** https://gnusha.org/pi/bitcoindev/CAJDmzYxJzFs=myecyMS6iJwSni1sDwUVq3kMnNGg=dK5kULRJg@mail.gmail.com/

**Author:** Agustin Cruz

**Proposal:** Mandatory migration -- a hard fork enforcing a deadline for moving funds from legacy ECDSA addresses to quantum-resistant ones. Unmigrated coins become unspendable.

**Criticism:**
- **Dustin Ray:** Called it "an extraordinary ask to void out a non-trivial part of the coin supply."
- Multiple participants raised concerns about dormant wallets, deceased holders, and lost keys.
- Seen as the most aggressive approach.

**Status:** Draft only, no BIP number. Community has not reached consensus.

### 5. "QSAVE -- Quantum Secure Asset Verification & Escrow" (August 2025)

**Platform:** bitcoindev mailing list
**URL:** https://gnusha.org/pi/bitcoindev/2gC13oDaC58JAFFSQ0qBve4whtVS0W5oVLNuxaWEfBFvYzTt_rHAhU6Asdb33xwK3mm6DZ6xuK83N8crsEdryPvxH5DaY6J1uRJXdiNg2TA=@proton.me/t/

**Author:** James T

**Proposal:** A "no burn" alternative -- a non-sovereign wealth fund providing protective custody for quantum-vulnerable BTC. Preserves 100% of principal for rightful owners while generated returns fund the protocol and public good.

**Key distinction:** Unlike binary approaches (burn vs. allow quantum theft), QSAVE introduces a custodial middle path. Could be implemented via hard fork or social consensus.

**Status:** Early discussion stage.

### 6. "Hash-Based Signatures for Bitcoin's Post-Quantum Future" (2025)

**Platform:** bitcoindev mailing list
**URL:** https://groups.google.com/d/msgid/bitcoindev/CAO3Pvs_cetTGP54zDzJJGRPeN7gXrRYGZZYk4mRYnhJQnwotdA@mail.gmail.com

Discussed hash-based signature approaches (SPHINCS+, XMSS) as conservative alternatives to lattice-based schemes, with focus on minimal cryptographic assumptions at the cost of larger signatures.

### 7. "Post Quantum Signatures and Scaling Bitcoin" (2025)

**Platform:** bitcoindev mailing list
**gnusha mirror:** https://gnusha.org/pi/bitcoindev/CAC3UE4K7AG96Njra3WSnt=1yPVZSnT7gktnwktaumPgOD0hU8Q@mail.gmail.com/

**Author:** Dustin Ray

Discussion of the tension between PQC signature sizes and Bitcoin's block space constraints. Lattice-based schemes (ML-DSA, FALCON) offer better size tradeoffs than hash-based schemes (SPHINCS+).

## Delving Bitcoin Threads

### Key Quantum-Related Threads on delvingbitcoin.org

1. **P2QRH Proposal** (June 2024 - ongoing): The primary technical discussion forum for BIP-360. See thread #1 above.
2. **Changes to BIP-360** (July 2025): Technical restructuring discussion. See thread #2 above.

Search URL: https://delvingbitcoin.org/search?q=quantum

## Quantum Bitcoin Summit (July 17-18, 2025, San Francisco)

**Venue:** Presidio Bitcoin's restored post-armory hall
**Attendees:** ~80 handpicked researchers, developers, industry leaders, policy analysts

**Key outcomes:**
- Jameson Lopp presented the "Post-Quantum Migration and Legacy Signature Sunset" proposal, crafted with five other developers
- Mapped realistic timeline, threat surface, and mitigation pathways
- General acknowledgment that migration could take 5-10 years
- No formal consensus reached, but catalyzed the surge in developer activity

**Reference:** https://bitcoinmagazine.com/technical/the-quantum-bitcoin-summit-a-grounded-look-at-the-issues

## Summary: State of Developer Discussion

| Aspect | Status |
|--------|--------|
| Activity level | Surging since mid-2025, after near-silence 2018-2024 |
| Formal proposals | BIP-360 (P2QRH/P2TSH), QRAMP, Lopp Migration BIP, QSAVE |
| Consensus on urgency | No -- ranges from "act now" to "20-40 years away" |
| Consensus on approach | No -- voluntary vs. mandatory, soft fork vs. hard fork |
| Consensus on Satoshi coins | No -- most contentious sub-debate |
| Consensus on PQC algorithm | No -- FALCON vs. ML-DSA vs. hash-based, or defer the choice |
| Key inflection point | Quantum Bitcoin Summit (July 2025) |
| Biggest blocker | Governance -- achieving 90%+ consensus for any approach |
