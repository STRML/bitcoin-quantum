# Other Quantum-Related Bitcoin Proposals

**Last updated:** 2026-02-28
**Confidence shelf-life:** 3 months

## 1. QRAMP — Quantum-Resistant Address Migration Protocol

**Author:** Agustin Cruz
**Date:** February 2025
**Status:** Informal draft proposal (no BIP number assigned)
**Mailing list:** https://groups.google.com/g/bitcoindev/c/8PM6iZCeDMc

### Summary
QRAMP proposes a **mandatory migration period** after which spending from legacy ECDSA-based addresses becomes invalid. After a specified block height, nodes would reject transactions from addresses using ECDSA cryptography. This forces proactive migration to quantum-resistant addresses.

### Key Details
- Requires a **hard fork** (incompatible with older node versions)
- Sets a hard migration deadline enforced by consensus rules
- Includes script interpreter modifications and wallet software updates
- After the deadline, unmigrated funds become permanently unspendable — effectively burned

### Controversy
Extremely contentious. Critics argue:
- Alters Bitcoin's supply by burning unmigrated coins
- Dormant wallets (including Satoshi's ~1.1M BTC) would be lost
- Violates Bitcoin's property rights ethos
- Requires hard fork, which Bitcoin community strongly resists
- Premature — quantum threat timeline uncertain

### Community Response
17+ messages on bitcoin-dev with participation from Dustin Ray, Hunter Beast, Pieter Wuille, Michal Kolesar, and others. No consensus to move forward.

---

## 2. BIP-347: OP_CAT in Tapscript

**Authors:** Ethan Heilman, Armin Sabouri
**Status:** Draft BIP (assigned number)
**BIP text:** https://bips.dev/347/

### Summary
Reintroduces OP_CAT as a tapscript opcode by redefining OP_SUCCESS126. While primarily a general-purpose opcode, OP_CAT is partially motivated by enabling **post-quantum Lamport signatures** in Bitcoin transactions.

### Quantum Relevance
- Lamport signatures require only hashing and concatenation — OP_CAT enables this
- Developer Conduition demonstrated **Winternitz One-Time Signatures (WOTS)** using OP_CAT at ~2000 vbytes per input
- Provides a quantum-resistant signing path without new consensus-level PQC opcodes
- Could serve as a "bridge" solution before dedicated PQC opcodes are deployed

### Key Limitation
- Lamport/WOTS signatures are one-time use — address reuse breaks security
- Large signature sizes (~2000 vbytes) create significant block space pressure
- Requires OP_CAT soft fork activation first (itself controversial)

---

## 3. Quantum-Safe Taproot (Disable Key-Path Spending)

**Proposed by:** Matt Corallo and others
**Status:** Discussion / conceptual proposal
**Forum:** https://delvingbitcoin.org/t/proposing-a-p2qrh-bip-towards-a-quantum-resistant-soft-fork/956

### Summary
Rather than creating new address formats, disable key-spending on P2TR addresses via soft fork and use reserved `OP_SUCCESS` opcodes for post-quantum validation in script-path spends. Reuses existing Taproot infrastructure entirely.

### Approach
1. Users embed SLH-DSA (SPHINCS+) script branches in their Taproot trees today
2. Continue using normal Schnorr key-path spends
3. When quantum threat materializes, soft fork disables Schnorr key-path globally
4. All spending forced through script paths (where PQC branches exist)
5. New opcode `OP_SLHDSA` validates post-quantum signatures

### Pros
- No changes needed today for proactive users
- Only requires new opcode, not entirely new output type
- Defers costs until quantum actually threatens ECC

### Cons
- Creates permanent fund loss for non-adopting wallets post-activation
- Governance concerns about forced protocol changes
- Significant fee increases for script-path spending

---

## 4. P2TRH — Pay to Taproot Hash

**Status:** Conceptual proposal
**Source:** https://blog.projecteleven.com/posts/a-look-at-post-quantum-proposals-for-bitcoin

### Summary
Replaces on-chain Taproot public key with `SHA-256(SHA-256(pubkey))` hash. Full key and Schnorr signature revealed only during spend transaction.

### Quantum Relevance
- Reduces quantum exposure window to the mempool-to-confirmation period
- Trivial implementation; reuses existing Taproot logic
- No new cryptographic primitives needed

### Limitations
- Vulnerable to "Just-In-Time" attacks during mempool phase
- Address reuse completely negates protection
- Does not solve fundamental quantum threat, only delays exposure

---

## 5. DASK — Digests as Secret Keys

**Proposed by:** Conduition
**Date:** October 2024
**Forum:** https://delvingbitcoin.org/t/proposing-a-p2qrh-bip-towards-a-quantum-resistant-soft-fork/956

### Summary
Embeds hash-based signature keys within existing secp256k1 addresses, deferring consensus changes until quantum threats materialize. The key insight: "we don't need any consensus or scaling changes today."

### Approach
- Users derive hash-based key material from their existing seed phrases
- Embed commitments in existing address structures
- When quantum threat emerges, activate validation of the hash-based keys
- No immediate protocol changes needed

---

## 6. Commit/Reveal Schemes (Multiple Variants)

**Status:** Conceptual / discussion stage
**Source:** https://blog.projecteleven.com/posts/a-look-at-post-quantum-proposals-for-bitcoin

### Variant A — Helper UTXO Method
Uses tiny post-quantum helper output paired with hashed-key UTXO. Commitment transaction embeds SHA256 of future PQ signature.

### Variant B — Pre-emptive Poison-Pill
Users build/sign all recovery transactions immediately. Publishes only Merkle root in OP_RETURN today (zero consensus changes). Soft fork later imposes delays on uncommitted spends.

### Variant C — Fawkescoin (Guy Fawkes Signatures)
Three-part commitment via OP_RETURN. "First-seen" rule prevents attacker replacement. Triggers on "proof-of-quantum-computer" soft fork.

### Shared Pros
- Zero consensus changes needed today (Variants B and C)
- Privacy-preserving; Merkle roots do not reveal controlled UTXOs
- Structured upgrade paths for early adopters

### Shared Cons
- Entirely dependent on never revealing ECC keys before commitment
- Requires pre-signed transaction management
- Reorg vulnerability between commitment and spend

---

## 7. Non-Interactive Transaction Compression (NTC) via STARKs

**Proposed by:** Abdelhamid Bakhta and others
**Status:** Speculative / research stage

### Summary
Compresses all post-quantum signatures in a block into a single STARK cryptographic proof. Would dramatically reduce on-chain PQC signature footprint to ~76 bytes per transaction.

### Key Numbers
- Could scale throughput from ~7 tx/s to ~87 tx/s with PQC signatures
- Creates natural cost differential favoring payments over data storage

### Limitations
- STARK proof generation computationally intensive and unproven for Bitcoin
- Requires new transaction formats and full-node verification logic
- Introduces novel ZK cryptography dependencies
- Highly speculative

---

## 8. BitcoinQS Layer-2

**Proposed by:** 0xfffffffa
**Status:** Conceptual
**Forum:** Delving Bitcoin

### Summary
A parallel L2 blockchain using ML-DSA/Dilithium, functioning as a backup consensus system. Would become the primary chain if L1 is compromised by quantum attacks.

### Objection
Pieter Wuille noted that L2 quantum resistance cannot protect L1 UTXOs: "The currency cannot maintain value" when L1 remains vulnerable.

---

## 9. Hash-Based Signatures Research (Blockstream)

**Authors:** Mikhail Kudinov, Jonas Nick (Blockstream Research)
**Date:** December 2025
**Paper:** https://eprint.iacr.org/2025/2203
**Status:** Academic research

### Summary
Investigates optimized hash-based signature schemes (SPHINCS+ variants) for Bitcoin. Achieves significant size improvements over standardized SLH-DSA by applying optimizations and limiting signatures per public key.

### Key Results
- With optimizations (WOTS+C, FORS+C, PORS+FP) and 2^40 signature bound: 4036 bytes
- With 2^30 signature bound: 3440 bytes
- With 2^20 signature bound: 3128 bytes
- Security relies solely on hash function assumptions (familiar territory for Bitcoin)

### Relevance
Provides the cryptographic foundation for whatever PQC signature scheme BIP-360 follow-up BIPs eventually specify. Adam Back has advocated for hash-based signatures as the preferred PQC path for Bitcoin.

---

## 10. Draft BIP for Destroying Quantum-Insecure Bitcoins

**Proposed by:** Agustin Cruz (same author as QRAMP)
**Date:** 2025
**Status:** Informal discussion

### Summary
A more aggressive variant that would explicitly destroy (burn) bitcoins held in quantum-vulnerable addresses after a deadline. Even more controversial than QRAMP — direct supply alteration.

---

## 11. Recovery/Migration Proposals

**Status:** Discussion stage (2025)
**Source:** Bitcoin Optech

Two proposals for enabling existing coins to be recovered post-quantum:
1. Holders ensure wallets have hashed secrets
2. Disable elliptic curve signatures when quantum threat is imminent
3. Enable quantum-secure signature schemes
4. Enable recovery proposals for committed UTXOs

Jameson Lopp initiated discussions on how quantum-vulnerable coins should be handled.

## Sources

- https://groups.google.com/g/bitcoindev/c/8PM6iZCeDMc
- https://bips.dev/347/
- https://delvingbitcoin.org/t/proposing-a-p2qrh-bip-towards-a-quantum-resistant-soft-fork/956
- https://blog.projecteleven.com/posts/a-look-at-post-quantum-proposals-for-bitcoin
- https://bitcoinops.org/en/topics/quantum-resistance/
- https://eprint.iacr.org/2025/2203
- https://conduition.io/cryptography/quantum-hbs/
- https://bitcoinops.org/en/newsletters/2025/12/19/
