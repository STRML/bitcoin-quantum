# Bitcoin Quantum Threat: Complete Corpus Research Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a complete, indexed corpus of the Bitcoin quantum threat debate — covering the threat model, proposed solutions, active code work, key personalities, community debates, and timeline assessments.

**Architecture:** Research is parallelized by topic domain. Each task produces one or more Markdown files in `corpus/`. An index (`corpus/README.md`) and status tracker (`corpus/STATUS.md`) are maintained throughout. Tasks 1–9 are largely independent but must deposit key numbers into `corpus/.shared/constants.md` for cross-task consistency. Tasks 10–12 synthesize.

**Tech Stack:** WebSearch and WebFetch tools (available to subagents natively), academic paper sources (arxiv.org, eprint.iacr.org), Bitcoin mailing list archives, GitHub search, delvingbitcoin.org.

**Search tool clarification:** Do NOT use `mgrep` or any CLI tool. Use the built-in `WebSearch` tool and `WebFetch` tool. For each search step, issue a WebSearch query and then WebFetch specific URLs to extract the actual content.

---

## Baseline Constants (read before writing any comparison)

All signature size comparisons MUST use BOTH of these baselines — never just one:
- **ECDSA DER-encoded:** 71–72 bytes (legacy Bitcoin)
- **Schnorr (Taproot key-path):** 64 bytes (post-Taproot Bitcoin, BIP-340)
- **Compressed public key:** 33 bytes
- **Taproot internal key:** 32 bytes (x-only)

Concrete numbers (qubit counts, BTC exposure, signature sizes) require:
1. A direct URL citation
2. At least two independent sources for any number that appears in synthesis

---

## Shared State: Per-Task Constant Shards

**Architectural note on concurrency:** Parallel agents MUST NOT write to the same file simultaneously. Each task writes its numbers to its own shard file. Task 10 merges all shards into a single `corpus/.shared/constants.md` and deduplicates.

Each task writes to: `corpus/.shared/constants-taskN.md` (where N is the task number)

Format for each shard entry:
```markdown
## [Number Name]
- **Value:** X (include units explicitly — bytes, qubits, BTC, years)
- **Source 1:** [URL] — [one-line description]
- **Source 2:** [URL] — [one-line description]  ← required before using in synthesis
- **Confidence shelf-life:** [6 months / 2 years / stable]
- **Paywall note:** [full text / abstract only / secondary summary — and which]
```

If only one source is found, write the entry anyway but mark it `⚠️ single-source — not confirmed`. Synthesis may still use it but must flag the uncertainty.

Task 10 merges all shards: read constants-task1.md through constants-task9.md, deduplicate by number name (keep the entry with more sources), and write the merged result to `corpus/.shared/constants.md`.

This prevents write conflicts between parallel tasks and contradictory numbers appearing in different files.

---

## `corpus/STATUS.md` — Incremental Tracking

Each task MUST update `corpus/STATUS.md` on completion. Template:

```markdown
# Corpus Status

| Task | Domain | Status | Files Created | Key Numbers Deposited |
|------|--------|--------|---------------|----------------------|
| 0 | Tooling verification | [ ] pending | — | — |
| 1 | Academic papers | [ ] pending | ... | qubit estimates |
| 2 | Grover + exposure | [ ] pending | ... | BTC at risk |
| ... | ... | ... | ... | ... |

**Completeness warning:** If any task shows [ ] pending, do NOT treat this corpus as authoritative. Check STATUS.md before citing any file.
```

---

## Directory Structure

```
corpus/
├── README.md                    ← Master index (updated each task)
├── STATUS.md                    ← Incremental completeness tracker
├── SYNTHESIS.md                 ← 5000–8000 word comprehensive analysis
├── EXECUTIVE-BRIEF.md           ← 500-word entry point → points into corpus
├── .shared/
│   └── constants.md             ← Cross-task shared numbers (canonical source)
├── threat-model/
│   ├── overview.md              ← The threat explained plainly
│   ├── ecdsa-vulnerability.md   ← Technical: Shor's attack on secp256k1
│   ├── grover-mining.md         ← Grover's speedup on SHA256 mining
│   ├── address-exposure.md      ← P2PK vs P2PKH vs bech32 risk tiers
│   └── papers/                  ← Key academic papers (cited + summarized)
├── solutions/
│   ├── overview.md              ← Solution landscape survey
│   ├── hash-based.md            ← XMSS, SPHINCS+, Lamport
│   ├── lattice-based.md         ← Dilithium, FALCON — links to nist-pqc/ for detail
│   ├── hybrid-approaches.md     ← Classical + PQC combinations
│   └── migration-strategies.md  ← Key migration proposals
├── bips/
│   ├── overview.md              ← All relevant BIPs summarized
│   ├── bip-360-qubit.md         ← Hunter Beast's QuBit/P2MR proposal
│   └── other-proposals.md       ← Other BIP-level discussions
├── nist-pqc/
│   ├── overview.md              ← NIST PQC standardization background
│   ├── dilithium.md             ← ML-DSA (FIPS 204)
│   ├── falcon.md                ← FN-DSA (FIPS 206)
│   └── sphincs-plus.md          ← SLH-DSA (FIPS 205)
├── personalities/
│   ├── README.md                ← Index of key figures
│   ├── hunter-beast.md          ← BIP-360 author
│   ├── adam-back.md             ← Blockstream CEO, hashcash inventor
│   ├── andrew-poelstra.md       ← Blockstream research
│   ├── pieter-wuille.md         ← Bitcoin Core, BIP author
│   ├── peter-todd.md            ← Protocol researcher, skeptic
│   └── [others as discovered]
├── timeline/
│   ├── overview.md              ← When is Bitcoin at risk?
│   ├── qubit-estimates.md       ← Qubit requirements research
│   ├── roadmaps.md              ← Quantum hardware progress
│   └── do-nothing-scenario.md   ← Cost of inaction at specific thresholds
├── code/
│   ├── overview.md              ← Active code work index
│   ├── reference-implementations.md
│   └── forks-experiments.md
└── debates/
    ├── overview.md              ← State of the debate summary
    ├── mailing-list.md          ← Bitcoin-dev mailing list threads
    ├── reddit-twitter.md        ← Community discussions
    └── skeptics.md              ← Arguments against urgency
```

**Note on Task 3 vs Task 7 overlap:** `nist-pqc/dilithium.md` and `nist-pqc/falcon.md` are the canonical technical references. `solutions/lattice-based.md` must cross-link to them rather than duplicating content. The solutions file covers Bitcoin-specific fit; the nist-pqc files cover cryptographic depth.

---

## Task 0: Tooling Verification

**Files:**
- Create: `corpus/STATUS.md` (initial skeleton)
- Create: `corpus/.shared/constants.md` (empty skeleton)

**Purpose:** Confirm the research environment works before dispatching all tasks. A 5-minute check that prevents 9 tasks from failing silently.

**Step 1:** Run a test WebSearch query: "Webber 2022 Bitcoin quantum 317 logical qubits". Verify you get results that mention the Webber paper.

**Step 2:** Run a test WebFetch on `https://arxiv.org/abs/2106.11422` (the Webber paper). Confirm you can access the page and extract the abstract.

**Step 3:** If either step fails, document the failure in STATUS.md and stop. Do not dispatch further tasks.

**Step 4:** Write the initial STATUS.md with all tasks marked `[ ] pending` and the constants.md skeleton. Then mark Task 0 as `[x] complete`.

---

## Task 1: Core Threat Model — Academic Papers

**Files:**
- Create: `corpus/threat-model/papers/` (one file per key paper)
- Create: `corpus/threat-model/ecdsa-vulnerability.md`
- Create: `corpus/threat-model/overview.md`
- Update: `corpus/.shared/constants-task1.md` (qubit estimates — NOT constants.md directly)
- Write: `corpus/.shared/status-task1.md` (completed by Task 10 merge)

**Research targets:**
- Webber et al. (2022): "The impact of hardware specifications..." — qubit estimates for Bitcoin
- Banegas et al. (2021): "Quantum cryptanalysis on secp256k1"
- Roetteler et al. (2017): "Quantum resource estimates for computing elliptic curve discrete logarithms"
- Proos & Zalka (2003): "Shor's Discrete Logarithm Quantum Algorithm for Elliptic Curves"
- Any 2024–2026 updates to qubit count estimates

**For each paper, write:**
```markdown
# [Paper Title]

**Last updated:** YYYY-MM-DD
**Confidence shelf-life:** 2 years (academic papers)

**Authors:** ...
**Year:** ...
**Source:** [direct URL — arxiv, IACR ePrint, DOI]
**Key claim:** One sentence
**Methodology:** 2-3 sentences
**Bitcoin implications:** Concrete numbers — qubits required, timeframes
**Source 2 confirmation:** [second URL confirming the key number]
**Criticisms/rebuttals:** If known

## Summary
[3-5 paragraph summary]

## Sources
- [URL 1]
- [URL 2]
```

**Step 1:** WebSearch "Webber 2022 Bitcoin quantum 317 logical qubits site:arxiv.org OR site:nature.com"

**Step 2:** WebFetch each paper's URL using this fallback chain for each paper:
1. Primary URL (journal/conference page)
2. arXiv preprint version (search: `[author] [year] arxiv`)
3. IACR ePrint (search: `[author] [year] eprint.iacr.org`)
4. Semantic Scholar or NASA ADS
5. If nothing full-text is accessible: note "abstract only — full numbers unverified" in the constants shard

Whenever you use a secondary summary instead of primary text, flag the entry in the constants shard as `⚠️ abstract/secondary only — numbers not confirmed from full paper`.

**Step 3:** For the key qubit estimate from each paper, confirm with a second independent source (a citing paper, a reputable analysis). If you cannot find a second source, flag it in constants.md as "single-source — unconfirmed."

**Step 4:** Write each paper file with the confirmed numbers.

**Step 5:** Write `corpus/threat-model/overview.md` synthesizing all papers into plain-English threat model.

**Step 6:** Write `corpus/threat-model/ecdsa-vulnerability.md` covering:
- How Shor's algorithm breaks discrete log
- secp256k1 specific parameters (256-bit curve, field order p, group order n)
- Attack window (time between broadcast and confirmation)
- Which address types are vulnerable and when
- Use BOTH signature baselines (ECDSA 72B / Schnorr 64B) in all comparisons

**Step 7:** Deposit all qubit estimates into `corpus/.shared/constants-task1.md`

**Step 8:** Write `corpus/.shared/status-task1.md` with: task name, completion date, files created, key numbers deposited. Task 10 merges all status shards into STATUS.md.

---

## Task 2: Grover's Algorithm & Mining Threat

**Files:**
- Create: `corpus/threat-model/grover-mining.md`
- Create: `corpus/threat-model/address-exposure.md`
- Update: `corpus/.shared/constants-task2.md` (BTC exposure amounts — NOT constants.md directly)
- Write: `corpus/.shared/status-task2.md`

**Research targets:**
- Academic treatment of Grover's speedup on SHA256
- Difficulty adjustment as mitigation
- Selfish mining + quantum advantage papers
- P2PK vs P2PKH vs P2WPKH vs P2TR exposure analysis

**On Satoshi's coins specifically:**
Cite Sergio Demian Lerner's Patoshi analysis. Do NOT use "~1M BTC" as an uncaveated fact.
Present the range: Patoshi-attributed P2PK outputs (~1.1M BTC estimated, with uncertainty), vs. all vulnerable P2PK outputs (~1.7–1.9M BTC by address analysis). Distinguish clearly. Find at least two sources for each number.

**Step 1:** WebSearch "Grover algorithm SHA256 Bitcoin mining quantum speedup threat paper"

**Step 2:** WebSearch "Patoshi Satoshi Bitcoin P2PK exposed public key quantum vulnerable Lerner analysis"

**Step 3:** WebSearch "Bitcoin P2PK vulnerable addresses total BTC quantum risk 2023 2024 2025"

**Step 4:** Write both files with technical depth + plain-language summaries. In address-exposure.md, include a risk hierarchy table with all address types.

**Step 5:** Deposit BTC-at-risk numbers (with source URLs and uncertainty ranges) into `corpus/.shared/constants-task2.md`

**Step 6:** Write `corpus/.shared/status-task2.md` (task name, files created, key numbers)

---

## Task 3: NIST Post-Quantum Cryptography Standards

**Files:**
- Create: `corpus/nist-pqc/overview.md`
- Create: `corpus/nist-pqc/dilithium.md` (ML-DSA, FIPS 204)
- Create: `corpus/nist-pqc/falcon.md` (FN-DSA, FIPS 206)
- Create: `corpus/nist-pqc/sphincs-plus.md` (SLH-DSA, FIPS 205)
- Update: `corpus/.shared/constants-task3.md` (signature sizes — NOT constants.md directly)
- Write: `corpus/.shared/status-task3.md`

**Research targets:**
- NIST PQC finalization status (as of 2024–2026)
- Signature sizes vs BOTH baselines (ECDSA 72B and Schnorr 64B)
- Key generation, signing, verification performance
- Which schemes are stateless (important for Bitcoin)
- Suitability for Bitcoin's specific constraints

**For each scheme, document:**
```markdown
# [Scheme Name] ([NIST designation] / [FIPS number])

**Last updated:** YYYY-MM-DD
**Confidence shelf-life:** Stable (NIST standard)

**Type:** Lattice-based / Hash-based / etc.
**Status:** NIST FIPS XXX (finalized YYYY) — [link to official FIPS doc]
**Public key size:** X bytes vs ECDSA 33 bytes / Taproot x-only 32 bytes
**Signature size:** X bytes vs ECDSA DER 72 bytes / Schnorr 64 bytes
  - Multiplier vs ECDSA: Xc
  - Multiplier vs Schnorr: Xc
**Performance:** keygen / sign / verify (ops/sec or ms — specify which)
**Stateless?:** Yes/No — explanation of why this matters for Bitcoin
**Bitcoin fit score:** 1-10 with rationale
**Key concerns for Bitcoin:** ...
**Source 1:** [URL]
**Source 2:** [URL confirming sizes]
```

**Step 1:** WebSearch "NIST FIPS 204 ML-DSA Dilithium signature size specification 2024"

**Step 2:** WebFetch the actual NIST FIPS pages or IETF drafts for exact size numbers.

**Step 3:** WebSearch "FALCON FN-DSA Bitcoin compact signature post-quantum candidate"

**Step 4:** Note: `solutions/lattice-based.md` (Task 7) must cross-link here rather than duplicate. Only write Bitcoin-specific analysis in the solutions file.

**Step 5:** Deposit all signature sizes into `corpus/.shared/constants-task3.md` (with both baseline comparisons)

**Step 6:** Write `corpus/.shared/status-task3.md` (task name, files created, key numbers)

---

## Task 4: Bitcoin Improvement Proposals (BIPs)

**Files:**
- Create: `corpus/bips/overview.md`
- Create: `corpus/bips/bip-360-qubit.md`
- Create: `corpus/bips/other-proposals.md`
- Write: `corpus/.shared/status-task4.md`

**Research targets:**
- BIP-360 (QuBit / P2MR) by Hunter Beast — current name, current status
- Any other quantum-related BIPs (search BIP repo)
- Bitcoin mailing list threads specifically about BIPs
- Status of each proposal (draft/proposed/rejected/withdrawn)
- Technical objections raised

**For BIP-360 specifically:**
- What is its current name? (has changed: P2QRH → P2TSH → P2MR)
- What address format is proposed?
- Which PQC scheme(s) does it include or defer?
- What is the migration path?
- What are the activation mechanism proposals?
- GitHub PR number and status
- Pieter Wuille's specific objection (DL-based opcodes)
- Tim Ruffing's 2025 Taproot script-path finding (may be a paper or mailing list post)

**Step 1:** WebSearch "BIP-360 bitcoin/bips GitHub Pull Request 1670 quantum P2MR 2026"

**Step 2:** WebFetch github.com/bitcoin/bips to find the actual BIP-360 text

**Step 3:** WebSearch "Bitcoin quantum resistant BIP post-quantum 2023 2024 2025 QRAMP QSAVE"

**Step 4:** WebSearch "Tim Ruffing Taproot script-path post-quantum secure 2025 Blockstream". WebFetch the result. If nothing is found, document as "Tim Ruffing Taproot script-path claim — not verified by search" rather than asserting or omitting.

**Step 5:** Write files. Flag the repeated renaming as a signal of design evolution, not instability.

**Step 6:** Write `corpus/.shared/status-task4.md`

---

## Task 5: Key Personalities

**Files:**
- Create: `corpus/personalities/README.md` (index)
- Create one file per personality discovered

**Note:** This task benefits from reviewing findings from Tasks 1, 4, and 6 before starting — particularly for identifying which academics engaged with Bitcoin specifically, and who has commented on BIP-360. If running in parallel, explicitly WebSearch for the academics named in Task 1's targets.

**Research targets:**
- Hunter Beast (BIP-360 author)
- Adam Back (Blockstream CEO, hashcash inventor — views on quantum)
- Andrew Poelstra (Blockstream research, MuSig, Taproot)
- Pieter Wuille (secp256k1 library, Taproot BIP author)
- Peter Todd (protocol researcher, known skeptic on some changes)
- Matt Corallo (Bitcoin Core contributor)
- Luke Dashjr (Bitcoin Core developer)
- Tim Ruffing (Blockstream researcher — 2025 Taproot script-path paper)
- Any cryptographers/quantum researchers who've engaged with Bitcoin
- Academic researchers: Webber, Banegas, Roetteler teams

**For each person, document:**
```markdown
# [Name]

**Last updated:** YYYY-MM-DD

**Role/Affiliation:** ...
**Known position on Bitcoin quantum threat:**
**Level of urgency they express:** [high/medium/low/skeptic]
**Key writings/talks:** [links — confirm each URL loads before writing it]
**Notable quotes:** [with source URL]
**GitHub/Twitter/Nostr:**

## Source verification
- Source 1: [URL] — confirms [what it says]
- Source 2: [URL] — confirms [what it says]
```

**Step 1:** WebSearch for each person's Bitcoin quantum statements
**Step 2:** WebFetch linked articles/posts to confirm quotes and positions
**Step 3:** Flag any personality with only one source as "unverified position"
**Step 4:** Write personality files; index in README.md
**Step 5:** Write `corpus/.shared/status-task5.md`

---

## Task 6: Timeline & Threat Assessment

**Files:**
- Create: `corpus/timeline/overview.md`
- Create: `corpus/timeline/qubit-estimates.md`
- Create: `corpus/timeline/roadmaps.md`
- Create: `corpus/timeline/do-nothing-scenario.md`
- Update: `corpus/.shared/constants-task6.md` (timeline numbers — NOT constants.md directly)
- Write: `corpus/.shared/status-task6.md`

**Research targets:**
- Qubit requirements with range and methodology differences
- Current quantum hardware state (2025–2026)
- Gap between current and "Bitcoin-breaking" capability
- Expert predictions with named sources
- Why "harvest now, decrypt later" is less relevant for Bitcoin
- The "store of value" long tail: HODLers hold keys for decades

**`corpus/timeline/do-nothing-scenario.md` — new file:**
Model explicitly what happens if Bitcoin does nothing. At each capability threshold:
- **2035 (optimistic CRQC):** P2PK coins (~1.7M BTC) immediately vulnerable. In-flight transactions vulnerable during broadcast window. New addresses safe only if never reused.
- **2040 (moderate):** Same, plus any HODLed P2PKH coins with known pubkeys from prior spends.
- **2050+ (conservative):** Similar picture but longer migration window was available.
- What the estimated market impact would be at each threshold.
- Why "we'll upgrade when it's needed" fails: Bitcoin consensus changes take 7–14 years.

**Confidence shelf-life fields required:**
- Hardware roadmaps: 6 months
- Qubit estimates (from papers): 2 years
- NIST standards: stable
- BIP status: 3 months
- Expert predictions: 1 year

**Step 1:** WebSearch "how many logical physical qubits break Bitcoin ECDSA secp256k1 2024 2025"

**Step 2:** WebSearch "Google Willow IBM quantum roadmap 2025 2026 fault tolerant progress"

**Step 3:** WebSearch "quantum threat Bitcoin do nothing scenario market impact"

**Step 4:** Synthesize qubit gap table and timeline with confidence intervals

**Step 5:** Deposit timeline numbers into `corpus/.shared/constants-task6.md`

**Step 6:** Write `corpus/.shared/status-task6.md` (task name, files created, key numbers)

---

## Task 7: Proposed Solutions Deep Dive

**Files:**
- Create: `corpus/solutions/overview.md`
- Create: `corpus/solutions/hash-based.md`
- Create: `corpus/solutions/lattice-based.md` ← cross-link to nist-pqc/, do NOT duplicate
- Create: `corpus/solutions/hybrid-approaches.md`
- Create: `corpus/solutions/migration-strategies.md`
- Write: `corpus/.shared/status-task7.md`

**Avoid duplication:** `solutions/lattice-based.md` covers Bitcoin-specific fit analysis and tradeoffs. The cryptographic detail lives in `nist-pqc/dilithium.md` and `nist-pqc/falcon.md`. Cross-link with `[→ See nist-pqc/falcon.md for full technical spec]`.

**Hash-based:**
- Lamport signatures (1979): 1-use, ~8KB signatures
- XMSS (RFC 8391): stateful, tree-based — why stateful is dangerous for Bitcoin wallets
- SPHINCS+ / SLH-DSA: stateless, multiple parameter sets (document both fast and small variants)
- W-OTS: key component of XMSS

**Lattice-based (Bitcoin fit summary only — point to nist-pqc/ for spec):**
- FALCON: most compact but implementation complexity (floating-point side-channel vulnerabilities — search broadly for research on this, as specified in the migration section below)
- Dilithium: larger but implementation-safer, FIPS 204 finalized
- The aggregation gap: neither supports MuSig-style batching — quantify the Lightning/multisig impact

**Migration:**
- Use BTC-at-risk numbers from constants-task2.md (do not hardcode)
- Sunset P2PK — include the Satoshi coins controversy explicitly
- Voluntary vs mandatory migration approaches:
  - WebSearch "Jameson Lopp Bitcoin quantum migration proposal 2024 2025" — note whether this is a formal BIP with a number or an informal proposal; document as found
  - WebSearch "QRAMP Bitcoin quantum migration Agustin Cruz hard fork" — if found, summarize; if not, document as not found
  - WebSearch "QSAVE Bitcoin quantum resistant custodial escrow proposal" — if found, summarize; if not, document as not found
- FALCON and Dilithium implementation complexity — search for "FALCON floating-point side-channel attack paper" (not a single paper named "FALCON Down" — search broadly and document what you find)

**Step 1–3:** WebSearch for each solution family + Bitcoin fit

**Step 4:** Write `corpus/.shared/status-task7.md`

---

## Task 8: Active Code Work & Implementations

**Files:**
- Create: `corpus/code/overview.md`
- Create: `corpus/code/reference-implementations.md`
- Create: `corpus/code/forks-experiments.md`
- Write: `corpus/.shared/status-task8.md`

**Research targets:**
- GitHub search: `bitcoin quantum post-quantum`
- Hunter Beast's libbitcoinpqc (cryptoquick)
- Any Bitcoin forks with PQC signatures
- secp256k1 library — any PQC PRs? (expect: none)
- liboqs (Open Quantum Safe) — integration experiments
- FALCON reference implementation in C
- Any Bitcoin script emulators testing PQC
- Rust implementations: `bitcoin` crate + PQC
- BTQ Quantum Core — a company making commercial claims about quantum Bitcoin attacks; note disputed/marketing nature; WebSearch "BTQ Bitcoin quantum testnet 2025 2026" and flag any findings as coming from a commercially interested party

**Explicitly verify:** Search bitcoin/bitcoin PRs for "quantum" or "post-quantum". Document whether any exist. This is a key finding either way.

**Confidence shelf-life:** 3 months (code moves fast)

**Step 1–4:** WebSearch + WebFetch for each project

**Step 5:** Write `corpus/.shared/status-task8.md`

---

## Task 9: Community Debates & Mailing Lists

**Files:**
- Create: `corpus/debates/overview.md`
- Create: `corpus/debates/mailing-list.md`
- Create: `corpus/debates/reddit-twitter.md`
- Create: `corpus/debates/skeptics.md`
- Write: `corpus/.shared/status-task9.md`

**Note:** This task benefits from knowing what BIP-360 proposes (Task 4) and what the key qubit estimates are (Task 1/6). If running in parallel, use "BIP-360" and "quantum Bitcoin" as search anchors.

**Epistemic safety:** For each position documented, require at least one verifiable URL. Flag positions sourced only from secondary summaries as "secondhand — unverified."

**For adversarial/commercial sources:** Note when a source has a commercial interest in their stated position (e.g., a quantum computing company claiming Bitcoin is "already vulnerable," or a Bitcoin maximalist dismissing all quantum risk). Present the position but flag the interest.

**Key debate questions to map:**
1. Is the threat imminent enough to act on now?
2. Which PQC scheme to standardize on?
3. What to do about exposed P2PK coins (the Satoshi coins dilemma)?
4. Who decides and how? (governance)
5. Signature size increase: acceptable?
6. Should migration be mandatory with a deadline?
7. What happens if Bitcoin doesn't act and quantum capability materializes?

**On bottleneck assessment:** Do NOT pre-label governance as the bottleneck. Instead, research and assess: is the primary bottleneck (a) governance — inability to achieve consensus, (b) technical readiness — no production-ready PQC implementation exists in Bitcoin, or (c) community consensus on threat level — disagreement over whether this is urgent? Document evidence for each and let the research determine the answer.

**Step 1–4:** WebSearch + WebFetch for mailing list threads, forum posts, social discussions

**Step 5:** Write `corpus/.shared/status-task9.md`

---

## Task 10: Build the Master Index

This task runs AFTER tasks 1–9 are complete. Verify STATUS.md shows all tasks complete before running.

**Files:**
- Merge constants: read `corpus/.shared/constants-task1.md` through `constants-task9.md`, deduplicate by number name (keep the entry with more sources), write merged result to `corpus/.shared/constants.md`
- Merge status: read `corpus/.shared/status-task1.md` through `status-task9.md`, write merged result to `corpus/STATUS.md` marking all completed tasks as `[x] complete` and any missing shards as `[ ] incomplete`
- Create/update: `corpus/README.md`

```markdown
# Bitcoin Quantum Threat: Research Corpus

**Last updated:** YYYY-MM-DD
**Status:** [check STATUS.md — do not trust this corpus if any task is incomplete]

## ⚠️ Completeness Check
Before citing this corpus, verify all tasks are marked complete in [STATUS.md](STATUS.md).

## Quick Reference
- **The threat in one paragraph:** ...
- **Most urgent concern:** ...
- **Leading solution:** ...
- **Timeline estimate:** ...
- **State of proposals:** ...

## Corpus Index
[Full linked index to all files with one-line descriptions]

## Reading Order
For a newcomer:
1. EXECUTIVE-BRIEF.md (500 words)
2. threat-model/overview.md
3. timeline/overview.md
4. timeline/do-nothing-scenario.md
5. solutions/overview.md
6. bips/bip-360-qubit.md
7. debates/overview.md
8. SYNTHESIS.md (full analysis)
```

---

## Task 11: Synthesis Document

**Files:**
- Create: `corpus/SYNTHESIS.md` (5000–8000 words — comprehensive)
- Create: `corpus/EXECUTIVE-BRIEF.md` (500 words — entry point for newcomers)

**Read `corpus/.shared/constants.md` first.** Use only the numbers deposited there, which have been verified and source-cited. Do not introduce new numbers in the synthesis.

**SYNTHESIS.md structure (5000–8000 words):**

1. The Threat in Plain English (with numbers) — ~800 words
2. What's Already at Risk — address exposure breakdown, Satoshi coins controversy — ~600 words
3. How Far Away Is This? — qubit gap, hardware progress, why experts disagree — ~700 words
4. The "Do Nothing" Scenario — explicit cost of inaction at 2035/2040/2050 — ~500 words
5. The Solution Landscape — PQC families, FALCON vs Dilithium, aggregation gap — ~1000 words
6. The State of Proposals and Code — BIP-360/P2MR analysis, Wuille's objection, Task 8's finding on PRs to bitcoin/bitcoin (document whatever was found) — ~800 words
7. The Debate and Its Fault Lines — urgency spectrum, Satoshi coins, primary bottleneck analysis (governance vs. technical vs. consensus), and whether Blockstream's CEO and researchers hold notably different positions on urgency — ~800 words
8. What Would Need to Happen — the 4-step action path, realistic timeline, external catalysts — ~600 words
9. The Unresolved Questions — bullet list of what nobody has answered yet — ~300 words
10. Bottom Line — 3–5 paragraphs — ~400 words

**EXECUTIVE-BRIEF.md structure (500 words):**
- 3 sentences on the threat
- 3 sentences on what's at risk now
- 3 sentences on the solution landscape
- 3 sentences on the state of play
- "→ Read SYNTHESIS.md for the full analysis. Start at threat-model/overview.md for technical depth."

---

## Task 12: Personalities Cross-Reference

**Files:**
- Create: `corpus/personalities/positions-matrix.md`

A matrix/table with: Person | Role | Urgency | Preferred Solution | Commercial Interest? | Key Source URL

The "Commercial Interest?" column documents whether the person has a financial stake in their stated position (e.g., employed by a company commercializing PQC, employed by Blockstream which maintains ECDSA-based products, etc.). This enables readers to weight positions appropriately.

---

## Execution Notes

**Partially parallelizable:** Tasks 1–9 can run concurrently. Each writes to its own shard (`corpus/.shared/constants-taskN.md`) — never the same file as another task. Task 10 merges all shards. Tasks 10–12 are sequential after 1–9.

**Cross-task dependencies (managed via constants.md):**
- Task 10 (index) needs 1–9 complete
- Task 11 (synthesis) reads from constants.md — needs 1–9 complete
- Task 12 (matrix) needs Task 5 complete

**Web search strategy for subagents:**
- Use native `WebSearch` tool, then `WebFetch` specific pages
- Target: arxiv.org, eprint.iacr.org, github.com/bitcoin/bips, groups.google.com/g/bitcoindev, delvingbitcoin.org
- Never write a number without a URL citation
- Flag single-source numbers in constants.md

**Staleness policy (confidence shelf-life):**
- Hardware roadmaps, BIP status: 6 months
- Code repo status: 3 months
- Academic papers: 2 years
- NIST FIPS standards: stable (flag if new errata)
- Expert positions: 1 year
- BTC exposure estimates: 6 months (address set changes with spending)

---

## Success Criteria

The corpus is complete when:
- [ ] Task 0 (tooling verification) passed
- [ ] `corpus/.shared/constants.md` has qubit estimates, signature sizes, and BTC exposure with 2+ sources each
- [ ] 5+ academic papers summarized with concrete numbers and URL citations
- [ ] All 3 NIST PQC schemes documented with BOTH signature baselines (ECDSA 72B and Schnorr 64B)
- [ ] BIP-360/P2MR fully documented including Wuille's objection and current activation status
- [ ] 8+ personalities with their positions, sources verified
- [ ] Timeline section has qubit estimates from 3+ sources
- [ ] `do-nothing-scenario.md` models consequences at 2035/2040/2050 thresholds
- [ ] Code section explicitly states whether any PRs exist in bitcoin/bitcoin
- [ ] Debate section maps all major fault lines with epistemic source notes
- [ ] Master index links to all files
- [ ] STATUS.md shows all tasks complete
- [ ] SYNTHESIS.md is 5000–8000 words using only constants.md numbers
- [ ] EXECUTIVE-BRIEF.md is 500 words
