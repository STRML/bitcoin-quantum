# Migration Strategies: Moving Bitcoin to Post-Quantum Security

**Confidence shelf-life:** 2 years

The hardest problem in Bitcoin's quantum transition is not choosing an algorithm — it is migrating existing coins. Approximately 25% of all Bitcoin (by some estimates 4–10 million BTC) has exposed public keys on-chain, making it vulnerable the moment a sufficiently powerful quantum computer exists. The question of what to do about these coins — especially Satoshi Nakamoto's estimated ~1 million BTC — is deeply political and may prove more difficult than any technical challenge.

## The Exposure Landscape

### P2PK (Pay-to-Public-Key) — Highest Risk

The earliest Bitcoin transactions (2009–2012) used P2PK, which embeds the full public key directly in the output script:

```
ScriptPubKey: <pubkey> OP_CHECKSIG
```

The public key is visible on the blockchain **from the moment the output is created** — not just when it's spent. A quantum adversary can:
1. Scan the blockchain for P2PK outputs
2. Extract the public key
3. Derive the private key using Shor's algorithm
4. Spend the coins

**No spending transaction is required to expose the key.** These coins are sitting targets.

Estimated exposure: ~1.7 million BTC in P2PK outputs, including approximately 1 million BTC attributed to Satoshi Nakamoto.

### P2PKH / P2SH / P2WPKH — Medium Risk

Modern address types hash the public key (using RIPEMD-160(SHA-256(pubkey))):

```
ScriptPubKey: OP_DUP OP_HASH160 <pubkey_hash> OP_EQUALVERIFY OP_CHECKSIG
```

The public key is only revealed when the output is **spent** (in the input script or witness). This means:
- **Unspent outputs** to fresh addresses are quantum-safe (key is hashed, not exposed)
- **Spent-from addresses** (where the key has been revealed in a prior transaction) are vulnerable
- **Address reuse** is the main danger: if any transaction has spent from an address, the public key is exposed for all remaining outputs to that address

Estimated exposure: Millions of additional BTC in addresses that have been spent from at least once.

### P2TR (Taproot) — Exposed by Design

Taproot outputs include a 32-byte x-only public key directly in the output:

```
ScriptPubKey: OP_1 <32-byte-tweaked-pubkey>
```

This key is exposed from output creation (like P2PK). While Taproot's script-path spend doesn't necessarily reveal the internal key, the output itself does. All Taproot UTXOs are quantum-vulnerable by design.

### Summary of Exposure

| Address Type | Key Exposed | When Exposed | Quantum Risk |
|-------------|------------|--------------|--------------|
| P2PK | Full pubkey | At output creation | **Immediate** |
| P2PKH (unused) | Hash only | Never (if not spent from) | Safe |
| P2PKH (reused) | Full pubkey | At first spend | Exposed |
| P2WPKH (unused) | Hash only | Never (if not spent from) | Safe |
| P2TR | Tweaked pubkey | At output creation | **Immediate** |

## Migration Options

### Option 1: Voluntary Migration (No Deadline)

**Mechanism**: Introduce a new quantum-resistant address type (e.g., P2MR from BIP 360). Users voluntarily move their coins to new addresses at their own pace.

**Advantages**:
- Minimal disruption
- Respects property rights and user autonomy
- No contentious hard/soft fork required (beyond adding the new address type)
- Users choose their own security/fee trade-off

**Disadvantages**:
- Many users will not migrate (lost keys, inactive wallets, ignorance, laziness)
- P2PK coins with lost keys (including Satoshi's) **cannot** be migrated by anyone
- Creates a permanent class of quantum-vulnerable coins
- Does not solve the "quantum steal" problem for unmigrated coins

**Estimated migration rate**: History suggests voluntary migration is slow. Years after SegWit activation (2017), a significant fraction of transactions still used legacy formats. Post-quantum migration would likely be even slower given the perceived remoteness of the quantum threat.

### Option 2: Mandatory Migration with Sunset (QRAMP)

**Mechanism**: Quantum-Resistant Address Migration Protocol (QRAMP), proposed by Agustin Cruz on the Bitcoin-Dev mailing list in February 2025.

**How it works**:
1. Activate the new quantum-resistant address type
2. Set a deadline (block height) by which all coins must be moved to quantum-resistant addresses
3. After the deadline, ECDSA/Schnorr spending from legacy addresses becomes invalid
4. Coins not migrated become permanently unspendable

**QRAMP Timeline**:
- A grace period of several years (proposed ~5 years) from activation to sunset
- Wallet software would display warnings and facilitate migration
- Exchanges and custodians would be required to migrate customer funds

**Advantages**:
- Definitively solves the quantum vulnerability for all coins
- Creates urgency for migration
- Removes uncertainty about the security of the overall coin supply

**Disadvantages**:
- **Destroys coins with lost keys**: Any coins whose owners have lost their keys (dead, lost seed phrases, early miners who forgot about Bitcoin) become permanently unspendable. This could remove millions of BTC from circulation.
- **Seen as confiscation**: Many in the Bitcoin community view making existing coins unspendable as a form of confiscation, violating Bitcoin's core principle of inviolable property rights.
- **Consensus difficulty**: Requires a soft fork with overwhelming community support. Given the controversy, achieving consensus may be impossible.
- **The Satoshi problem** (see below)

### Option 3: QBIP — Phased Sunset with Recovery Path

**Mechanism**: The QBIP proposal (qbip.org) expands on QRAMP with a multi-phase approach:

**Phase A (~3 years post-activation)**: Blocks new transactions sending funds to quantum-vulnerable address types. Users must migrate to P2QRH (quantum-resistant hash) addresses. Legacy scripts can only receive from other legacy scripts.

**Phase B (~5+ years post-activation)**: All ECDSA/Schnorr spending transactions become invalid network-wide. Quantum-vulnerable UTXOs become permanently unspendable.

**Phase C (conditional, future)**: A potential hard fork allowing recovery of unmigrated legacy UTXOs through zero-knowledge proofs of BIP-39 seed phrase knowledge. This would let users prove key ownership without revealing the key on-chain, pending further research.

**Key difference from QRAMP**: Phase C offers a potential recovery path, making the sunset less permanently destructive.

### Option 4: Do Nothing

**Mechanism**: Take no action regarding existing coins. Only introduce quantum-resistant addresses for new coins.

**Rationale**: The quantum threat is uncertain (may be decades away or never materialize for Bitcoin-relevant key sizes). Any intervention sets a dangerous precedent for changing Bitcoin's rules around existing coins.

**Advantages**:
- No contentious protocol changes
- Preserves the principle that the protocol never retroactively changes spending rules
- If quantum computers are far off, there's time to decide later

**Disadvantages**:
- If quantum computers arrive, exposed coins are immediately stealable
- Creates a "quantum gold rush" where the first quantum computer operator can steal billions in BTC
- Uncertainty about coin supply (are Satoshi's coins "safe" or "stealable"?) undermines economic stability

### Option 5: Incentivized Migration

**Mechanism**: Provide economic incentives for migration without making it mandatory.

**Possible incentives**:
- **Fee discounts** for transactions from quantum-resistant addresses
- **Priority in block inclusion** for migration transactions
- **Miner incentives** to include migration transactions at reduced fees
- **Time-locked bonuses**: Coins migrated before a deadline receive a small subsidy (e.g., from a community fund or through inflation)

**Advantages**: Encourages migration without coercion. Compatible with voluntary approach.

**Disadvantages**: Does not solve the lost-key problem. Incentives may be insufficient to motivate action.

## The Satoshi Coins Problem

This is the most politically charged aspect of Bitcoin's quantum transition.

### The Facts

- Approximately 1 million BTC are attributed to Satoshi Nakamoto based on Patoshi pattern analysis
- These coins are in P2PK format (public keys directly exposed)
- They have never been spent since mining (2009–2010)
- Satoshi has been inactive since 2011
- Current value: approximately $80–100 billion (depending on BTC price)

### The Dilemma

**If Bitcoin does nothing**: A quantum computer could steal Satoshi's coins. Someone would suddenly control ~5% of all Bitcoin supply, with massive market and governance implications.

**If Bitcoin freezes/burns them**: This is seen by many as confiscation — the protocol retroactively declaring someone's coins unspendable. This violates Bitcoin's property rights guarantee: "if you hold the keys, the coins are yours."

**If Bitcoin requires migration**: Satoshi (presumably) cannot migrate because they are either dead, have lost the keys, or have chosen not to participate in Bitcoin governance. The coins would become unspendable under any sunset proposal.

### Community Positions

**"Let them be stolen"**: Some argue that quantum theft is simply the free market at work. If you don't protect your coins, you lose them. This maintains the principle that the protocol doesn't intervene in individual outcomes.

**"Freeze/burn them"**: Some argue that letting a quantum attacker steal 1 million BTC is worse than rendering them unspendable. Frozen coins effectively become a permanent deflation event — benefiting all other holders.

**"Do nothing and hope"**: Some believe the quantum threat is overstated or sufficiently distant that the community will have time to build consensus when it's more urgent.

**"This is really about Satoshi"**: Critics note that the sunset debate is partially a proxy war over whether Satoshi's coins should remain spendable. Some want them burned regardless of quantum risk; others see any intervention as an attack on Bitcoin's credibility as censorship-resistant money.

### The Precedent Problem

Any action on Satoshi's coins sets a precedent. If the protocol can render coins unspendable for "security reasons," what stops it from doing so for other reasons (sanctions, legal orders, governance disputes)? This precedent concern is why many Bitcoin maximalists oppose any form of mandatory migration.

Conversely, if the protocol allows quantum theft of billions in BTC, the resulting market chaos could damage Bitcoin's credibility more than a controversial soft fork.

There is no clean answer.

## "Harvest Now, Decrypt Later" in the Bitcoin Context

### The Concept

"Harvest Now, Decrypt Later" (HNDL) is a strategy where adversaries collect encrypted data today to decrypt it later when quantum computers become available. The US Federal Reserve published an analytical paper on this in September 2025.

### Bitcoin-Specific Analysis

HNDL is **less relevant** for most Bitcoin usage than for traditional encrypted communications:

- **Bitcoin transactions are not encrypted**: Transaction data is public. The "secret" is the private key, not the transaction content.
- **Key rotation mitigates HNDL**: If a user sends all funds to a new address (one they've never spent from), the old public key is irrelevant. There's nothing to "harvest" for unspent outputs with hashed keys.
- **One-time address use**: Bitcoin best practice is to use each address only once. With proper hygiene, the public key is only exposed briefly during the spending transaction's propagation and confirmation (~10 minutes to 1 hour).

### Where HNDL IS Relevant

- **P2PK outputs**: Public keys have been exposed since 2009. An adversary has already "harvested" them.
- **P2TR outputs**: Tweaked public keys are exposed from output creation. Already harvestable.
- **Address reuse**: Any address that has been spent from has its public key permanently recorded on the immutable blockchain.
- **Mempool observation**: An adversary monitoring the mempool can see public keys in spending transactions before confirmation. With a sufficiently fast quantum computer, they could extract the private key and submit a competing transaction (a "quantum front-running attack"). This requires a quantum computer fast enough to break ECDSA within the ~10 minute block interval — a much higher bar than offline attacks on P2PK.

### Federal Reserve Conclusion

The Fed's 2025 paper concludes that even timely adoption of post-quantum cryptography will not shield historical data because blockchains are immutable. All public keys ever exposed on Bitcoin's blockchain will remain there permanently, harvestable at any future time.

## Migration Timeline Reality

### How Long Does Bitcoin Protocol Change Take?

Historical precedent for major protocol changes:

| Change | Proposal | Activation | Duration |
|--------|----------|-----------|----------|
| SegWit | BIP 141 (Dec 2015) | Aug 2017 | ~20 months |
| Taproot | BIP 340/341 (Jan 2020) | Nov 2021 | ~22 months |

These were relatively uncontroversial changes. The block size debate (2015–2017) took 2+ years and split the community, ultimately resulting in a chain fork (Bitcoin Cash).

A quantum migration soft fork that makes existing coins unspendable would be **far more controversial** than SegWit or Taproot. Realistic timeline:

- **BIP development and review**: 1–2 years (BIP 360 is already in progress)
- **Community consensus building**: 2–5 years (possibly never, if the sunset provision remains)
- **Implementation and testing**: 1–2 years
- **Activation signaling**: 6–12 months
- **Migration grace period**: 3–5 years
- **Total**: 7–14 years from proposal to sunset enforcement

This collides with quantum computing timelines. If a cryptographically-relevant quantum computer arrives in 2035–2040 (per optimistic industry roadmaps), Bitcoin needs to start the migration process by 2025–2030 at the latest.

### The Urgency Paradox

When the threat is distant, the community lacks urgency to act. When the threat is imminent, there isn't enough time for Bitcoin's slow consensus process. This creates a window problem where action is most needed but least politically feasible.

## Recommended Reading on Migration

- **BIP 360**: Pay-to-Merkle-Root (P2MR) — the structural foundation for post-quantum addresses.
- **QRAMP proposal**: Agustin Cruz's mandatory migration draft (Bitcoin-Dev mailing list, Feb 2025).
- **QBIP (qbip.org)**: Multi-phase sunset with ZK recovery path.
- **Project Eleven Blog**: Analysis of quantum vulnerability by address type.
- **CoinDesk**: "To Freeze or Not to Freeze: Satoshi and the $440 Billion in Bitcoin Threatened by Quantum Computing" (Feb 2026).

## Key Takeaway

The migration problem is fundamentally a governance problem, not a technical one. The cryptographic tools exist (or will exist soon). The question is whether Bitcoin's decentralized governance process can reach consensus on a change that makes some existing coins unspendable — particularly when those coins include the founder's holdings. Every option involves painful trade-offs: do nothing and risk quantum theft, mandate migration and risk precedent-setting confiscation, or try voluntary migration and accept that billions in BTC will remain permanently vulnerable. The community has not yet converged on an answer, and time is running out to implement one.

## Sources

- QRAMP Proposal: Agustin Cruz, Bitcoin-Dev mailing list (February 2025).
- QBIP: "Post Quantum Migration and Legacy Signature Sunset" (qbip.org).
- CoinDesk: "To Freeze or Not to Freeze: Satoshi and the $440 Billion in Bitcoin Threatened by Quantum Computing" (February 2026).
- Project Eleven Blog: "Quantum vulnerability of Bitcoin addresses."
- Federal Reserve: "Harvest Now, Decrypt Later: Examining Post-Quantum Cryptographic Threats" (September 2025).
- BIP 360: Pay-to-Merkle-Root. Hunter Beast, Ethan Heilman, Isabel Foxen Duke (February 2026).
- Bitcoinist: "Bitcoin Devs Propose Sunset For Quantum-Vulnerable Addresses" (July 2025).
