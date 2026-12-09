---
title:         "RENDER Inflation Analysis · December 2026 · Mixed flows · supply roughly steady"
description:   "RENDER supply in 90 days: 2.05M new coins from monthly mints and a vault payout vs 930K burned by paid GPU jobs, +0.20% net. A smaller mint from Dec 2026."
canonical_url: "https://mrnasdog.com/research/render/inflation"
tags:          ["crypto", "render", "render-network", "depin"]
published:     true
---
*Originally published at [https://mrnasdog.com/research/render/inflation](https://mrnasdog.com/research/render/inflation)*

<!-- main-page -->
This is the long supply read. For the signal, the price drivers and the questions people ask about Render Network, see [mrnasdog.com/research/render](https://mrnasdog.com/research/render).

# RENDER Inflation Analysis · December 2026 · Mixed flows · supply roughly steady

RENDER supply is roughly steady: it grew about **+0.20%** from Sep 10 to Dec 9 2026 and should grow about **+0.06%** over the next 90 days. The Render Network mints new RENDER every 30 days to pay the people who run it, and every paid render or AI job burns RENDER bought on the market, so the two forces nearly cancel. Over the window about **2.05M** new RENDER reached the market and **930K** were burned; other trackers show **+7.18%** because they recounted the supply twice, which is why the coin page carries a warning note.

## The verdict, in one paragraph

Net new RENDER came to **1.12M** coins in 90 days, or **+0.20%** of the **556.84M** RENDER in circulation. Other trackers read **+7.18%** for the same 90 days, a gap of **6.97 points**, so the coin page shows a warning. That gap is a recount, not new coins: the circulating figure those trackers use stood still near 518.8M until the end of October, rose **14.76M** on Oct 31 2026 to the full supply of the old Ethereum contract, and rose another **22.95M** on Nov 12 2026 when the coins on Solana were added. No mint of that size happened on-chain. Our label for RENDER today: a usage-paid network whose own burns already eat about half of its new coins.

## Sell pressure: where new RENDER comes from

**Protocol inflation** is the monthly mint. Render's emission program pays out at the end of each 30-day period, and between Sep 10 and Dec 9 2026 it minted three batches of **492,132 RENDER**. Two of them, on Oct 26 and Nov 23 2026, went straight into a wallet that already counts as circulating, and **60,000** from the Sep 23 batch went to the developers' vault, so **1.04M** new RENDER reached the market this way. The rest of the Sep 23 batch, 432,132 RENDER, went into the Foundation's master vault, which is not counted as circulating until it pays out.

The mint is about to shrink. The schedule written into the program already holds a lower rate, and Year 4 of the burn-and-mint model starts on Dec 20 2026: from the period that ends Dec 23 2026 each monthly batch drops to **380,284 RENDER**, about 4.56M a year. Three such batches fall inside the next 90 days, so this row should add about **1.14M** RENDER.

**Vesting unlocks** add nothing. RENDER has no investor or team batch waiting on a calendar, and no unlock cliff is set for the next 90 days. Holders of the old Ethereum token still swap it into the Solana token one for one, which changes the chain the coin lives on but not the number of coins.

**Foundation and unscheduled unlocks** added **800,000 RENDER**. On Oct 12 2026 the master vault sent 400,000 RENDER to each of two Foundation spending wallets. That vault has paid out five times in 2026, from 250,000 to 2M RENDER each time, but with no public schedule, and since Oct 26 2026 the monthly mint no longer refills it. We book nothing for the next 90 days until it moves again.

**Long-term locked or bankruptcy** coins add nothing. No court or failed company holds RENDER for a later payout. The 3.54M RENDER in the swap pot for old Ethereum coins only leave it when the same amount of old RNDR is locked on Ethereum, so the count does not change.

Two smaller rows complete the picture. **Salad payout mints** added **155,842 RENDER**: since Nov 6 2026 Salad, a GPU cloud that joined Render as a third subnet, burns RENDER each day and gets about 95% of it minted back to pay its node operators. At that pace the next 90 days would mint about **425K**. And the pot that swaps old Polygon RNDR into RENDER was topped up with **50,000** new RENDER between Sep 24 and Oct 22 2026; it has not been topped up since.

## Buy pressure: where new RENDER goes

**Programmatic buyback** books zero on its own line. Customers pay for jobs in dollars, and the network spends that money buying RENDER on the open market, but every one of those coins is then burned, so it is counted once, in the burn row.

The **protocol fee burn** took **930,065 RENDER** out of supply. Render jobs burned **758,563** of it, Salad's burns took **163,595**, and AI compute jobs on the Dispersed subnet burned **7,906**. Usage was uneven: render jobs burned 363,662 RENDER in October alone, the busiest month of the window, and a falling price in early December means each dollar of work now burns more coins. With Salad's burns running for a full 90 days, the next window should burn about **1.21M** RENDER.

A **Foundation buy** adds nothing: the Foundation does not buy RENDER for its treasury. The burn wallet held 378K RENDER waiting to be burned on Dec 9 2026, but those coins already count as circulating.

A **new long-term lock** adds nothing either. RENDER has no staking lock and no new vesting contract, so no coins are being taken out of the count for a long stretch.

## Foundation and overhang

The one team balance outside the circulating count is the Foundation's master vault, holding **2.20M RENDER** on Dec 9 2026; its last payout was the 800,000 RENDER of Oct 12 2026. A Year 4 proposal also asks to spend up to 900,000 RENDER of network reserves on virtual reality grants, which could come from this kind of balance.

Several larger team balances already count as circulating, so a sale from them would add no new supply. OTOY, the company that built Render, holds **81.90M RENDER** in its vault. The developers' vault holds 777K, the Cayman vault 398K, and the wallet that receives the monthly mint 492K. A separate proposal for Forth, an AI router built by Render's developers, would pay up to 650,000 RENDER from these existing Foundation balances rather than from new mints.

We read the master vault on every rebuild. If its balance falls between two checks, the outflow enters the Foundation row at the next rebuild.

## How RENDER compares to other DePIN networks

RENDER belongs to the burn-and-mint family of DePIN tokens, the design Helium made well known: users pay a dollar price for real work, that money buys and burns the token, and the network mints new tokens on a fixed schedule to pay suppliers. When usage is high the burn can outrun the mint and supply falls; when usage is low the mint wins. RENDER today sits in between, with burns at about half of new supply over the last 90 days and closer to three-quarters in the next 90 days as the mint shrinks.

Other GPU and compute networks lean on different tools. Many pay suppliers through steady block rewards or staking inflation with no burn tied to usage, so their supply grows whatever the demand. Others release large team and investor allocations on vesting calendars, which can dwarf their emissions. RENDER has neither large staking inflation nor a vesting calendar; its supply story is the monthly mint against the job burn.

The trade-off is that RENDER's burn depends on paid work. A busy month like October 2026 nearly cancels the mint, while a quiet month leaves most of it on the market. That makes usage, not a fixed rule, the main thing that decides whether RENDER inflates.

## What to watch in the next 90 days

The final vote on the Year 4 proposal closed on Dec 8 2026, and the result had not been published on Dec 9 2026. It sets how the 4.56M RENDER of Year 4 are split and raises node operator rewards by 20%.

The first smaller monthly mint of **380,284 RENDER** is due after the period that ends Dec 23 2026, followed by batches around Jan 22 2027 and Feb 21 2027.

Salad's everyday burns are still a test. Salad says a full burn-and-mint link is being built and the Foundation expects it by early Q2 2027; until then the pace can change, as the pause from Dec 5 to Dec 8 2026 showed.

Watch the master vault's 2.20M RENDER and the 900,000 RENDER reserve request for virtual reality grants. Any payout from that vault adds to supply the day it lands.

Watch the monthly burn. October 2026 showed that one busy month of render work can burn more than a full monthly mint, and Meta's new VR glasses, due in spring 2027, are the kind of demand the Foundation is aiming at.

## Summary

RENDER supply grew about **+0.20%** from Sep 10 to Dec 9 2026 and is set to grow about **+0.06%** over the next 90 days, so supply is roughly steady. The Render Network mints new RENDER every 30 days to pay node operators, grants and the Foundation, and paid GPU jobs buy and burn RENDER, which took back **930K** of the **2.05M** new coins this window. The main risk is quiet usage: if jobs slow, the burn shrinks while the mint keeps coming, and the Foundation's 2.20M RENDER vault can still pay out at any time. Total supply stands at 562.57M against a hard ceiling of 644.17M RENDER, and the monthly mint falls to 380,284 RENDER from late December 2026.

---

*MrNasDog Pressure Framework analysis of RENDER, Metric 1 — Inflation. Data + explanation only. Not financial advice. Checked Dec 9 2026.*
