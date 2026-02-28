# Andrew Poelstra

**Last updated:** 2026-02-28

**Role/Affiliation:** Director of Research, Blockstream
**Background:** Mathematician and cryptographer specializing in Bitcoin protocol research. Key contributor to Taproot, MuSig, adaptor signatures, and the libsecp256k1 library (with Greg Maxwell and Pieter Wuille). Co-authored foundational work on Confidential Transactions and other privacy technologies for Bitcoin.
**GitHub:** https://github.com/apoelstra
**Twitter/X:** https://x.com/apoelstra

## Position on Bitcoin Quantum Threat
**Urgency level:** Low (with nuance)
**Summary:** Poelstra has largely avoided public engagement on the quantum threat debate. In 2021, he argued on the bitcoin-dev mailing list that Taproot actually provides better quantum resistance than legacy outputs, not worse. He considers Taproot keys (which are hashes of internal keys per BIP-341) to be already quantum-hardened relative to older address types. He has not publicly called for urgent action.

## Key Writings & Talks
- [2021-03] Bitcoin-dev mailing list: "Re: PSA: Taproot loss of quantum protections" — https://gnusha.org/pi/bitcoindev/YFCygncy/hyxFRWz@camus/ — Detailed rebuttal of claims that Taproot weakens quantum resistance
- [Ongoing] Blockstream Research publications — Various cryptographic research including adaptor signatures, MuSig2

## Notable Quotes
> "Taproot keys, when used according to the recommendation in BIP-0341, are already hashes of their internal keys." — bitcoin-dev mailing list, 2021

> [On the real quantum exposure]: The actual quantum vulnerability affecting Bitcoin's supply is "close to 100%" because xpubs are treated casually in practice — extracted from hardware wallets through web endpoints or PSBT updates. — bitcoin-dev mailing list, 2021

> [On adding extra hash layers for QC protection]: It would be "strictly redundant" and would "diminish privacy, confuse implementers, and burden node validation without meaningful security gains." — bitcoin-dev mailing list, 2021

## Engagement with BIP-360
No public commentary on BIP-360 specifically found. However, his 2021 mailing list post suggests he would likely view BIP-360's approach (removing keypath spends) as unnecessary given his argument that Taproot already provides adequate quantum resistance through its commitment structure. Tim Ruffing's 2025 paper (Poelstra's colleague at Blockstream) formally proved Taproot's post-quantum security as a commitment scheme.

## Sources
- https://gnusha.org/pi/bitcoindev/YFCygncy/hyxFRWz@camus/
- https://en.theblockbeats.news/news/61296
- https://www.weusecoins.com/andrew-poelstra/
- https://www.coindesk.com/people/andrew-poelstra
