---
title:         "FLOKI Inflation Analysis · November 2026 · Mixed flows · supply roughly steady"
description:   "FLOKI supply is roughly steady at −0.03% in 90 days: no new FLOKI can be minted, and 3.23B FLOKI burned, mostly penalties from stakers who left early."
canonical_url: "https://mrnasdog.com/research/floki/inflation"
tags:          ["crypto", "floki", "tokenomics", "memecoin"]
published:     true
---
Originally published at [FLOKI Inflation Analysis · November 2026 · Mixed flows · supply roughly steady](https://mrnasdog.com/research/floki/inflation).

# FLOKI Inflation Analysis · November 2026 · Mixed flows · supply roughly steady

<!-- main-page -->
The Floki coin page has the score, the price drivers and every question answered — [mrnasdog.com/research/floki](https://mrnasdog.com/research/floki). Below: supply, line by line.

FLOKI supply is roughly steady and very slowly shrinking: over the 90 days from Aug 30 to Nov 28 2026 no new FLOKI was created, while burns removed **3.23B FLOKI**, a net change of **−0.03%**. The Floki token on Ethereum and on BNB Chain has no mint function and its owner key sits at the burn address, so the **9.64T FLOKI** in circulation can only go down. The independent supply monitor reads the same **−0.03%**, and we expect about **−0.03%** again over the next 90 days.

## The verdict, in one paragraph

From Aug 30 to Nov 28 2026, FLOKI sell pressure was **0 FLOKI** and buy pressure was **3.23B FLOKI**, so circulating supply fell by **0.03%**. The independent supply monitor shows **−0.03%** for the same 90 days, a gap of less than **0.01 percentage points**, so the coin page carries no warning note. For the next 90 days we project **3.25B FLOKI** of burns against no new supply, again about **−0.03%**. The label that fits FLOKI is a fixed-supply meme coin that shrinks a little, mostly when its own stakers leave early.

## Sell pressure: where new FLOKI comes from

Protocol inflation is **0**, and this one is permanent. Floki was minted once in 2021, with 10T FLOKI on Ethereum and 10T FLOKI on BNB Chain, and holders move between the two chains through exchanges that swap one for one. The Floki token code on both chains has no mint function, and the owner key was handed to the burn address, so nobody can add a function later or change the fee hooks.

Vesting unlocks are **0**. FLOKI has no team or investor allocation on a timer, and every FLOKI that has not been burned already counts as circulating, so there is no locked batch waiting to open.

Foundation and unscheduled unlocks are **0**, even though the Floki treasury did sell. The Ethereum treasury sent **14B FLOKI** on Sep 28 2026 and **20.49B FLOKI** on Oct 30 2026 to market maker Wintermute, about one batch a month. Those Floki treasury coins were already part of the 9.64T FLOKI in circulation, so the sales moved coins from one holder to another without adding any FLOKI.

Long-term locked or bankruptcy supply is **0**. No court case or bankrupt firm holds FLOKI for a later payout. Wallets that the Floki DAO blacklisted in 2022 over the old V1 inflation bug still count as circulating, so even if they hand coins back to the treasury, FLOKI supply does not change.

## Buy pressure: where new FLOKI goes

The programmatic buyback burned **48.85M FLOKI** from Aug 30 to Nov 28 2026. Part of the fees from Floki products buys FLOKI on the open market and sends it straight to the burn address, in batches on Aug 31, Sep 21 and Nov 27 2026, worth about $1,130 in all. At today's lower price the same dollars buy about **71M FLOKI**, which is what we book for the next 90 days. The old Floki Trading Bot, one of the fee sources, went offline after an exploit on Nov 5 2026.

The protocol fee burn is **0**. The 0.3% fee on every FLOKI buy and sell goes to the Floki treasury, not to a burn, so trading volume by itself destroys no FLOKI.

Foundation buying is **0**. The Floki treasury sells FLOKI to fund its work and has no plan to buy it back, and the FLOKI ETP uses coins that already circulate.

New long-term locks are **0**. About **1.57T FLOKI** sits in the Floki staking pool across the two chains, but staked FLOKI still counts as circulating, so staking itself removes nothing.

The staking exit burn is the big one: **3.18B FLOKI** in 90 days. Holders who leave the Floki staking pool before their lock ends give up 5% to 20% of their stake, and that cut is burned. Most of it came in September and October 2026, when a few large stakers left early, so this burn moves in lumps rather than evenly.

Holder burns added **1.33M FLOKI**, mostly holders and small apps on BNB Chain swapping FLOKI straight into the burn address.

## Foundation and overhang

Team-controlled wallets hold about **207.65B FLOKI**, a little over 2% of the circulating supply. The largest is a second team safe on Ethereum with **114.65B FLOKI**, which did not move in the 90 days. The BNB Chain treasury holds **74.69B FLOKI**, also unchanged. A wallet set aside for the FLOKI ETP holds **16.31B FLOKI** across both chains. The Ethereum treasury is down to **1.92B FLOKI** after its monthly sales, and a FlokiFi wallet on BNB Chain holds 78M FLOKI.

All of these Floki wallets already count as circulating, so a sale from them is a transfer, not new supply. We read each balance on-chain at every rebuild. If any of these balances falls between refreshes, we record the outflow and name where it went at the next refresh.

## How FLOKI compares to other meme coins

FLOKI belongs to the fixed-supply group of meme coins, next to SHIB and PEPE: the full amount was created at launch, no code can add more, and the only direction left is down through burns. Dogecoin is the opposite case, with new DOGE paid to miners in every block and no cap, so Dogecoin supply grows every day while FLOKI supply cannot.

Where FLOKI differs from most fixed-supply meme coins is how its burns are paid for. SHIB and PEPE burns depend mostly on holders choosing to send coins away. FLOKI has two built-in sources: a penalty on stakers who leave the Floki staking pool early, and a slice of product fees that buys FLOKI and burns it. BONK on Solana also burns with bot fees, but FLOKI's staking exit penalty is the larger engine here, and it only fires when stakers leave early.

The other difference is the treasury. FLOKI charges a 0.3% fee on buys and sells that funds a team treasury, and that treasury sells FLOKI to a market maker about once a month. Those sales do not change the supply count, but they are steady selling that buyers have to absorb.

## What to watch in the next 90 days

**Nov 29 2026:** the Floki DAO vote on letting wallets blacklisted over the V1 inflation bug return coins to the treasury closes. Either result moves coins without changing FLOKI supply.

**Late December 2026:** the next monthly batch from the Ethereum treasury, if the pattern of Aug 27, Sep 28 and Oct 30 2026 holds. With only 1.92B FLOKI left there, a batch would need a top-up from the larger team wallets first.

**Through Feb 26 2027:** the pace of early exits from the Floki staking pool. The program is due to end in 2027; if early exits slow, the 3.18B FLOKI burn we expect for the next 90 days will come in lower.

**No date yet:** the new product that replaces the old Floki Trading Bot, and the FLOKI ETP listing in Switzerland that the team says waits for better markets. Either could change the fee money behind the buyback burn or the demand for FLOKI.

## Summary

FLOKI supply is roughly steady and slowly shrinking, down **0.03%** from Aug 30 to Nov 28 2026, with about **−0.03%** expected again in the next 90 days. The Floki token on Ethereum and BNB Chain cannot mint new coins, so every change comes from burns, and **3.18B** of the **3.23B FLOKI** burned came from stakers paying a penalty to leave early. The main risk to holders is not new supply but steady selling, as the team treasury sends FLOKI to a market maker about once a month from roughly **207.65B FLOKI** in team wallets. The ceiling is fixed: FLOKI can never exceed the coins already out, and it falls a little every time FLOKI is burned.

*MrNasDog Pressure Framework analysis of FLOKI, Metric 1 — Inflation. Data + explanation only. Not financial advice. Checked Nov 28 2026.*
