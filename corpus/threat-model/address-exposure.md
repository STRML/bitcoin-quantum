# Bitcoin Address Types and Quantum Exposure

## Overview

Not all Bitcoin is equally vulnerable to quantum attack. The critical variable is **whether the public key is exposed on-chain**. A quantum computer running Shor's algorithm can derive a private key from a public key -- but it cannot reverse a hash. Address types that hide the public key behind a hash (and have never been spent from) are safe until the moment of spending.

This document categorizes Bitcoin address types by their quantum exposure profile and estimates the total BTC at risk.

**Confidence shelf-life:** 6 months (address set changes as coins are spent)

## Address Type Vulnerability Analysis

### P2PK (Pay-to-Public-Key)

**Vulnerability: CRITICAL -- Always exposed**

- **How it works**: The output script contains the raw public key. Anyone can read it directly from the blockchain.
- **Script format**: `<pubkey> OP_CHECKSIG`
- **Era**: Used almost exclusively in 2009-2011, particularly by Satoshi and early miners for coinbase (block reward) transactions.
- **Quantum risk**: The public key is permanently visible. A quantum attacker can begin computing the private key at any time, with no time pressure. This is a "long-exposure" attack with unlimited time.
- **Estimated BTC exposed**: Two distinct numbers are often conflated:
  - **Patoshi-attributed P2PK outputs: ~1.1M BTC** — Sergio Demian Lerner's "Patoshi pattern" analysis identified a single early miner (likely Satoshi) responsible for a large fraction of 2009 coinbase outputs, identifiable by a distinctive nonce-scanning pattern in the extranonce field. Lerner's estimate has been revised multiple times (originally ~1M BTC, later refined to ~1.1M BTC) and carries meaningful uncertainty; other researchers have disputed or narrowed the attribution. These coins have never moved.
  - **All P2PK outputs with exposed keys: ~1.7–1.9M BTC** — the broader count of all P2PK UTXOs across all early miners, not only Patoshi-attributed ones. This is the operationally relevant number for quantum threat modeling, as any of these keys is equally vulnerable regardless of who mined the block.
- **Current status**: These coins have never moved. Many are presumed lost or intentionally dormant. If Satoshi's keys exist, they cannot be migrated without revealing Satoshi's identity or proving key ownership.

### P2PKH (Pay-to-Public-Key-Hash)

**Vulnerability: CONDITIONAL -- Exposed only on spend or address reuse**

- **How it works**: The output contains only a RIPEMD-160(SHA-256(pubkey)) hash. The public key is revealed only in the input script when spending.
- **Script format**: `OP_DUP OP_HASH160 <pubkey_hash> OP_EQUALVERIFY OP_CHECKSIG`
- **Address prefix**: `1...` (e.g., `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`)
- **Quantum risk**:
  - **Never spent from**: Safe. The public key is hidden behind two hash functions.
  - **Previously spent from (same address)**: VULNERABLE. The public key was revealed in a prior transaction and is now permanently visible on-chain. This is equivalent to P2PK exposure.
  - **Currently spending**: The public key is visible in the mempool during the ~10-minute confirmation window (see "Attack Window" below).
- **Era**: Dominant address type from 2010 through approximately 2017.

### P2SH (Pay-to-Script-Hash)

**Vulnerability: CONDITIONAL -- Depends on underlying script**

- **How it works**: The output contains a hash of an arbitrary script. The actual script (and any public keys within it) is revealed only when spending.
- **Script format**: `OP_HASH160 <script_hash> OP_EQUAL`
- **Address prefix**: `3...`
- **Quantum risk**: Depends entirely on the redeem script. A P2SH wrapping a single-sig P2PKH has the same conditional vulnerability. A P2SH wrapping a multisig reveals all constituent public keys on spend. Complex scripts (timelocks, HTLCs) may expose keys in various conditions.
- **Note**: P2SH itself provides no additional quantum protection beyond what the underlying script offers -- it merely delays public key revelation until spend time.

### P2WPKH (Pay-to-Witness-Public-Key-Hash / Native SegWit)

**Vulnerability: CONDITIONAL -- Same model as P2PKH**

- **How it works**: Like P2PKH, the output contains only a hash of the public key. The public key is revealed in the witness data when spending.
- **Script format**: `OP_0 <20-byte-pubkey-hash>`
- **Address prefix**: `bc1q...` (Bech32 encoding)
- **Quantum risk**: Identical to P2PKH:
  - Unspent, never-reused address: Safe
  - Address reuse after spending: Vulnerable (pubkey exposed on-chain)
  - In-flight transaction: Vulnerable during mempool window
- **Era**: Most popular address type as of 2024-2025. Adopted widely after SegWit activation in August 2017.

### P2WSH (Pay-to-Witness-Script-Hash)

**Vulnerability: CONDITIONAL -- Same model as P2SH**

- **Script format**: `OP_0 <32-byte-script-hash>`
- **Address prefix**: `bc1q...` (longer than P2WPKH)
- **Quantum risk**: Same as P2SH -- depends on the witness script contents. Public keys in the script are revealed on spend.

### P2TR (Pay-to-Taproot)

**Vulnerability: ELEVATED -- Public key exposed at creation**

- **How it works**: The output contains a 32-byte tweaked public key (x-only Schnorr key). Unlike P2PKH/P2WPKH, the public key (or a mathematical derivation of it) is visible in the output itself.
- **Script format**: `OP_1 <32-byte-tweaked-pubkey>`
- **Address prefix**: `bc1p...` (Bech32m encoding)
- **Quantum risk**:
  - **Key-path spend**: Reveals the internal public key. Vulnerable.
  - **Script-path spend**: Reveals the internal key plus the Merkle path of scripts. Also vulnerable.
  - **Unspent output**: The tweaked public key is visible on-chain. While not identical to the internal key, a quantum computer capable of breaking the discrete log problem can derive the private key from the tweaked key.
- **Era**: Available since Taproot activation in November 2021. Adoption growing.
- **The Taproot irony**: Taproot was Bitcoin's most advanced upgrade for privacy and smart contract flexibility, but it inadvertently **increased quantum vulnerability** by exposing public keys in outputs -- a regression from the hash-protected model of P2PKH/P2WPKH.
- **Proposed mitigation**: BIP-360 (Pay-to-Merkle-Root / P2MR) proposes a new output type with the same functionality as P2TR but with the quantum-vulnerable key-path spend removed.

## Exposure Summary Table

| Address Type | Prefix | Pubkey Exposed | When Exposed | Vulnerability | Est. BTC |
|-------------|--------|---------------|--------------|---------------|----------|
| P2PK | N/A (raw) | Always | At creation | **Critical** | ~1.7-1.9M |
| P2PKH (reused) | `1...` | Yes | After first spend | **High** | ~4.9M (reused) |
| P2PKH (unused) | `1...` | No | Only on spend | **Low** (until spent) | -- |
| P2SH | `3...` | Depends | On spend | **Conditional** | -- |
| P2WPKH (unused) | `bc1q...` | No | Only on spend | **Low** (until spent) | -- |
| P2WPKH (reused) | `bc1q...` | Yes | After first spend | **High** | -- |
| P2WSH | `bc1q...` | Depends | On spend | **Conditional** | -- |
| P2TR | `bc1p...` | Always* | At creation | **Elevated** | Growing |

\* Tweaked pubkey, from which private key can be derived by a quantum computer.

## Total BTC at Risk

Estimates vary by source and methodology:

| Category | BTC Estimate | Source |
|----------|-------------|--------|
| P2PK addresses (pubkey always exposed) | ~1.7M | Project Eleven (2025) |
| P2PK addresses | ~1.9M | CryptoQuant (Ki Young Ju, 2025) |
| Patoshi-attributed P2PK outputs (Lerner's estimate, subset of all P2PK) | ~1.1M | Sergio Demian Lerner (revised; disputed by some researchers) |
| Reused addresses (all types) | ~4.9M | CoinShares (2025) |
| Total immediately vulnerable (long-exposure) | ~1.7M | Conservative estimate |
| Total vulnerable including reuse | ~6.8-6.9M | CryptoQuant (2025) |
| Total supply | ~19.8M | -- |

**Key nuance**: Of the ~1.7M BTC in P2PK addresses, only ~10,200 BTC sit in UTXOs that could cause appreciable market disruption if stolen (CoinShares, 2025). The ~1.1M BTC attributed to the "Patoshi pattern" miner (Lerner's analysis) are widely assumed to be permanently dormant; their theft would be unprecedented but does not represent a systemic flow risk. Note that ~1.1M is a subset of the ~1.7–1.9M total — both numbers describe P2PK exposure, but from different lenses (single-miner attribution vs. all P2PK holders).

## The Attack Window Problem

### Long-Exposure Attacks (Offline)

For P2PK and reused addresses, the public key is permanently on-chain. An attacker has **unlimited time** to compute the private key. This is the most feasible attack type and will be the first quantum attack on Bitcoin.

- **Feasibility timeline**: Potentially within 10-15 years, depending on quantum hardware progress
- **Targets**: ~1.7M BTC in P2PK, ~4.9M BTC in reused addresses
- **Defense**: Migrate funds to new, unused addresses (impossible for lost keys / Satoshi's coins)

### Short-Exposure Attacks (Mempool Interception)

When any Bitcoin transaction is broadcast, it enters the mempool -- a public waiting area before block confirmation. During this ~10-minute window, the transaction's public key is visible to all network participants.

**Attack scenario**:
1. Victim broadcasts a transaction, revealing their public key in the mempool
2. Quantum attacker observes the public key
3. Attacker runs Shor's algorithm to derive the private key
4. Attacker creates a competing transaction sending victim's funds to attacker's address
5. Attacker broadcasts with a higher fee, hoping for priority inclusion (replace-by-fee)

**Requirements**: A quantum computer fast enough to break secp256k1 ECDSA **within ~10 minutes**. This requires vastly more powerful quantum hardware than long-exposure attacks.

- **Feasibility timeline**: Estimated 20-30+ years, potentially decades beyond long-exposure attacks
- **Targets**: ALL Bitcoin transactions, regardless of address type
- **Defense**: Post-quantum signature schemes (lattice-based, hash-based), commit-delay-reveal schemes

### Risk Hierarchy

```
IMMEDIATE RISK (years)        MEDIUM-TERM RISK (decade+)       LONG-TERM RISK (decades)

P2PK addresses               Reused P2PKH/P2WPKH addresses    Any transaction in mempool
~1.7M BTC                    ~4.9M BTC                         All BTC
Public key always on-chain   Public key on-chain from reuse    Public key briefly exposed
Unlimited attack time         Unlimited attack time             ~10-minute attack window
```

## Practical Defensive Guidance

1. **Never reuse addresses**: Each transaction should send change to a fresh address. Most modern wallets do this by default.
2. **Migrate from P2PK**: If you control keys from early Bitcoin (2009-2011), move funds to a fresh P2WPKH or P2WSH address.
3. **Be cautious with P2TR**: While Taproot offers functionality benefits, be aware that it exposes your public key. For maximum quantum safety, prefer P2WPKH with no address reuse.
4. **Watch for protocol upgrades**: BIP-360 (P2MR) and other post-quantum proposals aim to address these vulnerabilities at the protocol level.
5. **The Patoshi / Satoshi problem**: ~1.1M BTC in P2PK outputs attributed to the "Patoshi pattern" miner (per Sergio Demian Lerner's analysis) cannot be migrated — the keys are likely lost or intentionally abandoned. The community must eventually decide whether to freeze these coins, let them be stolen, or accept the market impact.

## Sources

- [Sergio Demian Lerner: The Patoshi Mining Machine (original Patoshi pattern analysis)](https://bitslog.com/2013/04/17/the-well-deserved-fortune-of-satoshi-nakamoto/)
- [Project Eleven: Quantum Vulnerability of Bitcoin Addresses](https://blog.projecteleven.com/posts/quantum-vulnerability-of-bitcoin-addresses)
- [CoinShares: Quantum Vulnerability in Bitcoin: A Manageable Risk](https://coinshares.com/insights/research-data/quantum-vulnerability-in-bitcoin-a-manageable-risk/)
- [River Financial: Will Quantum Computing Break Bitcoin?](https://river.com/learn/will-quantum-computing-break-bitcoin/)
- [a16z Crypto: Quantum Computing and Blockchains](https://a16zcrypto.com/posts/article/quantum-computing-misconceptions-realities-blockchains-planning-migrations/)
- [BIP-360: Pay-to-Merkle-Root (P2MR)](https://bip360.org/bip360.html)
- [Devasrvid et al. (2021): Assessment of Quantum Threat to Bitcoin](https://eprint.iacr.org/2021/967.pdf)
- CryptoQuant CEO Ki Young Ju via CoinDesk (Feb 2026): 6.89M BTC quantum-vulnerable estimate
