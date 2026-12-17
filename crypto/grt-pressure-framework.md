---
title:         "GRT Inflation Analysis · December 2026 · Supply growing · projected to keep growing"
description:   "GRT supply is growing: 81.32M GRT minted and a 38.75M Foundation unlock in 90 days against a 70.76K GRT burn, +1.10% net. No cap; the lock runs to 2030."
canonical_url: "https://mrnasdog.com/research/grt/inflation"
tags:          ["crypto", "grt", "the-graph", "infrastructure"]
published:     true
---
*Originally published at [https://mrnasdog.com/research/grt/inflation](https://mrnasdog.com/research/grt/inflation)*

<!-- main-page -->
➜ Start with the The Graph coin page for the short answer (should you buy GRT?) and its price drivers: [mrnasdog.com/research/grt](https://mrnasdog.com/research/grt)

# GRT Inflation Analysis · December 2026 · Supply growing · projected to keep growing

**TL;DR:** GRT supply is growing, and it is set to keep growing. From Sep 18 to Dec 17 2026 The Graph minted about **81.32M GRT** in new rewards and the Graph Foundation's lock released **38.75M GRT**, while the network's two burns destroyed only **70,758 GRT**. Net, GRT supply grew about **+1.10%** in 90 days and should grow about **+1.06%** in the next 90, against an on-chain issuance rule of **120.73 GRT** per Ethereum block and no supply cap.

## The verdict, in one paragraph

The Graph added **120.07M GRT** of new supply in the 90 days to Dec 17 2026 and took back **70,758 GRT**, a net rise of **+1.10%** on a circulating supply of about **10.94B GRT**. The next 90 days project **+1.06%**: the same issuance rule, three more Foundation lock slices, and a slightly larger curation burn. Market data shows almost no change over the same window, **+0.02%**, a gap of **1.08 percentage points**. The market-data supply count has stood near 10.94B GRT since early Sep 2026 while the chain kept minting, so the coin page carries a warning note. In one line: GRT is inflationary by design, with a fixed mint rate and burns that barely register.

## Sell pressure: where new GRT comes from

Protocol inflation is the largest source of new GRT. The Graph's rewards contract on Arbitrum mints **120.73 GRT** for every Ethereum block, about **316M GRT** a year, and that rate did not change during the window. From Sep 18 to Dec 17 2026 the chain minted **81.32M GRT**: **57.51M GRT** went to indexers as indexing rewards, **18.30M GRT** went to the Foundation's new Innovation Allocation, and **5.51M GRT** went to a reclaim pot.

Two governance changes reshaped where the new GRT goes, not how much is made. Since Sep 1 2026 the Innovation Allocation takes 20% of every block's issuance, 24.146 GRT, for the Graph Foundation to spend on building the network; its first payment in the window included a one-time **3.48M GRT** catch-up for Sep 1–18. The Rewards Eligibility Oracle now refuses rewards to indexers that fail service checks, and those refused rewards are minted into the reclaim pot instead of being skipped. With the catch-up removed, the next 90 days of protocol inflation come to about **77.84M GRT**.

Vesting unlocks are the second source. The Graph Foundation received a **1.55B GRT** allocation at launch on Dec 17 2020, locked in a contract that releases **12.92M GRT** a period for ten years, until Dec 2030. Three slices left the lock in the window, on Sep 23, Oct 26 and Nov 19 2026, for **38.75M GRT**, and three more vest in the next 90 days, on Dec 17 2026, Jan 17 2027 and Feb 16 2027, for another **38.75M GRT**. Every other launch allocation of The Graph, for the team, early backers and Edge & Node, has fully vested.

Foundation and unscheduled unlocks add **0**: the Foundation's wallets hold GRT that already counts as circulating, so spending it moves coins between holders rather than creating supply. The long-term locked or bankruptcy row is also **0**: no estate or long-term lock holds GRT outside the Foundation lock already counted above.

## Buy pressure: where new GRT goes

The programmatic buyback row is **0**. The Graph has no buyback. A community post in Sep 2026 asked for a share of protocol revenue to buy and burn GRT, but no vote has been held on it.

The protocol fee burn is the only buy-side flow, and it is small. Curators pay a tax when they deposit GRT to signal on a subgraph, and 1% of every query-fee payment is burned. From Sep 18 to Dec 17 2026 the two burns destroyed **70,758 GRT**: **49,568 GRT** from curation and **21,190 GRT** from query fees. On Nov 18 2026 a governance vote raised the curation tax from 1% to 3%, so the next 90 days should burn about **87.03K GRT**. That is less than one GRT burned for every thousand created.

The Foundation buy row is **0**: the Graph Foundation receives GRT rather than buying it. The new long-term lock row is also **0**: about **1.88B GRT** sits on The Graph's staking contract, but staked and delegated GRT still counts as circulating, so staking takes nothing out of the float.

## Foundation and overhang

The largest overhang is the Graph Foundation lock itself, which still holds **632.92M GRT** and releases one 12.92M GRT slice a period until Dec 2030. That schedule is already booked as vesting unlocks, and the lock balance is read on-chain at every rebuild.

Released slices pass through a Foundation Safe, which holds **183.3K GRT**, to the Foundation's wallets, which hold about **9.51M GRT** across Ethereum and Arbitrum. The Innovation Allocation contract holds **349.4K GRT** because the Foundation draws its share out regularly. The reclaim pot holds **6.51M GRT** of refused indexer rewards, and The Graph has said no decision has been made on how that GRT will be used. Each of these balances is read on-chain at every rebuild. If any of them falls faster than its known pattern between refreshes, the outflow enters Foundation and unscheduled unlocks at the next refresh.

## How GRT compares to other uncapped staking-reward chains

GRT belongs to the family of work tokens that pay service providers in newly minted coins with no supply cap. What sets The Graph apart is how little it burns. Ethereum also mints new ETH for validators without a cap, but its base-fee burn takes back a visible share of issuance on busy days. The Graph's burns took back about 0.06% of the GRT it minted and unlocked in the same 90 days, so the mint rate is close to the whole story.

The Graph's issuance is also fixed per block rather than tied to how much is staked. Networks such as Livepeer move their reward rate up or down with staking participation, and many proof-of-stake chains cut rewards as stake rises. GRT issuance stays at 120.73 GRT a block until a governance vote changes it, and the two 2026 changes, GIP-0089 and the Rewards Eligibility Oracle, redirected rewards without cutting the total.

Finally, The Graph still has a dated insider unlock on top of inflation. Many uncapped chains that launched in 2020 have finished vesting; The Graph's Foundation lock runs to Dec 2030, adding about **38.75M GRT** every 90 days, roughly a third of the new supply.

## What to watch in the next 90 days

**Dec 17 2026, Jan 17 2027 and Feb 16 2027:** three Graph Foundation lock slices of 12.92M GRT vest; in 2026 each slice left the lock within about ten days of vesting.

**Dec 22 2026:** the fifth step of the Rewards Eligibility Oracle reaches full effect. Stricter service rules for large indexers can push more rewards into the reclaim pot, which changes who gets new GRT but not how much is minted.

**January 2027:** the broader rollout of Direct Indexer Payments is targeted. It changes how data buyers pay indexers; any change to the 1% query-fee burn would show up in the burn row.

**Any time:** a governance decision on the 6.51M GRT reclaim pot, or a vote on the community proposals to redirect 0.1% of issuance or to burn part of protocol revenue. None has a date yet.

## Summary

GRT is inflationary by design: The Graph mints 120.73 GRT per Ethereum block with no supply cap, and the Graph Foundation lock adds 12.92M GRT a period until Dec 2030. In the 90 days to Dec 17 2026 that meant about **120.07M GRT** of new supply against a burn of only **70,758 GRT**, a net rise of **+1.10%**, with about **+1.06%** expected in the next 90 days. Market data showed only +0.02% over the same window because its supply count has not moved since early Sep 2026, so the coin page carries a warning note. The key risk for GRT holders is steady dilution with almost nothing burned; the only ceiling on it is a governance vote to change the mint rate.

---

*MrNasDog Pressure Framework analysis of GRT, Metric 1 — Inflation. Data + explanation only. Not financial advice. Checked Dec 17 2026.*
