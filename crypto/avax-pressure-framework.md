---
title:         "AVAX Inflation Analysis · December 2026 · Supply growing · projected to keep growing"
description:   "AVAX supply grows +1.00% in 90 days: 2.96M AVAX of staking pay and a 1.67M Foundation unlock vs a 157K fee burn. Hard cap 720M; next unlock Feb 6 2027."
canonical_url: "https://mrnasdog.com/research/avax/inflation"
tags:          ["crypto", "avax", "avalanche", "proofofstake"]
published:     true
---
*Originally published at [https://mrnasdog.com/research/avax/inflation](https://mrnasdog.com/research/avax/inflation)*

<!-- main-page -->
➜ Start with the Avalanche coin page for the short answer (should you buy AVAX?) and its price drivers: [mrnasdog.com/research/avax](https://mrnasdog.com/research/avax)

# AVAX Inflation Analysis · December 2026 · Supply growing · projected to keep growing

**AVAX** supply grew about **+1.00%** in the 90 days to Dec 10 2026 and should grow about **+0.93%** in the next 90 days. Avalanche pays its stakers in newly made AVAX and opens one locked Foundation batch every 90 days, while every C-Chain fee is burned; the total can never pass the **720M AVAX** cap. In the window stakers received **2,961,856 AVAX** and the Foundation batch added **1,666,800 AVAX**, against **156,865 AVAX** burned; our supply monitor reads **+3.50%**, a gap explained in full below.

## The verdict, in one paragraph

Avalanche added **4,628,656 AVAX** to the market from Sep 11 to Dec 10 2026 and burned **156,865 AVAX**, so the circulating AVAX supply of **446.97M** rose by a net **+1.00%**. For the 90 days to Mar 10 2027 the same mechanisms point to **+0.93%**, a little lower because the Helicon upgrade keeps trimming staking pay until late December. Our supply monitor reads **+3.50%** over the same 90 days, a gap of **+2.50 percentage points**. Almost all of that gap is a single day: on Sep 12 2026, one day after the window opened, the market's circulating figure for AVAX jumped by **10.74M AVAX** as it caught up with months of staking pay and unlocks it had not yet counted. No lock opened and no coins were made that day. Without that one-day jump the 90-day reading is **+1.01%**, in line with ours, so the coin page carries no warning note. The plain label: Avalanche is a staking chain that is inflationary by design, at roughly 4% a year, and its fee burn is too small to change that.

## Sell pressure: where new AVAX comes from

Protocol inflation is the largest source. Every AVAX staker, whether running a validator or delegating to one, is paid in new AVAX minted from the part of the 720M cap that has not been issued yet. The reward shrinks as the supply gets closer to the cap, and longer stakes earn more than short ones. From Sep 11 to Dec 10 2026 Avalanche staking pay came to **2,961,856 AVAX**. The Helicon upgrade, live on the Avalanche mainnet since Sep 22 2026, lowers the minimum reward rate from 10% to 7.5% in a straight line over 90 days, ending around Dec 21 2026, and each stake keeps the rate it started with. That is why the next 90 days should bring a smaller amount, about **2.64M AVAX**, even with roughly 224.0M AVAX staked today.

Vesting unlocks come from one source only: the Avalanche Foundation's launch allocation, which was written into the network's first block with a fixed release date for every batch. Each batch is **1,666,800 AVAX**, and the batches come exactly 90 days apart. One opened on Nov 8 2026, inside the window, and the next opens on **Feb 6 2027**, inside the coming window. Locked coins are not counted as circulating, so each batch adds to the market the day it opens. After Feb 6 2027 there are 14 batches left, ending on Jul 20 2030.

Foundation and unscheduled unlocks book **0**. Apart from the dated batches, no Foundation or team AVAX is locked, so there is nothing for the Foundation to release outside the schedule; any coin it sells has already been counted. Long-term locked or bankruptcy supply also books **0**: no court case, failed lender or estate is holding AVAX for a later payout.

## Buy pressure: where new AVAX goes

There is no programmatic buyback, so that row books **0**. No Avalanche contract or treasury buys AVAX back for the network. The only built-in way AVAX leaves the supply is the protocol fee burn.

The Avalanche fee burn destroyed **156,865 AVAX** from Sep 11 to Dec 10 2026. On the C-Chain every fee is burned, the base fee and the tip alike, because no validator keeps a share. Before Helicon the burn ran near 820 AVAX a day; since Helicon let validators vote up the lowest gas price on Sep 22 2026, it has run near **1,880 AVAX a day**, more than twice as fast. Bots that had flooded the chain with near-free transactions left, while trading bursts now pay real fees: Dec 4 and Dec 5 2026 alone burned about 31K AVAX. At the new pace the next 90 days should burn about **169,192 AVAX**, still under a fifteenth of the new AVAX paid to stakers and unlocked.

The Foundation buy row books **0**. On Sep 23 2026 the Avalanche Foundation bought about 2.08M AVAX from Avalanche Treasury Corp for about $15M, but those coins already circulated, so the purchase moved coins between owners without taking any out of the count. Treasury companies such as AVAX One and the new spot AVAX funds do the same. New long-term locks also book **0**: about 224.0M AVAX is staked, but staked AVAX still counts as circulating, and validators can now stake for as little as two days.

## Foundation and overhang

The biggest overhang is the Avalanche Foundation's locked launch allocation: **25.00M AVAX** spread over 51 wallets, all of it staked, opening in 15 batches of 1,666,800 AVAX between Feb 6 2027 and Jul 20 2030. This is a fixed schedule that no one can speed up, and it is already in the ledger one batch at a time.

The same 51 Foundation wallets also hold **1.11M AVAX** that has already unlocked, all of it staked. Separately, the Foundation holds the roughly 2.08M AVAX it bought on Sep 23 2026, in a wallet it has not named, so we track that holding through its own reports. Both holdings already count as circulating, so a sale adds no new AVAX; they would matter only if the Foundation chose to burn or lock them. We check these balances at every rebuild. If the Foundation's balances fall between checks, the outflow enters the Foundation row at the next check.

## How AVAX compares to other proof-of-stake Layer 1 chains

Avalanche sits between the capped and uncapped proof-of-stake designs. Ethereum has no supply cap and pays validators in new ETH, with a base-fee burn that can outrun issuance only when the chain is very busy. Avalanche has a hard 720M AVAX cap, and its staking pay is drawn from the unissued part of that cap, so each new AVAX makes the next one slightly harder to mint. That makes Avalanche closer to Cardano, which also pays stakers from a reserve under a fixed cap, than to Ethereum.

On the burn side, Avalanche burns every C-Chain fee, tips included, which is a stricter rule than chains that pass tips to block producers. Even so, with about 471.97M AVAX issued and fees of a few hundred thousand dollars a month, the Avalanche burn removes only about 0.035% of supply in 90 days, while staking pay adds about 0.66%. Solana also mints for stakers on a falling yearly schedule and burns part of each fee, and lands in the same place: issuance far above the burn.

Where Avalanche stands out is the Foundation calendar. Many younger Layer 1 chains carry large, irregular unlock cliffs for teams and early investors. AVAX has no team or investor cliffs left; what remains is one even Foundation batch every 90 days, about 0.37% of circulating supply each time, with the final batch on Jul 20 2030.

## What to watch in the next 90 days

**Dec 21 2026:** the Helicon reward ramp reaches its 7.5% floor, and every AVAX stake started after that date earns the lower short-stake rate for its whole term, so staking pay should keep easing.

**Feb 6 2027:** the next Avalanche Foundation batch of 1,666,800 AVAX opens at midnight UTC and enters the circulating count the same day; the batch after it follows on May 7 2027.

**The gas price floor:** Avalanche validators can vote the lowest C-Chain gas price up or down at any time without an upgrade; a cut would slow the burn, a raise would speed it.

**The Foundation's wallets:** the 1.11M AVAX already unlocked on the Foundation's launch wallets and the roughly 2.08M AVAX bought on Sep 23 2026 do not change the count if sold, but a burn or new lock of either would.

## Summary

AVAX is an inflationary proof-of-stake coin: from Sep 11 to Dec 10 2026 Avalanche staking pay of 2,961,856 AVAX and a Foundation unlock of 1,666,800 AVAX far outweighed a fee burn of 156,865 AVAX, for net supply growth of about **+1.00%**, with about **+0.93%** expected in the next 90 days. The Helicon upgrade of Sep 22 2026 both trims staking pay and more than doubled the burn rate, but the burn still covers less than a fifteenth of new supply. The main known risk is the calendar: 25.00M Foundation AVAX unlocks in 15 equal batches through Jul 20 2030, the next on Feb 6 2027. The ceiling is the hard 720M AVAX cap, and the closer supply gets to it, the smaller each new staking reward becomes.

*MrNasDog Pressure Framework analysis of AVAX, Metric 1 — Inflation. Data + explanation only. Not financial advice. Checked Dec 10 2026.*
