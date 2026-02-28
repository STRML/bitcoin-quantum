# Quantum Hardware Roadmaps and Gap Analysis

**Confidence shelf-life:** 6 months

## Current State of Quantum Hardware (2024-2026)

### Google — Superconducting Qubits

**Current flagship**: Willow chip (December 2024)
- **105 superconducting qubits**
- T1 coherence time: ~100 microseconds (5x improvement over Sycamore's 20 microseconds)
- Achieved exponential error reduction with scaling — the first time this has been demonstrated. Error rates halved with each step from 3x3 to 5x5 to 7x7 encoded qubit grids.
- Benchmark: completed a computation in under 5 minutes that would take the fastest classical supercomputer 10 septillion (10^25) years

**Error correction milestone**: First demonstration of "below threshold" quantum error correction on a surface code. This means adding more qubits actually reduces errors rather than increasing them — a prerequisite for fault-tolerant quantum computing that had been pursued since 1994.

**Roadmap**: Google has not published detailed long-term qubit count targets, but has stated the goal of building a "useful, error-corrected quantum computer" as the next major milestone. Their focus is on quality over quantity — improving error rates before scaling qubit count.

### IBM — Superconducting Qubits

**Current processors** (as of 2025):
- Eagle: 127 qubits
- Heron r1: 133 qubits
- Heron r2/r3: 156 qubits
- Nighthawk (expected late 2025): 120 qubits with 218 next-generation tunable couplers, enabling 30% more complex circuits

**Published roadmap milestones**:
| Year | Target | Details |
|------|--------|---------|
| 2025 | Nighthawk processor | 120 qubits, improved connectivity via couplers |
| 2026 | Multi-module Nighthawk | Up to 360 qubits (3 x 120-qubit modules), 7,500 gates. First demonstration of scientific quantum advantage and a fault-tolerant module |
| 2029 | Large-scale fault-tolerant quantum computer | IBM's stated goal for the first production fault-tolerant system |
| 2033+ | Quantum-centric supercomputing | Integration of quantum and classical computing at scale |

**Error correction strategy**: IBM is heavily investing in LDPC (low-density parity-check) codes as an alternative to surface codes. Their research shows ~10x reduction in physical qubit overhead compared to surface codes. This is significant for long-term scalability.

### Quantinuum — Trapped-Ion Qubits

**Current flagship**: H2-1 system (2025)
- **56 trapped-ion qubits** — industry first for trapped-ion systems
- **99.9% two-qubit gate fidelity** across all qubit pairs ("three 9s") — the highest in the industry
- Quantum volume exceeding 2 million
- All-to-all connectivity (any qubit can interact with any other qubit)

**Key advantages**:
- Trapped ions have inherently higher fidelity than superconducting qubits
- All-to-all connectivity eliminates SWAP overhead, reducing circuit depth
- Longer coherence times (seconds vs microseconds)

**Roadmap**: Quantinuum targets universal fault-tolerant quantum computing by 2030 with the Apollo system. Their strategy emphasizes high-fidelity operations over raw qubit count, arguing that fewer high-quality qubits outperform more noisy ones.

**Collaboration with Microsoft**: Quantinuum and Microsoft jointly demonstrated advances in logical qubit operations, combining Quantinuum's trapped-ion hardware with Microsoft's error correction software.

### IonQ — Trapped-Ion Qubits

**Current state** (2025):
- Developing Tempo system: ~100 physical qubits
- Using barium ions with photonic interconnects

**Aggressive roadmap**:
| Year | Physical Qubits | Logical Qubits (estimated) |
|------|-----------------|---------------------------|
| 2025 | ~100 (Tempo) | N/A |
| 2028 | ~20,000 (two entangled chips) | ~1,600 |
| 2030 | ~2,000,000 | ~40,000-80,000 |

**Strategy**: IonQ acquired Oxford Ionics (chip-integrated ion traps) and Lightsynq (photonic interconnects) to enable rapid scaling. Their approach connects multiple smaller processors via photonic links rather than building one enormous chip.

**Note**: IonQ's 2030 target of 2 million physical qubits and the claim of a "cryptographically relevant quantum computer by 2028" are the most aggressive projections in the industry and should be viewed with caution.

### Microsoft — Topological Qubits

**Major announcement**: Majorana 1 chip (February 2025)
- World's first quantum processor powered by a "topological core"
- Uses a new material class called **topoconductors** (indium arsenide and aluminum, fabricated atom by atom)
- Currently: **8 topological qubits** on the chip
- Designed to scale to **1 million qubits on a single chip**

**The promise of topological qubits**:
- Hardware-protected error correction (errors are prevented at the physical level rather than corrected computationally)
- ~10x reduction in error correction overhead compared to surface codes
- Digitally controlled (like classical transistors), potentially enabling manufacturing scale-up

**Current status**:
- Participating in DARPA's Underexplored Systems for Utility-Scale Quantum Computing program
- Claims to be on track for a fault-tolerant prototype "in years, not decades"
- **Important caveat**: Independent physicists have raised doubts about some of the experimental evidence underlying Microsoft's topological qubit claims (reported in Nature, 2025). The topological approach remains the most speculative of all major quantum computing strategies.

### China — Superconducting and Photonic

**Zuchongzhi 3.0** (December 2024):
- **105 qubits** (matching Google's Willow)
- Single-qubit gate fidelity: 99.90%
- Two-qubit gate fidelity: 99.62%
- Readout fidelity: 99.18%
- Claims: 10^15 times faster than fastest classical supercomputer for random circuit sampling
- Deployed for commercial use via the "Tianyan" quantum cloud platform

**Zuchongzhi 3.2** (2025):
- **107 qubits**
- Achieved quantum error correction below fault-tolerance threshold on a distance-7 surface code
- Introduced novel "all-microwave quantum state leakage suppression architecture"

**Jiuzhang** (photonic approach): Separate track using photonic quantum computing, primarily for boson sampling. Less relevant to cryptographic attacks but demonstrates China's broad quantum investment.

**Strategic context**: China is investing heavily in quantum computing as a national priority. While current qubit counts are comparable to Western competitors, China's government-backed approach could accelerate scaling if sufficient resources are committed.

---

## Gap Analysis: Current State vs. Bitcoin Attack Requirements

### The Numbers

| Metric | Current Best (2025) | Needed for Bitcoin Attack | Gap |
|--------|-------------------|--------------------------|-----|
| Physical qubits | ~156 (IBM Heron r3) | 13M-317M (Webber 2022) | ~100,000x-2,000,000x |
| Two-qubit gate fidelity | 99.9% (Quantinuum) | 99.9%+ (for low overhead) | Near target, but at tiny scale |
| Logical qubits demonstrated | ~12 (small demos) | ~2,330 (Roetteler 2017) | ~200x |
| Coherence time | ~100 microseconds (superconducting), seconds (trapped-ion) | Hours (for slow attacks) | 1,000x-10,000x improvement needed |
| Qubit connectivity | Nearest-neighbor (superconducting), all-to-all (trapped-ion) | All-to-all preferred | Trapped-ion already there, but fewer qubits |

### What Needs to Happen to Bridge the Gap

**1. Manufacturing scale-up** (the biggest challenge)
- Current: chips with ~100-150 qubits fabricated individually
- Needed: millions of qubits on interconnected chips
- Challenge: yield rates, defect management, cryogenic infrastructure
- Analogy: similar to going from the first transistor (1947) to integrated circuits with millions of transistors — that took ~30 years

**2. Error rate improvement**
- Current best: ~10^-3 (0.1%) two-qubit gate error
- Needed: ~10^-4 to 10^-6 for practical error correction at scale
- Each order of magnitude improvement roughly halves the physical-to-logical qubit overhead
- Progress: Willow showed error rates can decrease with scale (below threshold), but only demonstrated at small scale

**3. Qubit connectivity and modularity**
- Scaling requires connecting multiple quantum processors
- Photonic interconnects (IonQ/Lightsynq approach) or microwave links
- No large-scale multi-chip quantum system has been demonstrated
- IBM's modular approach (360 qubits by 2026) is the closest near-term test

**4. Error correction code improvement**
- Surface codes work but are expensive (~1,000-1,500 physical qubits per logical qubit)
- LDPC codes could reduce this to ~100-250 physical per logical qubit (IBM research)
- Topological qubits could reduce overhead further (Microsoft, unproven)
- Practical large-scale error correction has never been demonstrated

**5. Classical control systems**
- Millions of qubits require massive classical control infrastructure
- Real-time error decoding at nanosecond timescales
- Current classical control systems handle ~100-1,000 qubits
- Scaling to millions requires new architectures for control electronics

### Roadmap-Based Timeline Projection

| Milestone | Optimistic | Moderate | Conservative |
|-----------|-----------|----------|-------------|
| 1,000 physical qubits | 2026-2027 | 2027-2028 | 2028-2030 |
| 10,000 physical qubits | 2028-2029 | 2030-2032 | 2033-2035 |
| 100,000 physical qubits | 2030-2032 | 2033-2037 | 2038-2045 |
| 1,000,000 physical qubits | 2032-2035 | 2037-2042 | 2045-2055+ |
| 13M+ qubits (Bitcoin threat) | 2035-2040 | 2042-2050 | 2055+ / never |

**Note**: These projections assume continued exponential progress. Historical precedent suggests quantum computing progress has been slower than optimistic projections but faster than pessimistic ones. Moore's Law-like exponential scaling has **not** been established for quantum computing, and there may be fundamental engineering barriers at certain scales.

### Risk Factors That Could Accelerate the Timeline

1. **Breakthrough in error correction**: If topological qubits work as promised, or if a fundamentally new error correction scheme emerges, physical qubit requirements could drop by 10-100x
2. **State-level investment**: A Manhattan Project-scale effort (multiple nations are moving in this direction) could compress timelines
3. **Algorithmic breakthroughs**: A better-than-Shor algorithm for ECDLP could reduce qubit requirements
4. **Unexpected hardware breakthrough**: A new qubit technology that is inherently more scalable (e.g., if Microsoft's topological approach succeeds)

### Risk Factors That Could Delay the Timeline

1. **Engineering barriers at scale**: Connecting millions of qubits may encounter unforeseen physical limitations
2. **Error rate plateaus**: Physical error rates may hit fundamental limits above what's needed
3. **Economic constraints**: Building million-qubit systems may be prohibitively expensive without clear commercial return
4. **Decoherence challenges**: Maintaining quantum states across millions of qubits for the duration needed may prove harder than expected

## References

- Google Quantum AI. "Meet Willow, our state-of-the-art quantum chip." Google Blog, December 2024.
- IBM. "IBM Quantum Roadmap 2025-2026." ibm.com/roadmaps/quantum
- IBM. "IBM delivers new quantum processors, software, and algorithm breakthroughs." IBM Newsroom, November 2025.
- Quantinuum. "Quantinuum launches industry-first trapped-ion 56-qubit quantum computer." Press release, 2025.
- IonQ. "IonQ's Accelerated Roadmap: Turning Quantum Ambition into Reality." ionq.com/blog
- Microsoft. "Microsoft unveils Majorana 1, the world's first quantum processor powered by topological qubits." Azure Quantum Blog, February 2025.
- Nature. "Microsoft quantum computing 'breakthrough' faces fresh [scrutiny]." 2025.
- USTC/CAS. "China's superconducting quantum prototype 'Zuchongzhi 3.2' achieves key breakthrough." 2025.
