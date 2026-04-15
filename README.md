# x402-facilitator-concentration-
Statistical analysis of x402's facilitator dynamics, covering market concentration, ecosystem health, and organic vs. synthetic activity detection.

x402 enables HTPP-native micropayments. Facilitators are the intermediary services that process these payments. As the protocol evolved from a single facilitator (Coinbase) to 19+, three questions matter:

1) How concentrated is the market?
2) Is it getting healthier over time?
3) Is the transaction activity organic or synthetic?

This notebook applies three standard statistical methods to 341 days of daily facilitator-level data (May 2025 to April 2026) to answer those questions.

**Methodolody**

1) **HHI (Herfindahl-Hirschman Index)** measures market concentration on a 0-to-1 scale. If one player handles everything, HHI = 1. If activity is spread perfectly evenly, HHI approaches 0. It's the same metric the U.S. Department of Justice uses in antitrust review. We compute it daily on both transaction counts and volume.


2) **Shannon Entropy** measures how evenly activity is distributed across facilitators. It's the inverse lens to HHI: instead of asking "how dominant are the top players?", it asks "how evenly is the pie split?" We normalize it to a 0-1 scale where 0 = monopoly and 1 = every facilitator has an equal share. Rising entropy over time means the ecosystem is decentralizing.


3) **Benford's Law** tests whether transaction patterns look organic. In real-world data, the leading digit "1" naturally appears about 30% of the time, while "9" appears only about 5%. Bots, wash trading, and automated systems tend to violate this pattern. We run a chi-squared test against the expected distribution for each facilitator and flag those that deviate significantly.


**Data**
- Artemis Analytics x402 Data (Daily Facilitator Transactions and Daily Facilitator Volume)
- 19 facilitators, 341 days
- _Note: Unlabeled or unidentified facilitator transactions, labeled "Other" in the original Artemis dataset, have been removed for this analysis_ 


Author
Paul Timofeev — Research Lead @ Shoal Research
