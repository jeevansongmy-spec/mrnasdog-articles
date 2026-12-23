---
title: "ATOM Inflation Analysis · December 2026 · Supply growing · projected to keep growing"
description: "Cosmos Hub paid 16.35M new ATOM to stakers in 90 days and burned about 1,087. A Dec 11 2026 vote cut new ATOM per block by 22%: +2.98% now, +2.50% next."
canonical_url: "https://mrnasdog.com/research/atom/inflation"
tags: ["crypto", "atom", "cosmos", "staking"]
published: true
---
*Originally published at [https://mrnasdog.com/research/atom/inflation](https://mrnasdog.com/research/atom/inflation)*

<!-- main-page -->
This is the long supply read. For the signal, the price drivers and the questions people ask about Cosmos Hub, see [mrnasdog.com/research/atom](https://mrnasdog.com/research/atom).

# ATOM Inflation Analysis · December 2026 · Supply growing · projected to keep growing

**ATOM** is inflationary by design. Cosmos Hub created about **16.35M** new ATOM for stakers between Sep 24 and Dec 23 2026 and destroyed only about **1,087 ATOM**, so the supply grew about **2.98%** in 90 days. A governance vote on Dec 11 2026 cut the ATOM created per block by 22%, so the next 90 days should bring about **13.71M** new ATOM, or about **2.50%**, with no supply cap above it.

## The verdict, in one paragraph

Over the 90 days to Dec 23 2026, the Cosmos Hub ledger shows **16.35M ATOM** created and **1,087 ATOM** destroyed, a net change of **+2.98%** of the **548.72M** ATOM in circulation. Market data for the same period reads **+3.17%**, a gap of **0.19 points**, small enough that the coin page carries no warning note. For the next 90 days the reading falls to **+2.50%**, because the Dec 11 2026 fix brought ATOM issuance back to the 10% a year that ATOM holders voted for in 2023. In one line: ATOM is a staking-rewards chain that prints new supply every block and burns almost none of it.

## Sell pressure: where new ATOM comes from

**Protocol inflation** is the only real source of new ATOM, and it is large: **16.35M ATOM** in 90 days. Cosmos Hub creates new ATOM in every block and pays it to stakers, with 2% sent to the community pool. The yearly rate floats between 7% and 10% and climbs to the top whenever less than 67% of all ATOM is staked. About 63.6% is staked today, so ATOM inflation sits at the 10% ceiling.

For most of the window Cosmos Hub actually created about **12.8%** a year, not 10%. The chain turns its yearly rate into a fixed amount per block using a setting for how many blocks arrive in a year. That setting was last changed in November 2020. Blocks now arrive every 5.6 to 5.7 seconds, far faster than the setting assumed, so each block paid out too much ATOM. Proposal 1063 passed on Dec 11 2026 and raised the setting from 4.36M to 5.6M blocks a year. New ATOM per block fell from about **12.54** to about **9.76**, a cut of 22%. At the new pace about **13.71M ATOM** is due in the next 90 days.

**Vesting unlocks** add nothing. The ATOM launch allocations from 2019 finished unlocking years ago, so no ATOM vesting schedule is left. **Foundation and unscheduled unlocks** add nothing either: every ATOM held by the community pool or the Interchain Foundation already counts as circulating, so moving or selling it cannot add new supply. **Long-term locked or bankruptcy** supply is zero. The 1.23M ATOM recovered after the Sep 22 2026 Neutron exploit sat in a recovery wallet and was sent back to Neutron after a Hub vote, but those ATOM were already part of the circulating supply.

## Buy pressure: where new ATOM goes

Very little ATOM leaves the market. Cosmos Hub has **no programmatic buyback**: no part of its fees or revenue buys ATOM back. A plan that would lower inflation as the Hub earns revenue is set for a vote around Feb 10 2027, and by its own design it changes nothing until that revenue exists.

There is **no protocol fee burn** on Cosmos Hub. The base fee of each transaction is collected into a module account instead of being destroyed. That account grew from about 60.82K to about **64.13K ATOM** in the 90 days, and those ATOM still count as circulating. There is **no Foundation buy**: the Interchain Foundation delegates the ATOM it holds to validators and does not buy ATOM on the market. **Staking is not a long-term lock** either. About 349.2M ATOM is staked, but staked ATOM still counts as circulating and can be unstaked in 21 days.

Two small burns do destroy ATOM. The **validator penalty burn** took about **836 ATOM** in 90 days: validators that go offline lose a small slice of their stake, and that slice is destroyed. Penalties landed in every month of the window, the largest 159 ATOM on Oct 9 2026. The **proposal deposit burn** took **250.5 ATOM** on Dec 1 2026, when a governance proposal was withdrawn and half of its deposit was destroyed. Together the two burns removed about **1,087 ATOM**, roughly one ATOM for every 15,000 ATOM created.

## Foundation and overhang

Two large pools of ATOM are controlled by groups rather than by individual holders. The **Cosmos Hub community pool**, which ATOM holders control by vote, holds about **11.69M ATOM**, up from about 11.38M at the end of September because 2% of new ATOM flows in. On Dec 22 2026 a forum post suggested selling about 10M of the pool's ATOM for stablecoins over 3 to 6 months. That idea has not reached a vote. The **Interchain Foundation** reported about **14.47M ATOM** delegated to 50 validators in its Q3 2026 delegation round.

Both pools already count as circulating ATOM. A sale from either one would move ATOM from one holder to another inside the market rather than add new supply, so the ledger books both at zero. The community pool balance is public on-chain, and the Foundation publishes its delegation rounds. If either balance falls between checks, the outflow will show in the foundation row at the next check.

## How ATOM compares to other proof-of-stake Layer 1 chains

Most proof-of-stake Layer 1 chains pay stakers in new coins, but they differ in how much they take back. Ethereum burns the base fee of every transaction, which cancels part of its staking issuance. Cosmos Hub collects its base fee instead of burning it, so almost nothing offsets ATOM issuance. Chains on a falling emission schedule cut their yearly rate a little each year. ATOM has no such schedule: its rate is set by how much ATOM is staked, and it stays at the 10% ceiling while staking runs below the 67% goal.

The Dec 11 2026 fix also shows a weak point that block-paid chains share. When the reward is paid per block, faster blocks quietly raise inflation unless someone updates the setting, and on Cosmos Hub that setting went five years without an update. Chains that pay rewards by elapsed time do not drift this way. Proposal 1063 commits Cosmos Hub governance to review the setting at least once a year.

Against chains that pair issuance with a burn, a buyback or a falling schedule, ATOM is the plain case: no supply cap, no vesting left, no fee burn and no buyback, so its 90-day reading is almost exactly its staking issuance. Any change to that picture has to come from governance, which is what the Hub's tokenomics roadmap for early 2027 is about.

## What to watch in the next 90 days

The first watch item is **Tokenomics Proposal 2**, a reward pool for stakers who stay staked and restake. Its forum post was planned for the week of Jan 10 2027, and the team said on Dec 16 2026 that the design is being reworked; it shares out existing rewards and does not change how much ATOM is created.

The second is **Tokenomics Proposal 3**, a rule that would lower ATOM inflation only as Cosmos Hub revenue replaces it, with a vote targeted for Feb 10 2027. It is the first item that could lower the 90-day figure, but only once the Hub earns that revenue. The third is **the community pool sale idea** posted on Dec 22 2026: a vote would move ATOM inside the market but would not change total supply.

The last is **the staking ratio**. If more than 67% of ATOM is staked, the yearly rate starts to fall from 10% toward 7%. At about 63.6% staked, that is unlikely within 90 days. Cosmos Hub also plans a post-quantum key migration from early 2027, which affects security work and does not touch supply.

## Summary

ATOM supply grew about **2.98%** in the 90 days to Dec 23 2026, almost all of it new ATOM paid to Cosmos Hub stakers, and about **2.50%** is expected in the next 90 days after proposal 1063 cut new ATOM per block by 22% on Dec 11 2026. Cosmos Hub burns almost nothing: about **1,087 ATOM** from validator penalties and one withdrawn proposal, against **16.35M** ATOM created. The main risk is that ATOM issuance has no cap and holds at the 10% ceiling while staking stays below 67%. The only planned way down is a 2027 governance rule that trades inflation for Hub revenue, and that revenue does not exist yet.

*MrNasDog Pressure Framework analysis of ATOM, Metric 1 — Inflation. Data + explanation only. Not financial advice. Checked Dec 23 2026.*
