# Hash-Based Signature Schemes for Bitcoin

**Confidence shelf-life:** 2 years

Hash-based signatures derive their security solely from the properties of cryptographic hash functions — specifically preimage resistance and second-preimage resistance. Unlike elliptic curve or RSA schemes, they make no number-theoretic hardness assumptions that quantum computers can break. This makes them the most conservative, best-understood family of post-quantum signatures.

## Lamport Signatures (1979)

The foundational one-time signature scheme, proposed by Leslie Lamport.

### How It Works

**Key generation**: Generate 256 pairs of random 256-bit numbers (512 values total). The private key is all 512 values. The public key is the hash of each value (512 hashes).

**Signing**: Hash the message to a 256-bit digest. For each bit of the digest, reveal one of the two corresponding private key values — the first value if the bit is 0, the second if the bit is 1. The signature is 256 revealed values.

**Verification**: Hash each revealed value and check it matches the corresponding public key hash. The bit position determines which half of the pair should match.

### Properties

| Property | Value |
|----------|-------|
| Signature size | ~8 KB (256 × 256 bits) |
| Public key size | ~16 KB (512 × 256 bits) |
| Private key size | ~16 KB (512 × 256 bits) |
| Security assumption | Hash preimage resistance only |
| Reusability | **One-time only** — reuse leaks ~50% of private key per signature |

### Bitcoin Relevance

Lamport signatures are primarily educational. The 8 KB signature alone is ~112x larger than a standard ECDSA signature (~71 bytes). The one-time restriction is fatal for Bitcoin: every address could only sign one transaction, ever. However, Lamport signatures demonstrate the core principle that underpins all hash-based schemes: security from hash functions alone.

## Winternitz One-Time Signatures (W-OTS / WOTS+)

An improvement on Lamport that dramatically reduces signature size by signing multiple bits at once.

### How It Works

Instead of signing one bit at a time (like Lamport), W-OTS signs `w` bits simultaneously using hash chains.

**Core mechanism**: Start with a secret value `x`. Apply a hash function `H` repeatedly `2^w - 1` times to form a chain: `x → H(x) → H(H(x)) → ... → H^(2^w-1)(x)`. The end of the chain is the public key component.

**Signing w bits**: Interpret a w-bit chunk of the message digest as an integer `m_i` in range `[0, 2^w - 1]`. Reveal `H^(m_i)(x)` as the signature component.

**Verification**: Apply `H` an additional `2^w - 1 - m_i` times and check it reaches the public key.

**Checksum**: To prevent forgery (an attacker could simply apply more hashes to forge a higher value), a checksum is appended to the message digest and co-signed. The checksum is designed so that incrementing any message digit necessarily decrements a checksum digit.

### Trade-offs

With `w = 16` (Winternitz parameter), you sign 4 bits per chain instead of 1, reducing the number of chains from 256 to 64 + checksum chains. This cuts signature size by roughly 4x compared to Lamport, at the cost of more hash computations during signing and verification.

| w value | Signature size | Hash operations |
|---------|---------------|-----------------|
| 1 | Largest (Lamport-like) | Fewest |
| 4 | ~4x smaller | ~4x more |
| 16 | ~16x smaller | ~16x more |

### Bitcoin Relevance

WOTS+ is the building block used inside both XMSS and SPHINCS+. It is not used standalone in Bitcoin proposals because it remains one-time-use. However, research on Bitcoin Script-level Winternitz signatures (e.g., for Rootstock stateful scripts) explores using WOTS within constrained scripting environments.

## XMSS (RFC 8391) — eXtended Merkle Signature Scheme

XMSS organizes many WOTS+ key pairs into a Merkle tree, allowing a fixed number of signatures from a single key pair.

### How It Works

1. Generate `2^h` WOTS+ key pairs (where `h` is the tree height, e.g., h=20 allows ~1 million signatures).
2. Hash all WOTS+ public keys into a binary Merkle tree. The tree root is the XMSS public key.
3. To sign message `i`, use the `i`-th WOTS+ key pair and provide a Merkle authentication path (sibling hashes up the tree) proving it belongs to the tree.

Multi-tree variant (XMSS^MT) uses layers of trees for larger signature capacity.

### Properties

| Property | Value |
|----------|-------|
| Standardization | RFC 8391 (2018), NIST SP 800-208 |
| Signature size | ~2.5 KB (h=10, w=16) |
| Statefulness | **Stateful** — must track which leaf index was used |
| Security assumption | Hash function properties only |

### The Statefulness Problem for Bitcoin

XMSS is **stateful**: the signer must maintain a counter tracking which WOTS+ key pair was last used. Using the same index twice is catastrophic — it allows signature forgery.

This is a critical problem for Bitcoin:

- **Wallet backups**: Restoring a wallet from backup may roll back the counter, causing index reuse.
- **Multiple devices**: If a key is used on two devices simultaneously, both may use the same index.
- **Hardware wallet resets**: A factory reset loses state.
- **Concurrent signing**: Multiple transactions signed in parallel may collide.

One proposed mitigation: derive the signing state from the blockchain itself by scanning for spent UTXOs. The WOTS-Tree proposal (ePrint 2026/374) explores this, organizing WOTS+ key pairs under a Merkle tree with deterministic state recovery from on-chain data. However, this adds complexity and latency (must scan the chain before signing).

**Bottom line**: Statefulness makes XMSS poorly suited for Bitcoin's decentralized, backup-dependent wallet ecosystem.

## SPHINCS+ / SLH-DSA (NIST FIPS 205)

The stateless hash-based signature scheme. Standardized by NIST in August 2024 as SLH-DSA (Stateless Hash-Based Digital Signature Standard).

### How It Works

SPHINCS+ combines three techniques:
1. **FORS (Forest of Random Subsets)**: A few-time signature scheme for the message.
2. **Hyper-tree of XMSS trees**: Multiple layers of XMSS trees, where each layer authenticates keys in the layer below.
3. **Randomized message hashing**: Makes the scheme stateless by using randomness to select which FORS key to use.

The "stateless" property comes from the randomized selection — no counter needs to be maintained. The signer picks a random index each time, and the probability of collision is negligible given the large tree.

### Parameter Sets (NIST FIPS 205)

NIST standardized 12 parameter sets across two axes:
- **Hash function**: SHA-256 or SHAKE-256
- **Optimization target**: `f` (fast signing) vs `s` (small signatures)
- **Security level**: 128-bit, 192-bit, or 256-bit

| Parameter Set | Security | Sig Size | PK Size | Type |
|--------------|----------|----------|---------|------|
| SLH-DSA-SHA2-128s | 128-bit | 7,856 B | 32 B | Small |
| SLH-DSA-SHA2-128f | 128-bit | 17,088 B | 32 B | Fast |
| SLH-DSA-SHA2-192s | 192-bit | 16,224 B | 48 B | Small |
| SLH-DSA-SHA2-192f | 192-bit | 35,664 B | 48 B | Fast |
| SLH-DSA-SHA2-256s | 256-bit | 29,792 B | 64 B | Small |
| SLH-DSA-SHA2-256f | 256-bit | 49,856 B | 64 B | Fast |

SHAKE-256 variants have identical sizes to their SHA-256 counterparts.

### Bitcoin Block Space Impact

The smallest SPHINCS+ signature (SLH-DSA-128s) is **7,856 bytes** — roughly **110x larger** than an ECDSA signature (~71 bytes).

Impact on Bitcoin block capacity:
- Current: ~2,500–3,000 standard transactions per 1 MB block (legacy), up to ~4 MB with SegWit
- With SLH-DSA-128s: ~400 transactions per block (estimated ~85% throughput reduction)
- With SLH-DSA-128f: ~200 transactions per block

This is the fundamental tension: hash-based signatures offer the strongest, most conservative security assumptions but impose devastating block space costs.

### Why Stateless Matters for Bitcoin

The stateless property solves the critical wallet problem:

- **Backups**: Restore from any backup at any time — no state to lose.
- **Multiple devices**: Same key can sign from different devices safely.
- **Hardware wallets**: No persistent counter to protect.
- **Concurrent signing**: Multiple transactions can be signed in parallel.

This makes SLH-DSA the only hash-based scheme practically deployable in Bitcoin's wallet ecosystem without fundamental changes to how wallets work.

### Strengths and Weaknesses

**Strengths:**
- Most conservative security assumption (hash functions only)
- Stateless — works with Bitcoin's wallet model
- Well-studied, NIST standardized
- No complex math (no lattices, no Gaussian sampling)

**Weaknesses:**
- Enormous signatures (7.8–49.8 KB)
- Slow signing (especially `s` variants — can take hundreds of milliseconds)
- Block space cost may be prohibitive without layer-2 or block size changes
- Signing time for `s` variants can exceed 1 second on embedded hardware

## Comparative Summary

| Scheme | Sig Size | Stateless? | Standardized | Bitcoin-Feasible? |
|--------|----------|------------|--------------|-------------------|
| Lamport | ~8 KB | N/A (one-time) | No | No (educational only) |
| WOTS+ | ~2-4 KB | No (one-time) | Component of RFC 8391 | No (building block only) |
| XMSS | ~2.5 KB | **No** (stateful) | RFC 8391, SP 800-208 | Problematic (state mgmt) |
| SLH-DSA (128s) | 7,856 B | **Yes** | FIPS 205 (2024) | Possible but expensive |
| SLH-DSA (128f) | 17,088 B | **Yes** | FIPS 205 (2024) | Very expensive |

## Key Takeaway

Hash-based signatures offer the gold standard of post-quantum security — their security rests on nothing more than hash function properties, which are well understood and trusted. However, they impose a 100x+ signature size penalty compared to ECDSA, which translates directly to reduced Bitcoin throughput. This creates a fundamental trade-off: maximum cryptographic conservatism versus practical scalability. The community must weigh whether the security margin justifies the capacity cost, or whether lattice-based alternatives (with stronger but less proven assumptions) offer a better balance.

## Sources

- Lamport, L. "Constructing Digital Signatures from a One-Way Function." SRI International, 1979.
- Hülsing, A. "WOTS+ — Shorter Signatures for Hash-Based Signature Schemes." AFRICACRYPT 2013.
- RFC 8391: XMSS: eXtended Merkle Signature Scheme (2018).
- NIST FIPS 205: Stateless Hash-Based Digital Signature Standard (August 2024).
- NIST SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes (2020).
- ePrint 2026/374: WOTS-Tree: Merkle-Optimized Winternitz Signatures for Post-Quantum Bitcoin.
- ePrint 2024/018: Fluhrer & Dang, "Smaller SPHINCS+."
