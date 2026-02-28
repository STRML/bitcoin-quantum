# Hybrid Approaches: Combining Classical and Post-Quantum Signatures

**Confidence shelf-life:** 2 years

A hybrid approach combines a classical signature scheme (ECDSA or Schnorr) with a post-quantum signature scheme in the same transaction. The transaction is valid only if both signatures verify. This provides "belt-and-suspenders" security: if the PQC scheme turns out to be broken (new cryptanalysis), classical ECDSA still protects the funds; if a quantum computer breaks ECDSA, the PQC scheme protects the funds.

## Why Hybrid?

### The Dual Risk

The Bitcoin community faces two opposing risks:

1. **Quantum computers break ECDSA**: If Bitcoin relies solely on ECDSA and quantum computers arrive, all funds are at risk.
2. **PQC schemes have undiscovered weaknesses**: Post-quantum schemes are newer and less battle-tested than ECDSA. Lattice-based schemes rely on algebraic hardness assumptions that have only been studied intensively since the 2010s. A cryptanalytic breakthrough could break them.

A hybrid scheme mitigates both risks simultaneously. An attacker would need to break **both** ECDSA (requires quantum computer) **and** the PQC scheme (requires cryptanalytic breakthrough) to steal funds. These are independent failure modes.

### Additional Motivation

- **Gradual transition**: Hybrid allows the ecosystem to gain confidence in PQC schemes while maintaining classical security as a safety net.
- **Regulatory/compliance**: Some standards bodies recommend hybrid approaches during the transition period (NIST's own migration guidance suggests this).
- **Backward compatibility**: Classical components maintain compatibility with existing tooling and analysis.

## Taproot Integration

Bitcoin's Taproot upgrade (activated November 2021) provides a natural framework for hybrid constructions through its two spending paths.

### Taproot Structure Recap

A Taproot output (P2TR) has two spending mechanisms:

1. **Key-path spend**: Spend using a single Schnorr signature on the "internal key." This is efficient (just a signature) but the internal key is exposed on-chain as part of the output (a 32-byte x-only public key). **Quantum-vulnerable**: a quantum computer that can solve the discrete log on elliptic curves can derive the private key from this exposed public key.

2. **Script-path spend**: Reveal a script leaf from a Merkle tree (MAST) committed in the output, and satisfy it. This can contain arbitrary script conditions. **Key observation**: The script tree root is hidden behind a hash until spending time.

### Hybrid via Script-Path

The most natural hybrid construction in Taproot:

- **Key-path**: Disabled or unused (to avoid quantum exposure of the internal key).
- **Script-path**: A Tapscript leaf that requires **both** a classical Schnorr signature **and** a PQC signature.

The Tapscript leaf could look like:
```
<schnorr_pubkey> OP_CHECKSIG
<pqc_commitment> OP_PQC_VERIFY  (hypothetical new opcode)
```

Or using hash-locked commitments to PQC signatures (no new opcodes):
```
<schnorr_pubkey> OP_CHECKSIG
OP_SIZE <expected_size> OP_EQUALVERIFY
OP_HASH256 <pqc_sig_hash> OP_EQUAL
```

### The Internal Key Problem

Even if the script-path uses hybrid verification, Taproot's internal key is still exposed. BIP 360 (P2MR) addresses this by **removing the key-path entirely**, committing only to the Merkle root of the script tree. This eliminates the quantum-vulnerable internal key.

## BIP 360: Pay-to-Merkle-Root (P2MR)

### Overview

BIP 360, authored by Hunter Beast, Ethan Heilman, and Isabel Foxen Duke, was merged into the official BIP repository on February 11, 2026. It proposes a new output type that serves as the foundation for post-quantum Bitcoin transactions.

### How P2MR Works

P2MR operates like Taproot (P2TR) but **without the internal public key**:

- Commits directly to the Merkle root of a Tapscript tree
- No key-path spend (no exposed public key)
- Every spend must reveal a script leaf and Merkle proof
- Full Tapscript (BIP 342) compatibility: leaf versions, control blocks, annex data — minus the internal key

### Hybrid Capability

P2MR's script tree can contain leaves with mixed signature requirements:

- **Leaf 1**: Classical Schnorr signature (fast, small, for everyday use while quantum is distant)
- **Leaf 2**: PQC signature (ML-DSA, FN-DSA, or SLH-DSA)
- **Leaf 3**: Hybrid — both classical + PQC required
- **Leaf 4**: Multisig combining classical and PQC signers

This flexibility allows users to choose their security/cost trade-off per transaction. Public keys are hidden behind the Merkle tree hash until the moment of spending.

### What BIP 360 Does NOT Do

- Does not introduce new signature schemes or opcodes
- Does not specify which PQC algorithms to use
- Is designed as a **foundation** for follow-on soft forks that add PQC signature verification

### Supported PQC Candidates (Proposed)

The BIP 360 authors and related proposals envision support for:
- **ML-DSA** (FIPS 204): Primary candidate due to standardization maturity and implementation simplicity
- **SLH-DSA** (FIPS 205): Most conservative security assumptions
- **FN-DSA** (FIPS 206): Most compact, pending standardization

### Block Size Impact

P2MR itself adds modest overhead (removing the 32-byte internal key, but adding Merkle proof). The real block size impact depends on the PQC scheme used in the script leaves:

| Spend Type | Estimated Size | vs Current P2TR |
|------------|---------------|-----------------|
| P2MR + Schnorr only | ~similar | ~1x |
| P2MR + ML-DSA-44 | ~4 KB | ~10x |
| P2MR + FN-DSA-512 | ~1.6 KB | ~4x |
| P2MR + SLH-DSA-128s | ~8.5 KB | ~20x |
| P2MR + Schnorr + ML-DSA (hybrid) | ~4.1 KB | ~10x |

### Status and Controversy

The proposal has generated significant debate:

- **Proponents**: BIP 360 is a necessary first step; quantum threat timeline (2030–2040) requires action now given Bitcoin's slow consensus process.
- **Critics**: Removing key-path spend sacrifices Taproot's privacy benefits (all spends looked identical with key-path). P2MR spends always reveal a script, reducing anonymity set.
- **Fee impact**: PQC signatures are much larger, meaning higher transaction fees. Some see this as an implicit tax on security.

## Signature Aggregation in Post-Quantum Setting

### The Classical Aggregation Advantage

One of Schnorr signatures' key properties is linear aggregation. MuSig2 allows `n` signers to produce a single 64-byte aggregate signature. This is critical for Bitcoin's multisig efficiency and privacy.

### PQC Aggregation: Current State

Post-quantum signature aggregation is an active research area with no production-ready solutions:

**Lattice-based (MuSig-L)**: A lattice-based multi-signature scheme achieving multi-signature functionality with a single-round online phase. Published in 2022, it demonstrates that lattice-based MuSig is theoretically possible. However:
- Not yet standardized
- Larger aggregate signatures than classical MuSig
- Interaction rounds differ from MuSig2's model
- Not integrated into any Bitcoin proposal

**Hash-based aggregation**: Hash-based signatures (SLH-DSA) do not natively support aggregation. The most promising approach uses post-quantum SNARKs (pqSNARKs) to aggregate multiple hash-based signatures into a single compact proof. This is being researched primarily for Ethereum's validator set but applies to Bitcoin as well. However:
- pqSNARK-based aggregation is computationally expensive
- Proof generation takes seconds to minutes
- Not suitable for low-latency transaction signing

**FALCON aggregation**: Research into aggregating FALCON signatures using the LaBRADOR lattice-based proof system shows promise for compact aggregate signatures, but remains academic.

### Implications for Bitcoin

The lack of efficient PQC signature aggregation means:

1. **Multisig transactions get much larger**: With ECDSA/Schnorr, a 3-of-5 multisig can use MuSig to produce a single 64-byte signature. With ML-DSA, it would require 3 × 2,420 = 7,260 bytes (or a new aggregation scheme).
2. **CoinJoin and collaborative transactions**: These rely on many independent signatures fitting in a block. PQC signatures make CoinJoin much more expensive.
3. **Lightning Network**: Channel updates require rapid signature exchange. PQC signature sizes increase bandwidth requirements.

This is a significant unsolved problem for Bitcoin's PQC transition.

## Specific Hybrid Proposals

### Adam Back's Hash-Based Proposal

Adam Back (Blockstream CEO, Hashcash inventor) proposed a hash-based signature scheme for Bitcoin where security relies solely on hash function assumptions — similar to the ones already used in Bitcoin's design (SHA-256, RIPEMD-160). This approach would:
- Avoid lattice assumptions entirely
- Use hash functions Bitcoin already trusts
- Accept the larger signatures as the cost of maximum conservatism

### Hybrid Commit-Delay-Reveal

An alternative hybrid approach where:
1. User commits to a transaction hash (small, quantum-safe commitment)
2. After a delay period (e.g., 10 blocks), reveals the full transaction with classical signature
3. If the quantum adversary tries to steal funds, they can't produce a valid commitment before the original user

This doesn't require PQC signatures at all — just hash commitments — but adds latency and complexity.

### WOTS-Tree (ePrint 2026/374)

A proposal organizing independent WOTS+ key pairs under a binary Merkle tree (an XMSS instantiation) with parameters optimized for Bitcoin. The key innovation: deterministic state recovery by scanning the blockchain for spent UTXOs, addressing the statefulness problem of XMSS without requiring SPHINCS+'s overhead.

## Block Size Impact of Hybrid Approaches

The fundamental tension: hybrid signatures are **additive** — you pay the cost of both the classical and PQC signatures.

| Approach | Total Overhead per Input | Notes |
|----------|------------------------|-------|
| Classical Schnorr only | ~65 B | Current |
| ML-DSA-44 only | ~3,732 B | PQC only, no classical fallback |
| FN-DSA-512 only | ~1,563 B | PQC only, most compact |
| Schnorr + ML-DSA-44 (hybrid) | ~3,797 B | Both required |
| Schnorr + FN-DSA-512 (hybrid) | ~1,628 B | Both required, most practical hybrid |
| Schnorr + SLH-DSA-128s (hybrid) | ~7,953 B | Both required, most conservative |

The hybrid overhead is only marginally larger than PQC-only (adding ~65 bytes for Schnorr), so the security benefit far outweighs the size cost.

## Key Takeaway

Hybrid approaches are the pragmatic path forward for Bitcoin's quantum transition. BIP 360 (P2MR) provides the structural foundation by removing Taproot's quantum-vulnerable key-path while preserving script flexibility. The actual PQC algorithm choice (ML-DSA, FN-DSA, or SLH-DSA) will come in follow-on soft forks. The main open problem is signature aggregation — without a PQC equivalent of MuSig, multisig and collaborative transactions face significant scalability penalties.

## Sources

- BIP 360: Pay-to-Merkle-Root (P2MR). Hunter Beast, Ethan Heilman, Isabel Foxen Duke. Merged February 2026.
- bip360.org — Official BIP 360 documentation.
- Project Eleven Blog: "A look at post quantum proposals for Bitcoin."
- MuSig-L: "Lattice-Based Multi-signature with Single-Round Online Phase." CRYPTO 2022.
- ePrint 2026/374: WOTS-Tree: Merkle-Optimized Winternitz Signatures for Post-Quantum Bitcoin.
- JBBA: "Hybrid Post-Quantum Signatures for Bitcoin and Ethereum: A Protocol-Level Integration Strategy."
