# The "Do Nothing" Scenario: Cost of Inaction

**Last updated:** 2026-02-28
**Confidence shelf-life:** 2 years (threat model) / 6 months (hardware estimates)

## Overview

Bitcoin's consensus change process takes 7–14 years for controversial upgrades. If a cryptographically-relevant quantum computer (CRQC) arrives in 2035, a "start upgrading when it's needed" strategy initiated in 2035 would complete no earlier than 2042–2049. The threat and the response would overlap catastrophically.

This file models explicit consequences at three CRQC capability thresholds under a "do nothing" scenario.

## Capability Threshold Analysis

### Threshold A: CRQC Available 2035 (Optimistic / Aggressive)

**What this requires:** ~2,330 logical qubits with error rates below fault-tolerance threshold. Assumes breakthrough in error correction (QLDPC or similar) and sustained hardware scaling. Probability: 10–20% by expert consensus.

**Immediate consequences:**
- **P2PK coins (~1.7–1.9M BTC):** Permanently and immediately vulnerable. An attacker with CRQC capability can extract the private key from any exposed public key in hours to days. Satoshi's ~1.1M BTC (Patoshi-attributed P2PK outputs) is at direct risk.
- **In-flight transactions:** Any transaction broadcast to the mempool exposes the sender's public key. A CRQC capable of breaking a key in <10 minutes (the typical mempool window) could redirect any in-flight transaction. This affects all address types.
- **Reused addresses (P2PKH, P2WPKH with prior spends):** ~4.9M BTC in addresses where a transaction has already revealed the public key. Attacker has unlimited time to break these.
- **Total at immediate risk:** ~6.5–7M BTC (~33% of circulating supply)

**Market consequences:**
- Immediate loss of confidence in Bitcoin as a store of value
- P2PK coin theft (even attempted) triggers price collapse
- Satoshi's coins moving (under attacker control) would be catastrophic for market psychology
- Lightning Network and multisig infrastructure severely disrupted (pubkeys exposed in channels)

**Response gap:** Protocol change needed immediately, but Bitcoin consensus process takes 7–14 years for contentious upgrades. Emergency soft fork requires unprecedented coordination; even "fast" Bitcoin changes (SegWit) took 3+ years from proposal to activation.

### Threshold B: CRQC Available 2040 (Moderate / Most Likely)

**What this requires:** ~2,330 logical qubits achieved via sustained incremental progress (IBM/Google roadmaps extended). Probability: 40–60% by most expert assessments.

**Consequences:**
- Same immediate vulnerabilities as Threshold A for P2PK coins
- Additional exposure: any HODLed coins in P2PKH/P2WPKH where the address has been spent from (reuse pattern) — attacker had 5+ years to collect these after threshold A hardware emerged
- By 2040, it's plausible that early quantum-capable actors (state actors, well-funded labs) had threshold A capability for 1–5 years before public knowledge

**Migration window analysis (under do-nothing through 2040):**
- Bitcoin community becomes alarmed at clear threat (say 2038 when threshold approaches)
- Emergency BIP proposed 2038
- Activation debate: 2039–2042
- Soft fork activated: 2043 (optimistic)
- Old address migration period: 2043–2048
- P2PK coins that haven't moved: vulnerable for entire window from 2040 onward

**The "harvest and wait" problem:** Unlike internet PKI, Bitcoin's exposed public keys are permanent and public. An attacker with partial capability can catalog all exposed pubkeys and break them as hardware improves. No expiration, no revocation.

### Threshold C: CRQC Available 2050 (Conservative / Pessimistic)

**What this requires:** Error correction remains hard; topological qubits or other breakthroughs don't materialize. Probability: 20–40%.

**Consequences:**
- Long tail of P2PK coins: any coins that haven't moved since the 2010s remain permanently exposed
- Coins held for generational wealth transfer are at risk during estate proceedings (keys may be exposed to quantum-capable successors or attackers)
- Bitcoin protocol would likely have upgraded by 2050 if urgency was recognized in the 2020s — but under "do nothing," the upgrade process would be started too late
- Even with 30 years of "warning," the Satoshi coins controversy makes any mandatory migration politically infeasible without a very long-lead consensus process

**The preparation paradox:** The longer Bitcoin waits, the harder migration becomes:
- More coins accumulate in vulnerable address types (P2TR exposes keys)
- More institutions adopt Bitcoin with P2TR as "modern" standard (not knowing it's less quantum-safe)
- Longer upgrade delay = more entrenched interests against mandatory migration

## Why "We'll Upgrade When Needed" Fails

The standard dismissal of quantum urgency is: "We'll upgrade Bitcoin's cryptography when quantum computers actually become a threat." This reasoning fails for three specific reasons:

### 1. Protocol Change Latency
Bitcoin's most recent major protocol changes:
- SegWit: ~3 years proposal-to-activation (non-contentious by end)
- Taproot: ~4 years proposal-to-activation (relatively smooth)
- A quantum-resistance upgrade touches every wallet, every exchange, every hardware device, and requires the politically explosive decision about P2PK/Satoshi coins. Historical analogue: there is none. Estimate: 7–14 years minimum.

### 2. The Satoshi Coins Decision Can't Be Made Under Time Pressure
The question of what to do with ~1.1M exposed Satoshi BTC cannot be decided rationally in a crisis. A quantum threat materializing in 2035–2040 with no prepared consensus would force the choice between:
- Allowing the theft (destroying market confidence)
- Emergency hard fork to freeze/burn (violating property rights under time pressure)
Neither outcome is good. The only good outcome requires a decade of deliberate community consensus-building starting now.

### 3. The "Harvest Now, Break Later" Asymmetry
Internet traffic can be harvested and decrypted later as quantum capability improves. Bitcoin's exposed public keys are permanently on-chain. An adversary can "bookmark" every P2PK output today and break them the moment they have sufficient hardware — no real-time attack needed. The exposure is already complete.

## Decision Timeline

For Bitcoin to have quantum resistance in place before a 2040 CRQC:
- **2024–2026:** Community consensus on threat level and solution approach
- **2026–2028:** BIP finalization (P2MR + PQC signature BIPs)
- **2028–2032:** Soft fork activation and deployment
- **2032–2040:** Migration period with wallet/exchange upgrades
- **2040:** New addresses quantum-resistant; old P2PK still exposed unless migration resolved

This timeline requires starting serious implementation work **now** — before quantum hardware is clearly imminent.

## Sources
- corpus/threat-model/address-exposure.md
- corpus/timeline/overview.md
- corpus/timeline/qubit-estimates.md
- corpus/solutions/migration-strategies.md
- corpus/debates/overview.md
