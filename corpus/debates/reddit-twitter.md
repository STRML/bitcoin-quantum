# Reddit, Twitter/X, and Social Media Discussions on Bitcoin & Quantum Computing

**Confidence shelf-life:** 6 months

## Overview

The quantum threat debate has spilled well beyond developer mailing lists into mainstream crypto social media. Reddit threads on r/Bitcoin and r/btc, Twitter/X posts from prominent developers and analysts, and Bitcoin-focused platforms like Stacker News and Nostr have all seen significant quantum discussion, especially following Google's Willow announcement (December 2024) and the Quantum Bitcoin Summit (July 2025).

## Twitter/X -- Key Threads and Voices

### Jameson Lopp (@lopp)

**July 2025** -- Announced the Post-Quantum Migration BIP:
> "Today we publish a Bitcoin Improvement Proposal addressing incentive & safety issues for migrating the ecosystem to post quantum cryptography. BIP timeframes are relative to a future point at which quantum computers are deemed a significant threat."
- URL: https://x.com/lopp/status/1945125667294556629

**March 2025** -- Published "Against Allowing Quantum Recovery of Bitcoin" (blog.lopp.net):
- Argued burning vulnerable BTC is preferable to allowing quantum adversaries (likely nation-states or mega-corps) to recover them
- Rejects the term "confiscation" -- prefers "burning" as it places funds out of reach of everyone
- Sparked major debate about property rights vs. network security
- URL: https://blog.lopp.net/against-quantum-recovery-of-bitcoin/

### Willy Woo (@woonomic)

**January 2026** -- Flagged quantum risk as top Bitcoin development priority:
- Pointed to surging developer activity: quantum discussion went from near-zero to >10% of mailing list messages since mid-2025
- Urged Bitcoin holders to migrate from Taproot addresses before the quantum era
- Stated: "Fixing BTC's quantum issue tops all Bitcoin development priorities"
- Received pushback from developers who saw no immediate rush

**Position:** Quantum preparedness should be the #1 priority for Bitcoin development.

References:
- https://finance.yahoo.com/news/willy-woo-urges-bitcoin-holders-125433871.html
- https://news.bitcoin.com/fixing-btcs-quantum-issue-tops-all-bitcoin-development-priorities-says-willy-woo/

### Adam Back (@adam3us)

**December 2024 - 2025** -- Repeatedly dismissed quantum FUD:
- Called quantum computing threat "ridiculously early" and "riddled with unresolved research problems"
- Estimated 20-40 year timeline before cryptographically relevant quantum computers (CRQCs)
- Argued NIST PQC standards are already available and can be integrated "long before CRQCs arrive"
- Stated there is no need for emergency action

**Position:** The threat is real but decades away. Prepare calmly, don't panic.

References:
- https://cryptoslate.com/why-adam-backs-thinks-bitcoins-20-year-quantum-runway-matters-more-than-todays-headlines/
- https://coinmarketcap.com/academy/article/bitcoin-faces-no-quantum-threat-for-next-20-40-years-says-adam-back
- https://cointelegraph.com/news/bitcoin-quantum-threat-decades-post-quantum-migration

### Luke Dashjr (@LukeDashjr)

**December 2025:**
> "Quantum isn't a real threat. Bitcoin has much bigger problems to address."

**Position:** Outright dismissal. Other protocol issues (e.g., block size, Ordinals controversy) are more pressing.

### Hunter Beast (cryptoquick) (@cryptaboristx)

**2024-2025** -- Primary author of BIP-360 (P2QRH/P2TSH):
- Consistently advocated for proactive quantum preparation
- Engaged in detailed technical threads about implementation tradeoffs
- Willing to compromise on naming (accepted P2TSH rename)

### Project Eleven (@projecteleven)

**April 2025** -- Launched the Q-Day Prize:
- Offered 1 BTC to anyone who can break ECC with a real quantum computer before April 5, 2026
- Estimated 6.2+ million BTC ($500B) at risk from quantum attacks
- Highlighted over 10 million Bitcoin addresses with exposed public keys
- The bounty itself became a major discussion catalyst

Reference: https://bitcoinmagazine.com/news/project-eleven-to-award-1-btc-to-tackle-bitcoins-quantum-vulnerability

## Reddit Discussions

### r/Bitcoin

Recurring themes in quantum threads on r/Bitcoin:

1. **"Bitcoin will just fork and everyone will move"** -- The most common dismissive response. Many retail holders believe Bitcoin can simply upgrade when needed, underestimating the governance complexity.

2. **"Satoshi's coins should never be touched"** -- Strong libertarian faction views any freezing/burning of dormant coins as violating Bitcoin's core property rights principles, regardless of quantum threat.

3. **"If quantum computers can break Bitcoin, they'll break everything"** -- Common deflection arguing the entire internet (banking, TLS, military systems) would fail simultaneously, making Bitcoin a secondary concern.

4. **"This is FUD to crash the price"** -- Significant faction views quantum discussion as manufactured fear, especially after Google's Willow chip announcement in December 2024 temporarily spooked markets.

5. **Post-Willow panic (December 2024):** Google's announcement of the Willow quantum chip triggered a wave of "Is Bitcoin dead?" posts. Markets briefly noticed. Most informed responses emphasized Willow's 105 qubits are far from the millions needed for ECDSA attacks.

6. **Jameson Lopp's blog post discussions (March 2025):** "Against Quantum Recovery" generated heated threads. Comments split between:
   - "He's right, burn them -- personal responsibility is a core Bitcoin value"
   - "You can't just destroy $40+ billion in BTC, that's insane"
   - "Who decides what gets burned? This is a governance nightmare"

### r/btc

Similar themes but with additional emphasis on:
- Block size implications of PQC signatures (given the community's history with the block size war)
- Concern that quantum upgrades could be used as a trojan horse for other protocol changes
- More skepticism toward Bitcoin Core developer authority over protocol decisions

### BitcoinTalk (bitcointalk.org)

**Thread: "J. Lopp's Post-Quantum Migration BIP"** (July 2025)
- URL: https://bitcointalk.org/index.php?topic=5550298.0
- Discussed the migration proposal
- Mix of support and skepticism, with concerns about implementation timeline

### Stacker News

**Thread: "Quantum Bitcoin Summit"** (June 2025)
- URL: https://stacker.news/items/1002657
- Pre-summit discussion about the Presidio Bitcoin event
- Community interest in attending and following outcomes

## Medium / Substack Analysis

### "Bitcoin Quantum: An Ultimate Governance Vote" (January 2026)

**Author:** Arthur M
**URL:** https://medium.com/@0xArthurM/bitcoin-quantum-an-ultimate-governance-choice-3fa7e598aa95

Framed the quantum upgrade decision as the ultimate test of Bitcoin governance -- requiring consensus from miners, developers, exchanges, and users. Argued that requiring ~90%+ agreement across all stakeholders makes timely action nearly impossible.

### "Bitcoin Developers Are Mostly Not Concerned About Quantum Risk" (2025)

**Author:** Murmurationstwo (Substack)
**URL:** https://murmurationstwo.substack.com/p/bitcoin-developers-are-mostly-not

Surveyed developer sentiment and found most Bitcoin Core contributors consider quantum computing a distant, manageable risk. Flagged a disconnect between developer calm and market anxiety.

### Presidio Bitcoin Newsletter: "Insights from the Quantum Bitcoin Summit" (2025)

**URL:** https://presidiobitcoin.substack.com/p/insights-from-the-quantum-bitcoin

Post-summit analysis detailing the presentations and debates, emphasizing the lack of consensus on timeline and approach.

## Nostr

Quantum discussions on Nostr have largely mirrored Twitter/X threads, with several Bitcoin developers cross-posting their positions. Notable activity includes:
- Hunter Beast (cryptoquick) sharing BIP-360 updates
- Discussion of the Lopp migration proposal
- General debate about urgency vs. patience

Nostr's censorship-resistant nature has attracted more unfiltered debate, including stronger "do nothing" positions and more extreme "burn all P2PK coins" advocacy.

## Key Social Media Fault Lines

| Debate Point | "Act Now" Camp | "Wait and See" Camp |
|-------------|---------------|-------------------|
| **Timeline** | 5-15 years; migration takes a decade | 20-40 years; plenty of time |
| **Satoshi coins** | Burn/freeze after deadline | Never touch; property rights sacrosanct |
| **Urgency** | "Prepare now or it's too late" | "Premature optimization; other priorities" |
| **Who decides** | Core devs propose, nodes enforce | Market decides via fork dynamics |
| **Market impact** | Quantum FUD is legitimate concern | Quantum FUD is manufactured panic |

## Sentiment Trajectory (2024-2026)

- **Pre-December 2024:** Quantum discussion minimal; niche concern
- **December 2024 (Willow):** Spike in public anxiety; developer community mostly dismissive
- **Q1-Q2 2025:** Mailing list proposals begin (QRAMP, BIP-360 updates); small but growing developer engagement
- **July 2025 (Summit + Lopp BIP):** Major inflection point; quantum discussion enters mainstream Bitcoin development discourse
- **H2 2025:** Sustained >10% of mailing list traffic; market analysts (Willy Woo) begin flagging priority
- **Early 2026:** Debate ongoing; no consensus but growing recognition that preparation timeline matters
