# The Bitcoin Quantum Debate: Structured Overview (as of February 2026)

**Confidence shelf-life:** 6 months

## Current Consensus

**There is no consensus.** The Bitcoin community is deeply divided on virtually every aspect of quantum preparedness: urgency, approach, algorithm choice, governance mechanism, and the fate of unmigrated coins. However, several points of weak agreement have emerged:

1. **Quantum computers will eventually threaten ECDSA.** Almost no one disputes this. The debate is about *when*, not *if*.
2. **Preparation takes 5-10 years.** Even skeptics like Adam Back acknowledge that migration, once started, is a multi-year effort.
3. **NIST PQC standards are mature enough to consider.** ML-DSA and ML-KEM were finalized in August 2024.
4. **The developer conversation has awakened.** After near-silence from 2018-2024, quantum discussion now accounts for >10% of bitcoindev mailing list traffic since mid-2025.

Beyond these points, sharp disagreements persist on every front.

---

## Major Fault Lines

### 1. Urgency: Act Now vs. "We Have Time"

| Position | Key Advocates | Core Argument |
|----------|---------------|---------------|
| **Act now** | Jameson Lopp, Hunter Beast, Willy Woo, Project Eleven | Migration takes a decade; preparation must begin before the threat materializes |
| **Cautious preparation** | Adam Back, most Core developers | 20-40 year runway; NIST standards can be integrated when needed |
| **Not a real threat** | Luke Dashjr | Other problems are more pressing; quantum is overhyped |

**State of play:** The "cautious preparation" camp is the plurality position among developers. The "act now" camp has gained momentum since the July 2025 Quantum Bitcoin Summit and Lopp's migration BIP. Full denialism is a minority position but held by influential developers.

### 2. Which PQC Scheme?

| Algorithm | Signature Size | Key Advantages | Key Disadvantages |
|-----------|---------------|----------------|-------------------|
| **ML-DSA (Dilithium)** | ~2,420 bytes | Fast verification, NIST standardized, constant-time friendly | 35x larger than ECDSA (~68 bytes) |
| **FALCON-512** | ~666 bytes | Most compact lattice-based signatures | Complex floating-point operations, trapdoor sampling |
| **SLH-DSA (SPHINCS+)** | ~8-41 KB | Conservative security, minimal assumptions (hash-based only) | Massive signatures; could reduce block capacity from ~7,600 tx to ~400 tx |
| **Hash-based (Lamport/XMSS)** | Varies | Quantum-proof by construction, well-understood | Stateful or very large signatures |

**State of play:** No algorithm has been selected. BIP-360 defers the choice to a future BIP. The community leans toward lattice-based (ML-DSA or FALCON) for signature compactness. SPHINCS+ is favored by cryptographic conservatives but its size makes it impractical for Bitcoin without significant block space changes. Some proposals (vazertuche) suggest embedding Lamport paths in Taproot now as an emergency fallback.

**Impact on block space:** A 1MB Bitcoin block drops from ~7,600 transactions (ECDSA) to approximately:
- ~3,000 tx with FALCON-512
- ~1,200 tx with ML-DSA
- ~400 tx with SPHINCS+

This rekindled the block size debate for some observers, though BIP-360's approach of using SegWit v3 mitigates the worst-case scenarios.

### 3. The Satoshi Coins Dilemma

**The most politically contentious aspect of the entire debate.**

~1 million BTC attributed to Satoshi Nakamoto and an estimated 3.5-5.5 million additional BTC sit in addresses with exposed public keys (P2PK or previously-spent P2PKH). These are maximally quantum-vulnerable. Total exposure: up to ~6.98 million BTC (~$440 billion at early 2026 prices).

| Option | Advocates | Mechanism | Political Cost |
|--------|-----------|-----------|----------------|
| **A: Do nothing** | Libertarian purists, some maximalists | Preserve property rights absolutely; if quantum steals them, so be it | Low political cost, high security risk |
| **B: Mandatory freeze/burn after deadline** | Jameson Lopp, QRAMP (Agustin Cruz) | Soft fork rendering vulnerable outputs unspendable after migration window | Extreme -- seen as confiscation; could split the network |
| **C: Voluntary migration only** | Adam Back, cautious developers | Incentivize migration; accept that some coins will be lost | Moderate -- avoids confiscation charge but leaves attack surface |
| **D: Custodial escrow (QSAVE)** | James T | Non-sovereign fund holds vulnerable coins, returns to proven owners | Novel -- but introduces trusted third-party elements |
| **E: ZK-proof recovery (Phase C of Lopp BIP)** | Jameson Lopp (optional phase) | Owners who miss deadline can recover via ZK proof of BIP-39 seed | Technically complex; doesn't help P2PK addresses |

**Lopp's framing:** Rejects "confiscation" terminology. Argues burning is placing funds "out of reach of everyone," including quantum adversaries. Views personal responsibility as a core Bitcoin value -- failure to upgrade is the user's responsibility.

**State of play:** No option commands majority support. Option B is the most technically developed but faces the strongest political resistance. Option C is the path of least resistance but leaves the largest attack surface.

### 4. Governance: Who Decides?

**The meta-question underlying all others.**

Bitcoin's protocol change process:
1. **Developers** write proposals (BIPs) and code
2. **Node operators** choose whether to run updated software
3. **Miners** signal support (typically 90%+ threshold required)
4. **Markets** (exchanges, businesses, holders) validate via economic weight

**The quantum challenge to governance:**

A quantum-resistance upgrade requires:
- Introducing new address types (soft fork -- achievable)
- Migrating all existing funds (unprecedented coordination)
- Potentially freezing/burning unmigrated coins (contentious soft fork or hard fork)
- Achieving 90%+ consensus across all stakeholders

As one analyst put it: "If you can convince about five or six of the most influential developers that a change is crucial, then and only then will the change potentially be pushed through. This process itself is extremely difficult and very rare."

**State of play:** No governance mechanism has been proposed or agreed upon for the quantum transition. The existing BIP process works for incremental changes but has never been tested on something this sweeping.

### 5. Signature Size & Block Space

PQC signatures are 10-600x larger than ECDSA. This creates a direct tension with Bitcoin's block size constraints.

**Sub-debates:**
- Should the block weight limit be increased to accommodate PQC?
- Can SegWit's witness discount structure absorb larger signatures?
- Does the signature size problem revive the block size war?

Research has shown that a tenfold increase in signature sizes can raise Bitcoin's fork probability from 1.9% to 17.6%.

**State of play:** BIP-360 uses SegWit v3 to partially mitigate size concerns. No consensus on whether block weight changes are needed. The block size war (2015-2017) left deep scars; any proposal that increases effective block size faces reflexive resistance.

### 6. Mandatory Migration Deadline

| For | Against |
|-----|---------|
| Creates certainty and urgency | Effectively confiscates unmigrated coins |
| Reduces quantum attack surface to zero (eventually) | Punishes lost keys, deceased holders, incapacitated users |
| Aligns incentives: migrate or lose everything | Could split the network via contentious hard/soft fork |
| Lopp BIP: Phase A (no new vulnerable tx) + Phase B (freeze) | Undermines "code is law" and immutability principles |

**State of play:** Lopp's phased approach is the most developed proposal. QRAMP is more aggressive (hard fork, strict deadline). Neither has consensus. Many developers favor voluntary migration only.

### 7. Soft Fork vs. Hard Fork

| Approach | Mechanism | Examples |
|----------|-----------|---------|
| **Soft fork** | Backward-compatible; restricts what's valid | BIP-360 (new address type), Lopp BIP (Phase A/B) |
| **Hard fork** | Backward-incompatible; changes consensus rules | QRAMP (mandatory migration) |

**State of play:** Strong preference for soft forks in the Bitcoin community. BIP-360 and Lopp's proposal are both designed as soft forks. QRAMP (hard fork) has faced stronger resistance partly for this reason. However, some argue that a truly comprehensive quantum defense (including freezing vulnerable UTXOs) may require hard fork-level changes.

### 8. "Premature Optimization"

**The skeptics' strongest argument and the urgency advocates' weakest point.**

Skeptics argue:
- PQC algorithms are young; rushing deployment risks introducing new vulnerabilities
- Developer bandwidth spent on quantum diverts from real, current problems
- The quantum computing field has a history of overpromising
- Bitcoin can adopt solutions already developed by governments and enterprises

Urgency advocates respond:
- Preparation != deployment; research and drafts don't require mainnet changes
- NIST standards are mature (finalized August 2024)
- The U.S. government is already mandating PQC transition (January 2025 executive order)
- The 5-10 year migration timeline means starting now is not premature -- it's barely adequate

---

## Key Unresolved Questions

1. **When will CRQCs exist?** Estimates range from 2030 to 2060+. No one knows.
2. **Can Bitcoin achieve 90%+ consensus for any quantum proposal?** Historically, this has only happened for non-contentious upgrades.
3. **What happens to Satoshi's coins?** The most politically explosive sub-question. No answer commands majority support.
4. **Which algorithm(s) will Bitcoin adopt?** Deferred to future BIP. Could become another divisive debate.
5. **Will markets force action before developers are ready?** If quantum FUD causes significant price drops, economic pressure could accelerate development.
6. **Can the migration be completed in time?** Even if a soft fork activates, millions of users must individually move their funds.
7. **Will a contentious quantum fork split Bitcoin?** If the freeze/burn approach is activated without overwhelming consensus, a chain split is plausible.

---

## What Would Need to Happen for Bitcoin to Act

1. **A concrete, widely-accepted timeline.** The community needs to converge on a threat horizon (currently estimates range from 10-40 years).
2. **A BIP with broad support.** BIP-360 is the most advanced but still in flux. The Lopp migration BIP is newer and more controversial.
3. **Reference implementation.** Working code that nodes can test and review.
4. **Economic pressure.** Exchanges, ETF issuers, institutional holders demanding quantum safety could force the issue.
5. **A quantum "wake-up call."** A demonstrated attack on a smaller key (even a toy example on 4-bit ECC) could galvanize action.
6. **Government regulatory pressure.** If regulators mandate PQC for financial infrastructure, exchanges and custodians will demand Bitcoin-level solutions.

---

## Likely Path Forward (Assessment)

Based on the trajectory of debate as of early 2026:

1. **BIP-360 (P2TSH) will likely be finalized and activated within 2-3 years** as a voluntary new address type. This is the least controversial step -- it adds quantum-safe addresses without requiring migration.

2. **Algorithm selection will lag.** The choice of ML-DSA vs. FALCON vs. hash-based will be deferred and debated separately. Likely a multi-algorithm approach initially.

3. **Voluntary migration will proceed slowly.** Early adopters will migrate; the majority will not until forced or strongly incentivized.

4. **The mandatory migration deadline debate will intensify but not resolve quickly.** Lopp's phased BIP provides the framework, but achieving consensus for Phase B (freezing legacy outputs) is a 5+ year political battle.

5. **Satoshi's coins will remain the hardest problem.** No resolution is likely until a quantum threat becomes demonstrably imminent, at which point the debate becomes a crisis decision.

6. **External catalysts (government mandates, quantum hardware advances, market pressure) are more likely to drive action than internal developer consensus.**

7. **The full transition will take 10-15 years from the first soft fork activation** -- roughly consistent with the most optimistic developer estimates.

---

## Key Events Timeline

| Date | Event |
|------|-------|
| Aug 2024 | NIST finalizes PQC standards (ML-KEM, ML-DSA, SLH-DSA) |
| Dec 2024 | Google Willow chip (105 qubits); quantum FUD spike in markets |
| Jan 2025 | White House executive order on PQC migration for federal agencies |
| Feb 2025 | QRAMP proposal (Agustin Cruz) on bitcoindev mailing list |
| Apr 2025 | Project Eleven Q-Day Prize (1 BTC bounty) launched |
| Jun 2024 - 2025 | BIP-360 (P2QRH/P2TSH) development and Delving Bitcoin discussion |
| Jul 2025 | Quantum Bitcoin Summit (San Francisco, ~80 attendees) |
| Jul 2025 | Jameson Lopp's "Post-Quantum Migration and Legacy Signature Sunset" published |
| Jul 2025 | BIP-360 restructured and renamed to P2TSH |
| Aug 2025 | QSAVE "no burn" alternative proposed |
| H2 2025 | Quantum discussion >10% of bitcoindev mailing list traffic |
| Dec 2025 | Bitcoin quantum debate "resurfacing, and markets starting to notice" (CoinDesk) |
| Jan 2026 | Willy Woo declares quantum fix "tops all Bitcoin development priorities" |
| Feb 2026 | CoinDesk: "To freeze or not to freeze" -- $440B at stake |

---

## Related Files

- [mailing-list.md](mailing-list.md) -- Detailed mailing list thread analysis
- [reddit-twitter.md](reddit-twitter.md) -- Social media discussion mapping
- [skeptics.md](skeptics.md) -- Detailed skeptical positions and counterarguments
