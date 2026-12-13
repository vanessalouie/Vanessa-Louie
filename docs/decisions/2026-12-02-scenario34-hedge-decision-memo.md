---
type: memo
engagement: fx-hedging
capability: fx-hedging
title: "ERP Software EUR Receivable: Hedge Decision Memo"
scenario: erp-software
date: 2026-12-02
status: commited
llm_used: "Claude"
---

# ERP Software EUR Receivable: Hedge Decision Memo

**To:** Chief Financial Officer  
**Created by:** Vanessa Louie  
**Updated by:** Vanessa Louie  
**Date Created:** 2026-12-02  
**Date Updated:** 2026-12-02  
**Version:** 1.0  
**LLM Used:** Claude

---

## Executive Summary (≤150 words)

I recommend hedging the full EUR 2,900,000 receivable with the bank's 91-day forward at 1.1007, which locks in **$3,192,030**. Treasury holds no view on the euro's direction and our priority is a known dollar amount, so certainty is worth more to us than upside. The forward delivers it with no upfront cash.

The money-market hedge pays $1,533 more on paper, but it needs a euro loan and a dollar deposit, and that edge is about the size of the costs the model leaves out. The put keeps the upside, but it costs $42,630 today and sets a floor $52,363 below the forward. It only wins if the euro rises more than 1.65% in 91 days, and we have no basis for betting on that.

The bank's requote agrees with the interest-rate-implied forward to within 0.048%, and an independent model run and my hand recomputation both reproduce these figures.

---

## A · Exposure summary

A Dutch retailer owes us EUR 2,900,000 in 91 days. The euro amount is fixed; the dollar amount is not. At the 20 Nov 2026 spot of 1.0975 the receivable is worth $3,182,750 today. Every 1% fall in the euro costs about **$31,800**, so a 5% fall would bring in $3,023,613, a loss of about $159,000. We are hurt when the euro weakens.

---

## B · Hedge outcomes

All figures are at the live 20 Nov 2026 inputs (spot 1.0975, 3-month Term SOFR 4.20063%, 3-month Euribor 2.847%) and the bank's 1.1007 requote. Details are in the [market-data memo](../../data/2026-11-20-scenario34-market-data-memo.md) and the [workbook](../../capabilities/fx-hedging/model.xlsx).

| Strategy | USD at settlement | What it means for the decision |
|---|---:|---|
| **No hedge** | $3,023,613 to $3,341,888 (−5% to +5%) | The widest range: a $318,000 swing on one invoice. It wins only if the euro rises above 1.1007, a rise of just 0.29%, so we would be taking a full downside risk for a coin-flip gain. |
| **Forward (1.1007)** | $3,192,030 at every rate | Certain, with no upfront cost. It is $9,280 above today's spot value and $168,418 above the unhedged outcome at −5%. The price is all upside: at +5% it gives up $149,858. |
| **Money market** | $3,193,563 at every rate | The same certainty, $1,533 ahead of the forward. To get it we must borrow EUR 2,879,279 and deposit $3,160,009 for 91 days, whose spreads and fees the model does not include. |
| **Put (strike 1.0975)** | Floor $3,139,667, rising with the euro | Insurance with upside. The floor is $52,363 below the forward because of the $42,630 premium ($43,083 at settlement). Above the strike, it always trails no hedge by that premium. |
| Call | n/a | Calculated for comparison only. A call protects a euro payable, not a receivable, so it is not a candidate. |

Two findings test my Stage 1 hypothesis. First, the forward and money market do lock in nearly identical proceeds, as I expected: 0.048% apart, well inside my 0.5% falsification threshold. Second, I expected the put to beat the forward only near 1.18. That was wrong. The 1.18 figure came from the stale 1.1653 quote. At the fair requote, the break-even is **1.1156**, so the put is a closer contest than I predicted.

---

## C · Sensitivity interpretation

**If the euro weakens**, the hedges do their job and the differences are about certainty. The forward and money market do not move. The put stops falling at its $3,139,667 floor. Unhedged proceeds fall about $31,800 for each 1% drop. At −5%, the forward is $168,418 ahead of doing nothing and $52,363 ahead of the put. In every downside row, the forward or money market is the best outcome.

**If the euro strengthens**, the trade-off is about flexibility. Unhedged proceeds win every row above 1.1007. The forward's cost is the upside it gives up, which grows to $149,858 at +5%. The put recovers that upside, less its fixed $43,083 cost. It overtakes the forward at 1.1156 (+1.65%) and is the best hedge from +2% upward.

**Cost differs in kind, not only in size.** The forward and money market have no upfront cost; their cost is the upside we forgo, which we pay only if the euro rises. The put's cost is certain cash paid today, which we lose in every outcome where the euro does not rise. With no view that a rise is likely, paying a certain $42,630 for an uncertain gain is the wrong trade for us.

---

## D · Recommendation

**Hedge the full EUR 2,900,000 with the bank's 91-day forward at 1.1007, locking in $3,192,030.**

This follows from our risk posture: treasury has no view on the euro's direction, and the objective is to protect dollar proceeds. On that posture, the forward gives the outcome we want, a known amount, at no upfront cost. It is also the best or near-best result in every downside scenario.

**Does the bank's quote agree with the CIP-implied forward?** Yes, now. Covered interest parity (CIP: the rule that a forward should equal spot adjusted for the two currencies' interest rates) puts the 91-day forward at **1.1012**. The bank's requote of 1.1007 is **0.0005 below it (−0.048%)**, or **−$1,533** on our receivable. A bank buying our euros forward quotes slightly in its own favor, so a small shortfall is expected. The gap is about the size of the bank's spread plus the small basis between Term SOFR and Euribor ([market-data memo §3–4](../../data/2026-11-20-scenario34-market-data-memo.md)). It passes my 0.05% parity tolerance, though narrowly.

That was not true of the original quote. The scenario's forward of 1.1653 sat **5.82% above** CIP, **$185,807** on the receivable. A gap that size would let anyone lock in a near risk-free profit, and real CIP gaps between major currencies are a few basis points, so I treated the quote as stale. I did not substitute my own rate. I kept the quote, flagged the failed parity check, and on 20 Nov asked the bank to requote. With the stale quote, the forward looked like it won every scenario. With the fair quote, the decision becomes a real trade-off between certainty and upside.

**Does the gap change the recommendation?** No. A −0.048% gap makes the forward and money market equivalent in practice. I choose the forward over the money market's $1,533 paper advantage because it is one contract instead of a loan and a deposit, it does not use our borrowing capacity, and the money market's excluded transaction costs would likely erase the difference.

**What would change my recommendation:**

- If treasury forms a view that the euro will rise more than about 2% in 91 days, the put becomes the better choice.
- If a live at-the-money put quote comes in well below the scenario's $0.0147 per euro, the break-even falls and the put deserves another look.

---

## E · Executive justification

- **Cash-flow stability:** the forward fixes the inflow at $3,192,030 regardless of where the euro settles. The unhedged range is $318,000 across ±5%.
- **Budget certainty:** we can book the receivable at 1.1007 today, and the dollar figure in the forecast will be the figure we collect.
- **Liquidity:** the forward requires no cash today. The put requires $42,630 up front, and the money market adds a EUR 2.9M loan and a $3.16M deposit to the balance sheet for 91 days.
- **Optionality:** this is what we give up. If the euro rises 5%, we collect $149,858 less than if we had stayed unhedged. Without a view that the euro will rise, that is the price of certainty, not a loss we expect.
- **Premium cost:** none for the forward, against $43,083 (settlement value) for the put, which is lost in every scenario where the euro does not rise more than 1.65%.
- **Accounting (optional):** the receivable and the forward are both remeasured each period, so their gains and losses largely offset in earnings even without formal hedge accounting. Accounting should confirm whether to designate the forward as a hedge.

---

## Methods

The figures come from a workbook built to a written specification ([spec v0.8](../../capabilities/fx-hedging/spec.md)) and loaded with sourced market data from 20 Nov 2026. It prices all four strategies across a grid of settlement rates from −5% to +8% and runs 27 automated checks, all of which pass.

Before writing this memo, I checked the model independently ([validation analysis](../../analysis/2026-12-02-scenario34-validation-analysis.md)):

- A fresh LLM session, given only the spec and the market-data memo, rebuilt the analysis without coaching. Every figure matched the workbook, apart from $1 rounding differences.
- I recomputed the forward, all three money-market steps, and the put at −5% by calculator. All three match the workbook to the dollar.
- The CIP-implied forward was compared with the bank's requote (Section D).

No recomputed figure landed outside my 0.5% tolerance. Had one done so, I would have stopped, traced whether the workbook, the spec, or the check was at fault, fixed it and re-run the checks before making a recommendation.

---

## Limitations & Next Steps

**Limitations**

- **Option premiums are scenario assumptions,** not live prices. They do not reflect the new 1.0975 strike or current volatility, so the put's true cost could be noticeably different.
- **Market data are from 20 Nov 2026.** The requote is priced on that day's spot and rates and would have to be refreshed before we trade.
- **Frictions are excluded:** bid-ask spreads, fees, and borrowing premiums are not modeled, which is why the money market's $1,533 edge is not decisive.
- **The receivable is assumed certain.** If the retailer pays late or short, the forward still obliges us to deliver EUR 2,900,000 on the settlement date.
- **Credit and counterparty risk are excluded,** for both the bank and the retailer.

**Next steps**

| Step | Owner |
|---|---|
| Request a live, dealable 91-day forward quote on the trade date and confirm it is within 0.05% of the CIP-implied forward at that day's spot and rates | Treasury (Vanessa Louie) |
| Execute the forward for EUR 2,900,000 once the quote passes the parity check | Treasury |
| Confirm the forward's accounting treatment and whether to designate it as a hedge | Accounting / Controller |
| Monitor the retailer's payment timing; if it slips, arrange a forward extension (swap) with the bank | Accounts receivable, with Treasury |

---

## References

Stauffer, A. (2026). *Scenario 34: erp-software* [Scenario assignment]. GitHub. https://github.com/adamwstauffer/shidler/blob/main/courses/International-Finance-And-Securities/projects/fx-hedging/scenarios.md

Stauffer, A. (2026). *template-decision-memo.md* [Template]. GitHub. https://github.com/adamwstauffer/shidler/blob/main/courses/International-Finance-And-Securities/projects/fx-hedging/_templates/template-decision-memo.md

Louie, V. (2026). *Market-data memo: EUR receivable hedge (Scenario 34)*. data/2026-11-20-scenario34-market-data-memo.md

Louie, V. (2026). *ERP software firm FX transaction hedge model: technical specification* (v0.8). capabilities/fx-hedging/spec.md

Louie, V. (2026). *Validation analysis: EUR receivable hedge (Scenario 34)*. analysis/2026-12-02-scenario34-validation-analysis.md

Yahoo Finance. (2026, November 20). *EUR/USD (EURUSD=X)* [Data set]. https://finance.yahoo.com/quote/EURUSD=X/

Global-rates.com. (2026, November 19). *3-month CME Term SOFR and 3-month Euribor* [Data set]. https://www.global-rates.com/en/
