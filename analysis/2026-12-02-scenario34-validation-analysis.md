# Validation Analysis: EUR Receivable Hedge (Scenario 34)

Stage 5 independent check of the FX hedging model (`capabilities/fx-hedging/model.xlsx`, spec v0.8). A fresh LLM rebuilt the hedge analysis from the spec and the market-data memo alone; its results are compared with the workbook below.

## 1. Independent LLM run

| Item | Detail |
|---|---|
| Model | Claude |
| Run date | 2026-12-02 |
| Session | New conversation, no prior history |
| Documents provided | `capabilities/fx-hedging/spec.md` (v0.8) and `data/2026-11-20-scenario34-market-data-memo.md`, as on `main` on 2026-12-02 (commit `d4297ed`) |
| Coaching | None: no corrections mid-run and no workbook results shared |

**Prompt (verbatim):**

> compute all hedge outcomes and recommend a strategy, do not use pass conversation history

The raw output is in Appendix A, unedited.

## 2. Comparison: LLM vs. workbook

Live Stage 4 inputs: `S0_in` 1.0975, `F0_in` 1.1007 (bank requote, 2026-11-20), `R_USD` 4.20063%, `R_FC` 2.847%, 91 days, ACT/360.

### 2.1 USD proceeds at three settlement rates

| Strategy | S_T = 1.0426 (−5%) LLM | Workbook | S_T = 1.0975 (0%) LLM | Workbook | S_T = 1.1524 (+5%) LLM | Workbook |
|---|---:|---:|---:|---:|---:|---:|
| No hedge | 3,023,612 | 3,023,613 | 3,182,750 | 3,182,750 | 3,341,888 | 3,341,888 |
| Forward | 3,192,030 | 3,192,030 | 3,192,030 | 3,192,030 | 3,192,030 | 3,192,030 |
| Money market | 3,193,563 | 3,193,563 | 3,193,563 | 3,193,563 | 3,193,563 | 3,193,563 |
| Put | 3,139,667 | 3,139,667 | 3,139,667 | 3,139,667 | 3,298,805 | 3,298,805 |
| Call (comparison only) | 2,965,290 | 2,965,290 | 3,124,427 | 3,124,427 | 3,442,702 | 3,442,702 |
| Best hedge | MM | Money market | MM | Money market | Put | Option (put) |

### 2.2 Summary metrics

| Metric | LLM | Workbook | Match |
|---|---:|---:|---|
| `DF_USD` / `DF_FC` | 1.010618 / 1.007197 | 1.010618 / 1.007197 | Yes |
| EUR borrowed / USD at spot | 2,879,279 / $3,160,009 | 2,879,279 / $3,160,009 | Yes |
| `F_IMPLIED` | 1.1012 | 1.1012 | Yes |
| `PARITY_GAP` | −$1,533 (−0.048%), passes | −$1,533 (−0.048%), PASS | Yes |
| Put premium paid / `FV_PREM_PUT` | $42,630 / −$43,083 | $42,630 / −$43,083 | Yes |
| `USD_FLOOR_PUT` | $3,139,667 | $3,139,667 | Yes |
| `BREAKEVEN_PUT_FWD` | 1.1156 (+1.65%) | 1.1156 (+1.65%) | Yes |
| Call premium paid / `FV_PREM_CALL` | $57,710 / −$58,323 | $57,710 / −$58,323 | Yes |
| Recommendation | Forward at 1.1007 | n/a (workbook does not recommend) | n/a |

All 14 grid rows (−5% to +8%) were compared for every strategy, including the hedge-profit columns and the overall and best-hedge winner labels. The table above shows three of them.

### 2.3 Discrepancies and diagnosis

| # | Where | LLM | Workbook | Diagnosis |
|---|---|---|---|---|
| 1 | No-hedge proceeds at −5%, −3%, −1%, +1%, +3%, +7%; forward hedge profit at +3% and +7% | e.g. $3,023,612 | e.g. $3,023,613 | **Spec ambiguity (rounding).** The exact value is a half dollar: 2,900,000 × 1.042625 = $3,023,612.50. Excel rounds halves up; the LLM's tool rounded half to even. The spec does not state a rounding rule. No ranking changes. |
| 2 | S_T labels at +2% and +6% | 1.1194, 1.1633 | 1.1195, 1.1634 | **Spec ambiguity (rounding),** same cause: 1.0975 × 1.02 = 1.11945 and 1.0975 × 1.06 = 1.16335. Both sides compute with the unrounded rate, so the proceeds in those rows match. |
| 3 | Put break-even vs. money market | 1.1161 | Not computed | **Not a discrepancy.** The LLM added a second break-even. The workbook dropped it when the forward-source toggle was removed (spec v0.6). |
| 4 | Call at +6% to +8% | $3,506,357 / $3,570,012 / $3,633,667 | Not computed (call rows stop at +5%) | **Not a discrepancy.** The extension block covers the hedges only. The LLM's values were checked by recomputation (S_T × 2,900,000 + max(S_T − 1.0975, 0) × 2,900,000 − 58,323) and match. |

No LLM errors and no workbook errors were found. Both differences trace to the spec not stating a rounding convention.

## 3. Hand verification

Recomputed by calculator, no Excel. Intermediate values were carried at full precision and only the final results rounded.

**Growth factors** (`1 + rate × T_DAYS / BASIS`, with 91 / 360 = 0.252777…):

- `DF_FC` = 1 + 0.02847 × 91 / 360 = 1.0071965833
- `DF_USD` = 1 + 0.0420063 × 91 / 360 = 1.0106182592

| # | Outcome | Named ranges | Arithmetic | Hand result | Workbook | Difference |
|---|---|---|---|---:|---:|---:|
| 1 | Forward proceeds | `FC_AMT × F0_in` | 2,900,000 × 1.1007 | $3,192,030.00 | $3,192,030 | $0 |
| 2a | Money market, step 1: borrow EUR | `FC_AMT / DF_FC` | 2,900,000 ÷ 1.0071965833 | EUR 2,879,279.03 | 2,879,279 | 0 |
| 2b | Money market, step 2: convert at spot | step 1 × `S0_in` | 2,879,279.03 × 1.0975 | $3,160,008.73 | $3,160,009 | $0 |
| 2c | Money market, step 3: invest USD | step 2 × `DF_USD` | 3,160,008.73 × 1.0106182592 | $3,193,562.53 | $3,193,563 (`USD_MM`) | $0 |
| 3a | Put at S_T = 1.042625 (−5%): sell rate | `MAX(S_T, K_PUT)` | MAX(1.042625, 1.0975) | 1.0975 (exercise) | n/a | n/a |
| 3b | Put: USD from the euros | 3a × `FC_AMT` | 1.0975 × 2,900,000 | $3,182,750.00 | n/a | n/a |
| 3c | Put: premium paid today | `PREM_PUT × FC_AMT` | 0.0147 × 2,900,000 | $42,630.00 | $42,630 | $0 |
| 3d | Put: premium at settlement | 3c × `DF_USD` | 42,630 × 1.0106182592 | −$43,082.66 (`FV_PREM_PUT`) | −$43,083 | $0 |
| 3e | Put: net proceeds | 3b + 3d | 3,182,750.00 − 43,082.66 | $3,139,667.34 (`USD_PUT`) | $3,139,667 | $0 |

**Cross-checks**

- **Parity:** `F_IMPLIED` = `S0_in × DF_USD / DF_FC` = 1.0975 × 1.0106182592 ÷ 1.0071965833 = 1.1012284571, which matches the workbook's 1.1012. At full precision, 2,900,000 × 1.1012284571 = $3,193,562.53, the same as step 2c. Rounding the rate to 1.101228 first gives $3,193,561.20, $1.33 off, so intermediate values must not be rounded.
- **Parity gap:** forward minus money market = 3,192,030.00 − 3,193,562.53 = −$1,532.53, which matches the workbook's `PARITY_GAP` of −$1,533 (−0.048%).
- **Put floor:** any S_T below `K_PUT` gives the same result, because step 3a always returns 1.0975. So $3,139,667.34 is the floor (`USD_FLOOR_PUT`) for every downside row, not only −5%.

All three outcomes reconcile to the workbook to the dollar. The hand results differ from the workbook only by its display rounding to whole dollars.

## 4. Spec retrospective

The fresh run made **no numeric errors**: every figure matched the workbook, so the calculation steps in §4 of the spec were precise enough. The gaps are in what the spec leaves unsaid: how to decide, how to present results, and which of its own figures are current.

### 4.1 What the LLM got wrong or had to guess

| What the LLM did | Spec gap it reveals | v2 fix |
|---|---|---|
| Recommended the forward by reading "protect USD proceeds" as "maximize certainty" and assuming treasury holds no view on the euro | **The largest gap.** §1 states only the objective ("protect USD proceeds at an acceptable cost, while showing how much upside each strategy gives up"), and §5 hands the decision to the Stage 5 memo with no criteria. The spec never says how much risk the firm accepts, whether there is a budget rate to beat, or whether treasury has a euro view. The recommendation was the LLM's judgment, not the spec's; a reader with different assumptions could pick the put from the same documents. | Add a decision-criteria section to §1: risk tolerance, budget rate, treasury's euro view, and which break-even drives the choice |
| Rounded halves to even, giving $1 differences in six no-hedge rows and fourth-decimal differences in two S_T labels (§2.3) | The spec defines what to calculate but not how to present it. Its only mentions of rounding are check tolerances (§3, §6.3). | Add a presentation rule: round displayed dollars half up to $1 and rates to four decimals; keep full precision in calculations |
| Computed a put break-even against the money market (1.1161) that the workbook lacks | The spec defines only `BREAKEVEN_PUT_FWD`. The money-market version was dropped with the forward-source toggle in v0.6, yet §6.2 still quotes its old placeholder value (1.1341). With the forward and money market $1,533 apart, a CFO may compare the put against either. | Add `BREAKEVEN_PUT_MM` = `(USD_MM − FV_PREM_PUT) / FC_AMT` to §4 Step 6, or state which break-even the decision uses |
| Extended the comparison-only call to +8%; the workbook's call rows stop at +5% | The spec does not say whether the extension block includes the call. | State the call's scope in §4 Step 7 |
| Ignored the stale 1.1653 in the §2.1 inputs table, and §6.2's "+6% and +7%" rows and "+5.8%" break-even, which contradict §7 (+8% rows, +7.53%) | The spec contradicts itself. The LLM reached the right answer by trusting the right lines; a less careful reader might not. | Add a clean-up rule for each version: when an input changes, search the spec for the old value and update every occurrence |
| Treated the forward and money market as equivalent ($1,533 apart, within the bank's spread and the SOFR/Euribor basis) and called the parity pass narrow | **Not a gap.** The spec's parity rule (§3, §4 Step 3) and the memo's requote framing (§4) were followed as written. | None. This is evidence the parity treatment worked. |

**Limit of the test:** both documents gave away answers. The spec's §5.1 and §5.2 list the base-case figures and expected check values, and the memo's §4 and §9 tables list the forward, money-market and put results. The LLM even said its figures "reproduce spec §5.1 and match the FX Lab cross-check in the market-data memo (§9)". The base-case match is therefore weak evidence. The grid rows from −5% to +8% appear in neither document, so they are the stronger evidence that the documents stand alone.

### 4.2 What v2 of the spec would say differently

v2 would add the decision criteria the spec now leaves to the reader, so the recommendation follows from the spec instead of from the LLM's assumptions. It would add a presentation rule, define which break-even matters, and remove every stale figure when an input changes. For the next production test, I would move the answer key (§5.1 and the expected check values) into a separate file and give the validator a memo with inputs and sources only, so every figure has to be derived.

## Appendix A: Raw LLM output

Unedited output of the run logged in §1.

````markdown
# Hedge Outcomes and Recommendation — Scenario 34 (EUR 2.9M Receivable)

Computed from spec v0.8 (§4 formulas) with the live Stage 4 inputs (20 Nov 2026). All figures reproduce spec §5.1 and match the FX Lab cross-check in the market-data memo (§9).

## Inputs

| Input | Value |
|---|---|
| `FC_AMT` | EUR 2,900,000 |
| `S0_in` | 1.0975 USD/EUR |
| `F0_in` | 1.1007 (bank requote, 2026-11-20) |
| `R_USD` | 4.20063% (3M Term SOFR, ACT/360) |
| `R_FC` | 2.847% (3M Euribor, ACT/360) |
| `T_DAYS` / `BASIS` | 91 / 360 |
| `K_PUT` = `K_CALL` | 1.0975 (`=S0_in`) |
| `PREM_PUT` / `PREM_CALL` | 0.0147 / 0.0199 USD per EUR (scenario) |

## Core figures

| Item | Value |
|---|---|
| `DF_USD` / `DF_FC` | 1.010618 / 1.007197 |
| EUR borrowed / USD at spot | 2,879,279 / $3,160,009 |
| `USD_FWD` | $3,192,030 |
| `USD_MM` | $3,193,563 |
| `F_IMPLIED` | 1.1012 |
| `PARITY_GAP` | −$1,533 (−0.048%; passes 0.05% tolerance, narrowly) |
| Put premium paid / `FV_PREM_PUT` | $42,630 / −$43,083 |
| `USD_FLOOR_PUT` | $3,139,667 |
| `BREAKEVEN_PUT_FWD` | 1.1156 (+1.65% euro rise); vs. money market 1.1161 |
| Call premium paid / `FV_PREM_CALL` (comparison only) | $57,710 / −$58,323 |

## USD proceeds across the grid

Core grid is −5% to +5%; +6% to +8% is the extension block.

| S_T | Move | No hedge | Forward | Money mkt | Put | Call* | Best overall | Best hedge |
|---|---|---:|---:|---:|---:|---:|---|---|
| 1.0426 | −5% | 3,023,612 | 3,192,030 | 3,193,563 | 3,139,667 | 2,965,290 | MM | MM |
| 1.0536 | −4% | 3,055,440 | 3,192,030 | 3,193,563 | 3,139,667 | 2,997,117 | MM | MM |
| 1.0646 | −3% | 3,087,267 | 3,192,030 | 3,193,563 | 3,139,667 | 3,028,945 | MM | MM |
| 1.0756 | −2% | 3,119,095 | 3,192,030 | 3,193,563 | 3,139,667 | 3,060,772 | MM | MM |
| 1.0865 | −1% | 3,150,922 | 3,192,030 | 3,193,563 | 3,139,667 | 3,092,600 | MM | MM |
| **1.0975** | **0%** | **3,182,750** | **3,192,030** | **3,193,563** | **3,139,667** | **3,124,427** | **MM** | **MM** |
| 1.1085 | +1% | 3,214,577 | 3,192,030 | 3,193,563 | 3,171,495 | 3,188,082 | No hedge | MM |
| 1.1194 | +2% | 3,246,405 | 3,192,030 | 3,193,563 | 3,203,322 | 3,251,737 | No hedge | Put |
| 1.1304 | +3% | 3,278,232 | 3,192,030 | 3,193,563 | 3,235,150 | 3,315,392 | No hedge | Put |
| 1.1414 | +4% | 3,310,060 | 3,192,030 | 3,193,563 | 3,266,977 | 3,379,047 | No hedge | Put |
| 1.1524 | +5% | 3,341,888 | 3,192,030 | 3,193,563 | 3,298,805 | 3,442,702 | No hedge | Put |
| 1.1633 | +6% | 3,373,715 | 3,192,030 | 3,193,563 | 3,330,632 | 3,506,357 | No hedge | Put |
| 1.1743 | +7% | 3,405,542 | 3,192,030 | 3,193,563 | 3,362,460 | 3,570,012 | No hedge | Put |
| 1.1853 | +8% | 3,437,370 | 3,192,030 | 3,193,563 | 3,394,287 | 3,633,667 | No hedge | Put |

\*Call is comparison only: it does not hedge a EUR receivable and is excluded from the rankings.

## Hedge profit vs. no hedge

| S_T | Move | Forward | Money mkt | Put |
|---|---|---:|---:|---:|
| 1.0426 | −5% | +168,418 | +169,950 | +116,055 |
| 1.0536 | −4% | +136,590 | +138,123 | +84,227 |
| 1.0646 | −3% | +104,763 | +106,295 | +52,400 |
| 1.0756 | −2% | +72,935 | +74,468 | +20,572 |
| 1.0865 | −1% | +41,108 | +42,640 | −11,255 |
| 1.0975 | 0% | +9,280 | +10,813 | −43,083 |
| 1.1085 | +1% | −22,547 | −21,015 | −43,083 |
| 1.1194 | +2% | −54,375 | −52,842 | −43,083 |
| 1.1304 | +3% | −86,202 | −84,670 | −43,083 |
| 1.1414 | +4% | −118,030 | −116,497 | −43,083 |
| 1.1524 | +5% | −149,858 | −148,325 | −43,083 |
| 1.1633 | +6% | −181,685 | −180,152 | −43,083 |
| 1.1743 | +7% | −213,512 | −211,980 | −43,083 |
| 1.1853 | +8% | −245,340 | −243,807 | −43,083 |

## Recommendation: forward hedge at 1.1007

Lock in **$3,192,030**.

- **Certainty fits the objective.** The goal is to protect USD proceeds. The forward gives a known amount; no hedge wins only if the euro strengthens and would bring in about $168,000 less at −5%.
- **Forward vs. money market.** The money-market hedge is $1,533 ahead on paper (0.048%), about the size of the bank's spread and the SOFR/Euribor basis. It also requires a EUR loan and a USD deposit, whose bid-ask costs the model excludes. The two are equivalent in practice, and the forward is one contract instead of two.
- **Why not the put.** Its floor ($3,139,667) is $52,363 below the forward, and it only beats the forward if the euro rises more than 1.65% (above 1.1156). It costs $43,083 for upside on a position the firm is trying to protect, so it fits only if treasury holds a real view that the euro will rise. Its premium is a scenario assumption, not a live at-the-money price at 1.0975.
````
