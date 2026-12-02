<div style="border-top: 6px solid #024731; border-bottom: 1px solid #B2B2B2; padding: 12px 0; margin-bottom: 24px; font-family: 'Open Sans', Helvetica, Arial, sans-serif;">
  <div style="color: #024731; font-weight: 700; letter-spacing: 0.06em; text-transform: uppercase; font-size: 0.85rem;">University of Hawaiʻi at Mānoa · Shidler College of Business</div>
  <div style="color: #000000; font-weight: 700; font-size: 1.25rem; margin-top: 4px;">FIN 321: International Finance and Securities</div>
  <div style="color: #525252; font-weight: 400; font-size: 0.95rem;">FX Transaction Hedging Project — Technical Specification</div>
</div>

# ERP Software Firm — FX Transaction Hedge Model · Technical Specification

> <span style="color:#024731; font-weight:700;">Technical specification</span> for the FX transaction hedge model — the named-range contract, calculation flow, and validation checks, precise enough that an AI or a colleague could build (or rebuild) the workbook from this document alone. This spec is the input the AI-assisted build works from.

| Field | Value |
|------|------|
| **Created by** | Vanessa Louie |
| **Updated by** | Vanessa Louie |
| **Date Created** | 2026-11-06 |
| **Date Updated** | 2026-12-02 |
| **Version** | 0.8 |
| **LLM Used** (optional) | Claude: helped fit my draft to the course template and recomputed the check figures; I reviewed every figure and wrote the model review (§6.1–6.2). v0.4: Claude drafted the edits from my build-contract decisions. v0.5: Claude built the workbook and documented the build decisions I approved. v0.6: Claude drafted the toggle-removal edits I specified and rebuilt the workbook |
| **Role** | Treasury Analyst |
| **Audience** | CFO |
| **Companion Workbook** | `capabilities/fx-hedging/model.xlsx` (Scenario 34, `erp-software`; built in Stage 3) |

---

## 1. Problem Statement

A U.S. ERP-software firm (functional currency USD) has invoiced a Dutch retailer EUR 2,900,000, settling in 91 days. Rates are quoted in USD per EUR, so a euro depreciation over the horizon would reduce realized USD proceeds, and the dollar amount is unknown until settlement. The objective is to protect USD proceeds at an acceptable cost, while showing how much upside each strategy gives up. This specification documents the framework used to compare four strategies — **no hedge**, **forward hedge**, **money-market hedge**, and **option (put) hedge** — and to produce the sensitivity evidence behind the Stage 5 decision memo to the CFO of the corporate treasury function. The EUR call is also calculated, for comparison only: a call does not hedge a EUR receivable, so it is excluded from the strategy ranking.

---

## 2. Inputs (Known Variables)

All inputs are workbook **named ranges** on the Inputs tab. The ten marked **Contract** are the build contract's required named ranges; `BASIS`, `STEP_FRAC`, the five `TOL_*` tolerances, and the §2.2 values are extra named ranges, which the contract allows. Sources, dates, and access timestamps are stored **once**, in the Cover tab's provenance block (§5); every other tab references that block instead of repeating it. Every market value below is **indicative, replaced with live data at Stage 4**, except `FC_AMT`, `T_DAYS`, and the option premiums, which are fixed by the scenario.

### 2.1 Core Inputs

| Standardized Name | Contract | Cell | Fill | Description | Unit | Placeholder | Stage 4 source |
|-------------------|:--:|------|------|-------------|------|--------:|----------------|
| `FC_AMT` | ✓ | `Inputs!C4` | Yellow | EUR receivable | EUR | 2,900,000 | Fixed by scenario |
| `S0_in` | ✓ | `Inputs!C5` | Yellow | Spot at inception | USD per EUR | 1.1157 | 6 Nov 2026 intraday, PrimeXBT; replace with the refresh-day close (e.g., Yahoo Finance EURUSD=X), with timestamp |
| `F0_in` | ✓ | `Inputs!C6` | Yellow | 91-day forward | USD per EUR | 1.1653 | The bank's quote, or a requote from the bank |
| `R_USD` | ✓ | `Inputs!C7` | Yellow | USD rate to settlement | Annual %, ACT/360 | 4.0669% | 3-month CME Term SOFR, 5 Nov 2026, global-rates.com; same series at Stage 4 |
| `R_FC` | ✓ | `Inputs!C8` | Yellow | EUR rate to settlement | Annual %, ACT/360 | 2.812% | 3-month Euribor, 5 Nov 2026, global-rates.com; same series at Stage 4 |
| `T_DAYS` | ✓ | `Inputs!C9` | Yellow | Days to settlement | Days | 91 | Fixed by scenario |
| `BASIS` | | `Inputs!C10` | Blue | Day-count denominator (assumption) | Days | 360 | Both legs ACT/360, so a single value is exact |
| `K_PUT` | ✓ | `Inputs!C11` | Green | Put strike: the formula `=S0_in` (at the money), not a typed value | USD per EUR | 1.1157 | Follows `S0_in` automatically |
| `K_CALL` | ✓ | `Inputs!C12` | Green | Call strike: the formula `=S0_in` (at the money), not a typed value | USD per EUR | 1.1157 | Follows `S0_in` automatically |
| `PREM_PUT` | ✓ | `Inputs!C13` | Yellow | Put premium per 1 EUR | USD | 0.0147 | Fixed by scenario (retail option quotes are unreliable) |
| `PREM_CALL` | ✓ | `Inputs!C14` | Yellow | Call premium per 1 EUR (comparison only) | USD | 0.0199 | Fixed by scenario |
| `STEP_FRAC` | | `Inputs!C15` | Blue | Sensitivity grid step (assumption) | % | 1% | Fixed by design |
| `TOL_USD` | | `Inputs!C17` | Blue | Checks tolerance for USD amounts; also used for EUR amounts (±1 unit) | USD / EUR | 1 | Fixed by design |
| `TOL_FACTOR` | | `Inputs!C18` | Blue | Checks tolerance for growth factors | Factor | 0.000001 | Fixed by design |
| `TOL_RATE` | | `Inputs!C19` | Blue | Checks tolerance for exchange rates | USD per EUR | 0.0001 | Fixed by design |
| `TOL_PARITY` | | `Inputs!C20` | Blue | Checks tolerance for the parity gap, as % of `USD_MM` | % | 0.05% | Fixed by design |
| `TOL_EXACT` | | `Inputs!C21` | Blue | Checks tolerance for exact checks (row count, constancy, middle row) | n/a | 0 | Fixed by design |

### 2.2 Derived / Intermediate Values

| Name | Description | Source |
|------|-------------|--------|
| `DF_USD` / `DF_FC` | Growth factors to settlement | `1 + R_USD × T_DAYS / BASIS` / `1 + R_FC × T_DAYS / BASIS` |
| `FV_PREM_PUT` | Put premium carried to settlement (negative = cost) | `−PREM_PUT × FC_AMT × DF_USD` |
| `FV_PREM_CALL` | Call premium carried to settlement (negative = cost) | `−PREM_CALL × FC_AMT × DF_USD` |
| `F_IMPLIED` | CIP-implied forward | `S0_in × DF_USD / DF_FC` |
| `EUR_BORROWED` | Money-market Step 1: EUR borrowed today | `FC_AMT / DF_FC` |
| `USD_AT_SPOT` | Money-market Step 2: borrowed EUR converted at spot | `EUR_BORROWED × S0_in` |
| `PARITY_GAP_PCT` | Parity gap as a share of money-market proceeds | `PARITY_GAP / USD_MM` |
| `PREM_PUT_USD` | Put premium paid today | `PREM_PUT × FC_AMT` |
| `PREM_CALL_USD` | Call premium paid today (comparison only) | `PREM_CALL × FC_AMT` |
| `S_T_grid` | Settlement spot grid | `S0_in × (1 + i × STEP_FRAC)`, i = −5 … +5. `i` is generated by formula (`ROW()`-based, centred on the middle row), not typed; the extension rows continue it with `MAX(core i) + ROWS(...)` |
| `USD_NO_HEDGE` | USD proceeds under no hedge | `S_T × FC_AMT` |

---

## 3. Assumptions & Constraints

- **Quote convention:** USD per EUR; a higher quote means the euro has strengthened.
- **Horizon:** single maturity, `T_DAYS = 91`.
- **Day-count basis:** simple interest, `r × T_DAYS / BASIS`. 3-month SOFR and 3-month Euribor are both ACT/360, so the single `BASIS = 360` is exact and no `BASIS_USD` / `BASIS_FC` split is needed.
- **Parity:** the money-market hedge should replicate the forward under covered interest-rate parity (CIP). At Stage 4, a gap larger than rounding is a finding about the inputs, not a model error.
- **Bank quote vs. CIP (resolved at Stage 4):** the scenario's 1.1653 forward sat about 4.1% above the CIP-implied forward at the Stage 2 placeholders (1.1192) and 5.82% above it at the live 20 Nov 2026 inputs (1.1012), so the parity check failed. This was recorded, not hidden. The bank requoted 1.1007 on 2026-11-20, −0.048% vs. CIP, and the parity check now passes.
- **Option premium:** paid upfront in USD, quoted per 1 EUR (no contract multiplier), a **negative cash flow** carried forward at `R_USD`.
- **Excluded from the base case:** counterparty and credit risk, transaction costs and bid-ask spreads, tax and accounting treatment.
- **Scenario construction:** `S_T` varies deterministically across a grid; no probabilities and no volatility model.

---

## 4. Calculation Flow

Named-range pseudocode for the **receivable**; each numbered sub-step lives in its own cell.

### Step 1 — Derived inputs

1. `DF_USD` = `1 + R_USD × T_DAYS / BASIS` *(growth factor, not a fractional discount factor)*
2. `DF_FC` = `1 + R_FC × T_DAYS / BASIS`
3. `FV_PREM_PUT` = `−PREM_PUT × FC_AMT × DF_USD`
4. `FV_PREM_CALL` = `−PREM_CALL × FC_AMT × DF_USD`

### Step 2 — Forward hedge (certainty benchmark)

- `USD_FWD` = `FC_AMT × F0_in`, locked in at t₀ and constant across the grid.

### Step 3 — Money-market hedge (three steps, then the parity check)

1. Borrow EUR today: `FC_AMT / DF_FC` *(sized so the receivable repays the loan exactly)*.
2. Convert at spot: `(FC_AMT / DF_FC) × S0_in`.
3. Invest the USD to maturity: `USD_MM` = `(FC_AMT / DF_FC) × S0_in × DF_USD`.

Then `F_IMPLIED` = `S0_in × DF_USD / DF_FC` and `PARITY_GAP` = `FC_AMT × F0_in − USD_MM` (USD and % of `USD_MM`).

> **Parity check:** `USD_MM ≈ USD_FWD` within 0.05%. With the bank's original 1.1653 quote, the gap at the live Stage 4 inputs was 5.82% ($185,807); it was flagged, not fixed. With the bank's 2026-11-20 requote (1.1007), the gap is −$1,533 (−0.048%) and the check passes.

### Step 4 — Option hedge (floor with upside)

- Pay `PREM_PUT × FC_AMT` USD today for a EUR put with strike `K_PUT`.
- `USD_PUT(S_T)` = `MAX(S_T, K_PUT) × FC_AMT + FV_PREM_PUT`
- Put intrinsic payoff (reference only, its own column): `MAX(K_PUT − S_T, 0) × FC_AMT`. It does not feed `USD_PUT` or any output.
- `BREAKEVEN_PUT_FWD` = `F0_in − FV_PREM_PUT / FC_AMT` *(settlement spot at which the put matches the forward)*

### Step 5 — Sensitivity table (rows of the grid)

| Column | Output | Formula |
|--------|--------|---------|
| No hedge | `USD_NO_HEDGE(S_T)` | `S_T × FC_AMT` |
| Forward | `USD_FWD` | constant across rows |
| Money market | `USD_MM` | constant across rows |
| Option (put) | `USD_PUT(S_T)` | `MAX(S_T, K_PUT) × FC_AMT + FV_PREM_PUT` |
| Hedge profit | `HEDGE_PROFIT_k(S_T)` | `USD_k − USD_NO_HEDGE`, one sub-column per active hedge |
| Overall winner | label | `ARGMAX(USD_NO_HEDGE, USD_FWD, USD_MM, USD_PUT)`; the call is excluded |
| Best active hedge | label | `ARGMAX(USD_FWD, USD_MM, USD_PUT)`; the call is excluded |

### Step 6 — Summary metrics

- `USD_FLOOR_PUT` = `MIN(USD_PUT)` across `S_T_grid`
- `USD_BASE_k` = `USD_k` at `S_T = S0_in` for each strategy (feeds §5.1)

### Step 7 — Call option (comparison only)

On the Option tab, below the put, under the label **"Comparison only: a call does not hedge a EUR receivable."**

- Premium paid today: `PREM_CALL × FC_AMT` USD
- `FV_PREM_CALL` = `−PREM_CALL × FC_AMT × DF_USD`
- Net call payoff for each settlement spot (its own column): `CALL_NET(S_T)` = `MAX(S_T − K_CALL, 0) × FC_AMT + FV_PREM_CALL`
- Call proceeds, consistent with the other strategies: `USD_CALL(S_T)` = `S_T × FC_AMT + CALL_NET(S_T)`

The call is excluded from the overall-winner and best-active-hedge labels (Step 5). A payable variant is not built.

---

## 5. Outputs

**Workbook tabs and their purpose:**

| Tab | Purpose |
|-----|---------|
| Cover | Title, scenario, author, version, date, one-line purpose, and the data-provenance block (below) |
| Legend-Key | Color legend (cell fill): yellow inputs, blue assumptions (`BASIS`, `STEP_FRAC`, `TOL_*`), gray final outputs (strategy summary block, Sensitivity result columns and winner labels, Checks Result column), green every other formula. Fulfils the contract's Legend/Key tab; Excel does not allow "/" in tab names |
| Inputs | All §2.1 named ranges at their stated cells, with units; sources are referenced from the Cover provenance block, not repeated |
| Forward | Forward hedge calculation (§4 Step 2) |
| MoneyMarket | Three-step money-market hedge, `F_IMPLIED`, and the parity check (§4 Step 3). Its parity PASS/FAIL cell is green (a working result); the Checks tab Result column is the gray output |
| Option | Put payoff for each settlement spot, a "Put intrinsic payoff" reference column, and the break-even (§4 Step 4); call, comparison only (§4 Step 7) |
| Sensitivity | Grid, proceeds per strategy, hedge-profit columns, winner labels, and the chart (§4 Steps 5–6, §7) |
| Checks | One row per validation check and per §5.1 figure (§5.2) |
| Notes & Assumptions | Assumptions and limitations; sources are referenced from the Cover provenance block |

**Cover data-provenance block** (the only place sources are stored), marked **"Live market data, retrieved 20 Nov 2026 (Stage 4). Rates show the date the rate applies to."**

| Input | Source | Date |
|-------|--------|------|
| `S0_in` | Yahoo Finance EURUSD=X, delayed quote taken after the 17:00 New York close (https://finance.yahoo.com/quote/EURUSD=X/) | 20 Nov 2026 22:29:46 GMT |
| `F0_in` | Bank requote, 91-day forward (replaces the scenario's 1.1653 quote, which sat 5.82% above the CIP-implied forward) | Bank requote, 2026-11-20 |
| `R_USD` | 3-month CME Term SOFR, global-rates.com (https://www.global-rates.com/en/); latest available at access | Rate date 19 Nov 2026; accessed about 13:00 HST 20 Nov 2026 (23:00 GMT) |
| `R_FC` | 3-month Euribor, global-rates.com (https://www.global-rates.com/en/); latest available at access | Rate date 19 Nov 2026; accessed about 13:00 HST 20 Nov 2026 (23:00 GMT) |

| Output | Description | Format | Purpose |
|--------|-------------|--------|---------|
| Strategy summary | `USD_FWD`, `USD_MM`, `F_IMPLIED`, `PARITY_GAP`, `USD_BASE_k`, `USD_FLOOR_PUT`, `BREAKEVEN_PUT_FWD` | Table above the grid | Executive at-a-glance |
| Sensitivity table + hedge profit | USD proceeds and `USD_k − USD_NO_HEDGE` per strategy across `S_T_grid` | Sensitivity tab | Core evidence; isolates hedge value-add |
| Winner / best-hedge labels | `ARGMAX` labels per row, call excluded | Two label columns | Quick-read decision cue |
| Sensitivity chart | USD proceeds vs. `S_T`, four strategies | Embedded line chart | Visual comparison |
| Executive summary | Recommendation narrative | Stage 5 decision memo | Downstream deliverable |

### 5.1 Computed Base-Case Values

At `S_T = S0_in = 1.0975`, live Stage 4 inputs (20 Nov 2026; `F0_in` = 1.1007, the bank's requote of 2026-11-20) — the regression checkpoint, verified by hand.

| Strategy | USD Proceeds (Receivable) | USD Outlay (Payable) | Hedge Profit vs. No Hedge |
|----------|--------------------------:|---------------------:|--------------------------:|
| No hedge | $3,182,750 | n/a | — |
| Forward | $3,192,030 | n/a | +$9,280 |
| Money market | $3,193,563 | n/a | +$10,813 |
| Option (put) | $3,139,667 | n/a | −$43,083 |

Check figures: `DF_USD` 1.010618 · `DF_FC` 1.007197 · EUR borrowed 2,879,279 · USD at spot $3,160,009 · `F_IMPLIED` 1.1012 · `PARITY_GAP` −$1,533 (−0.048%, within `TOL_PARITY`) · premium paid $42,630 · `FV_PREM_PUT` −$43,083 · `USD_FLOOR_PUT` $3,139,667 · `BREAKEVEN_PUT_FWD` 1.1156 · call premium paid $57,710 · `FV_PREM_CALL` −$58,323 · `USD_CALL` at `S_T = S0_in` $3,124,427 (comparison only).

With the bank's original quote (`F0_in` = 1.1653), the forward-based figures were: forward $3,379,370 (+$196,620) · `PARITY_GAP` $185,807 (5.82%, parity FAIL) · `BREAKEVEN_PUT_FWD` 1.1802.

Stage 3 placeholder values, for reference (spot 1.1157, `R_USD` 4.0669%, `R_FC` 2.812%): no hedge $3,235,530 · forward $3,379,370 · money market $3,245,721 · put $3,192,462 · `PARITY_GAP` $133,649.

These base-case values and check figures are what the build contract calls the "§7 check figures." The Checks tab (§5.2) tests each one.

### 5.2 Checks Tab

Rows for the §6.3 checks, then one row per §5.1 base-case value and check figure:

| §6.3 check row | Calculated | Expected | Tolerance |
|----------------|------------|---------:|-----------|
| Parity | `PARITY_GAP_PCT` | 0 | `TOL_PARITY` |
| Kink | `USD_PUT` at `S_T = K_PUT` | 3,192,462 | `TOL_USD` |
| Constancy: forward | max − min of forward proceeds across the core grid | 0 | `TOL_EXACT` |
| Constancy: money market | max − min of money-market proceeds across the core grid | 0 | `TOL_EXACT` |
| Grid: row count | `COUNT(S_T_grid)` | 11 | `TOL_EXACT` |
| Grid: middle row = spot | `MEDIAN(S_T_grid) − S0_in` | 0 | `TOL_EXACT` |
| Grid: symmetry | `(MIN + MAX of S_T_grid) / 2 − S0_in` | 0 | `TOL_RATE`, not `TOL_EXACT`, because floating-point rounding can leave a tiny nonzero difference |

Columns:

| Column | Content |
|--------|---------|
| Check | Name of the check or figure |
| Expected | The §5.1 figure, or the rule's target (0 for a gap, 11 for the row count). Filled yellow and labeled **"Reference inputs, typed by design."** These are the only typed numbers outside the Inputs tab |
| Calculated | A formula pointing at the workbook cell being checked |
| Difference | `Calculated − Expected` |
| Tolerance | A formula pointing at a named tolerance (§2.1): `TOL_PARITY` (0.05% of `USD_MM`), `TOL_USD` (±1 for USD and EUR amounts), `TOL_FACTOR` (±0.000001), `TOL_RATE` (±0.0001), `TOL_EXACT` (0) |
| Result | `=IF(ABS(Difference) <= Tolerance, "PASS", "FAIL")` |

Failing checks stay visible as FAIL; no check is ever hard-coded or overridden to pass. The parity check is expected to show FAIL at placeholder inputs (§3).

---

## 6. Model Review — What Worked & What to Improve

### 6.1 What Worked

- **Clear certainty baseline:** Explicit forward and money-market formulas (§4, Steps 2–3) establish locked-in USD benchmarks, isolating the exact dollar cost of the put's optionality as the gap between the put floor and those certainty baselines (§5.1).
- **Upfront parity verification:** Defining `F_IMPLIED` alongside `F0_in` surfaced the scenario's stale forward (about 1.1192 implied vs. 1.1653 quoted, a $133,649 gap) before writing any workbook code. The audit rule in §6.3 ensures this gap is caught cleanly during the build.
- **End-to-end named-range architecture:** Building every calculation on standardized named ranges (§2.1, §4) rather than hardcoded cell references ensures the sensitivity grid and summary metrics respond dynamically to spot or rate changes. Stage 3 will validate this by shifting an input and verifying downstream updates.
- **Fair time-value accounting for option premia:** Compounding the upfront premium to settlement via `FV_PREM_PUT` and `DF_USD` puts the option proceeds on equal footings with the forward and money-market cash flows. The kink verification check in §6.3 confirms the net payoff structure at strike.

### 6.2 What to Improve

1. **The forward is stale, the biggest risk.**
   - **Size of the gap:** 1.1653 is about 4.1% above the implied 1.1192. The money-market hedge gives about $3,245,721 against $3,379,370 for the forward, a shortfall of $133,649.
   - **Likely cause:** the scenario's indicative forward probably dates from an earlier, higher spot. This is unconfirmed.
   - **Consequence for the grid:** with the stale forward, the forward beats the put and the money-market hedge at every grid row, so the sensitivity results would mislead.
   - **Consequence for the break-even:** the put-versus-forward break-even is about 1.1802 against the placeholder forward, but about 1.1341 against the money-market proceeds. The Stage 1 hypothesis of "near 1.18" depends on the stale quote.
   - **Action item (Stage 3):** add a forward-source toggle in the Inputs tab to choose between the quoted forward and `F_IMPLIED`. The parity check must always run against the quoted forward, so the toggle cannot hide the gap.
   - **Action item (Stage 4):** replace the placeholder with a live forward or the CIP-implied one, and comment on the gap. Until then, label every forward-based output as a placeholder, and do not base the Stage 5 recommendation on it.
   - **Status (Stage 4):** resolved. The toggle was removed on instructor feedback (v0.6), so `F0_in` is always the bank's quote. At the live 20 Nov 2026 inputs the original quote sat 5.82% ($185,807) above CIP, so I asked the bank for a requote. The bank requoted 1.1007 on 2026-11-20 (v0.8), and the parity check passes (−0.048%).
2. **Spot is intraday, not a close.** 1.1157 was an intraday level on November 6. **Action item:** replace it with the close, then recompute the strikes and the base-case and check figures in §5.1. **Status (Stage 4):** resolved. Spot is 1.0975 (Yahoo Finance EURUSD=X, 20 Nov 2026 22:29:46 GMT, after the New York close); the strikes and §5.1 were recomputed.
3. **The two rates are different benchmarks.** 3-month Term SOFR is a secured rate and 3-month Euribor is an unsecured one, and neither is exactly 91 days or the firm's own borrowing cost. Part of any parity gap could come from this mismatch. **Action item:** record the benchmarks in the Notes tab and test the sensitivity to them at Stage 4. **Status (Stage 4):** partly done. The benchmarks and the secured/unsecured difference are documented in the market-data memo (§3), with a rough sensitivity: a 0.25-point change in the rate gap moves the implied forward by about 0.0007 (about $2,000). Not yet added to the Notes tab.
4. **The grid does not reach the break-even.** The ±5% grid (about 1.0599 to 1.1715) stops short of `BREAKEVEN_PUT_FWD` (about 1.1802, roughly +5.8% above spot). **Action item:** add optional +6% and +7% rows in a separate extension block below the 11-row core grid (excluded from the grid check in §6.3), and state the break-even in the output summary, so the CFO can see how large a euro rally the put needs to beat the forward. The primary chart plots only the 11-row core grid; a second, smaller chart titled "Extended grid: put break-even vs forward" plots all 13 rows with `BREAKEVEN_PUT_FWD` marked. **Status (Stage 4):** with the original quote at the live spot, the break-even was 1.1802 (+7.53%), beyond +7%, so the extension block was widened to +6% to +8% (v0.7). With the bank's requote, the break-even is 1.1156 (+1.65%), inside the core grid.
5. **Frictions and fixed premiums are not modeled.** Net proceeds assume no bid-ask spreads or borrowing premiums, and option premiums are fixed scenario inputs, so they do not adjust if implied volatility changes. **Action item:** add optional cost inputs if time allows, and state both as limitations in the Stage 5 memo (see §8).
6. **The chart x-axes have a fixed minimum.** Both sensitivity charts start the x-axis at a typed 1.05, which is a chart setting, not a formula. **Action item (Stage 4):** if the live spot moves far from 1.1157, re-check that the full grid still shows on both charts and reset the minimum if needed. **Status (Stage 4):** resolved. The fixed minimum cut off the 1.0426 grid row at the live spot, so both charts now use automatic x-axis bounds (v0.7).

### 6.3 Auditability Checklist (validation rules)

- [ ] Every input has a standardized named range from §2.1
- [ ] Every formula in §4 uses named ranges — no cell addresses in the logic
- [ ] **Parity check:** money-market hedge ties to forward hedge within 0.05% — expected to **fail** at placeholders (≈4.1%), must pass with Stage 4 inputs Stage 4: fails with the original quote (5.82%), passes with the bank's 2026-11-20 requote (−0.048%).
- [ ] **Kink check:** put payoff at `S_T = K_PUT` equals `K_PUT × FC_AMT + FV_PREM_PUT` ($3,192,462)
- [ ] **Constancy check (2 rows):** forward and money-market proceeds each do not change across the grid (`TOL_EXACT`)
- [ ] **Grid check (3 rows):** the core grid has exactly 11 rows and its middle row equals `S0_in` (`TOL_EXACT`), and it is symmetric around `S0_in` (`TOL_RATE`, because of floating-point rounding); it is driven by `STEP_FRAC`
- [ ] **No error cells**, and every output is a formula — no typed-in numbers
- [ ] §5.1 base-case and check figures reproduce within rounding, shown row by row on the Checks tab (§5.2)
- [ ] Checks tab: every row has a PASS/FAIL formula; failing checks show FAIL and are never forced to pass
- [ ] Cover provenance block records spot / forward / rate sources with access dates; no other tab stores a source
- [ ] Cell fill colors match the legend: <span style="background:#FFFF00;">yellow</span> inputs, <span style="background:#9BC2E6;">blue</span> assumptions, <span style="background:#D9D9D9;">gray</span> final outputs (strategy summary block, Sensitivity result columns and winner labels, Checks Result column), <span style="background:#C6EFCE;">green</span> every other formula

---

## 7. Sensitivity Plan

- **Grid:** `S_T_grid` spans `S0_in × (1 ± 5%)` in `STEP_FRAC` = 1% increments → 11 rows, 1.0426 to 1.1524, baseline at the live Stage 4 spot 1.0975 (Stage 2 placeholders: 1.0599 to 1.1715 around 1.1157).
- **Strategies plotted:** no hedge, forward, money market, put.
- **Primary chart:** plots only the 11-row core grid. Line chart, `S_T` on the x-axis, USD proceeds on the y-axis. Forward and money-market lines are flat; no hedge is a straight upward line; the put is flat at $3,139,667 up to `K_PUT`, then rises with a kink at the strike.
- **Chart x-axis:** both charts leave the x-axis bounds on automatic, so the full grid stays visible when `S0_in` changes. The fixed 1.05 minimum used at Stage 3 cut off the bottom grid row (1.0426) at the live Stage 4 spot.
- **Secondary table:** hedge profit vs. no hedge for each strategy.
- **Testing the Stage 1 hypothesis (put break-even near 1.18):** with the bank's original 1.1653 quote, `BREAKEVEN_PUT_FWD` was 1.1802, a 7.53% euro rise at the live spot and beyond the core grid, so the extension block was widened to +6% to +8% (v0.7). With the bank's requote (1.1007), the break-even is 1.1156, a 1.65% rise, inside the core grid: the "near 1.18" hypothesis depended on the stale quote. The strategy summary reports the break-even and the required move, and a second, smaller chart titled "Extended grid: put break-even vs forward" plots all 14 rows (core grid plus the +6% to +8% extension block) with `BREAKEVEN_PUT_FWD` marked as a point at (`BREAKEVEN_PUT_FWD`, `USD_FWD`), where the put's proceeds equal the forward's.
- **What the chart should communicate:** the trade-off between **certainty** (forward / money market, flat lines), **optionality** (the put's kink, paid for by the premium), and **naked exposure** (no hedge, unbounded on both sides).

---

## 8. Limitations & Next Steps

**Limitations.** This specification does not incorporate:
- Partial / layered / dynamic hedging (static, full-notional hedge at t₀)
- Credit, counterparty, and settlement risk
- Implied-volatility-based option pricing (premia are scenario inputs, not Black-Scholes outputs)
- Accounting treatment (ASC 815 / IFRS 9 hedge accounting)
- Multi-currency or multi-horizon portfolio effects
- A refreshed forward: `F0_in` is the bank's 2026-11-20 requote and does not update if spot or rates move

**Next steps — later stages will:** (a) build the workbook with AI help, using §4 as the instruction block and §6.2 as the improvement brief (Stage 3); (b) replace the placeholders with live data and the bank's quote, or a requote from the bank, commenting on the gap (Stage 4); (c) verify the model independently before the memo — a separate LLM run, a hand recomputation of the forward, money-market, and put figures, and a check of `F_IMPLIED` against a published bank quote, investigating any figure that differs by more than 0.5%; and (d) translate the sensitivity evidence into the Stage 5 decision memo to the CFO.

---

## Appendix A — Change Log

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 2026-11-06 | Vanessa Louie | Initial draft |
| 0.2 | 2026-11-06 | Vanessa Louie | Moved into the course spec template; adopted the negative-premium sign convention |
| 0.3 | 2026-11-06 | Vanessa Louie | Added the model review (§6.1–6.2) and corrected three points in it; added tab purposes to §5 and the validation rules to §6.3; removed the template's guidance sections |
| 0.4 | 2026-11-13 | Vanessa Louie | Aligned with the build contract: ten contract named ranges with exact Inputs cells; strikes as `=S0_in` formulas; fill-color legend (yellow inputs, blue assumptions, gray final outputs, green every other formula); call calculated for comparison only, with `CALL_NET` payoff and `USD_CALL` proceeds; `STEP_FRAC` (C15) and `FWD_SOURCE` toggle (C16) as named inputs, with `F_USED` feeding `USD_FWD` and `BREAKEVEN_PUT_FWD` while the parity check stays on `F0_in`; provenance moved to a single Cover block; added the Checks tab (§5.2) with yellow reference Expected values |
| 0.5 | 2026-11-13 | Vanessa Louie | Documented the Stage 3 build decisions: five blue `TOL_*` named tolerances (`Inputs!C17`–`C21`, including `TOL_EXACT` = 0); extra §2.2 names (`EUR_BORROWED`, `USD_AT_SPOT`, `PARITY_GAP_PCT`, `PREM_PUT_USD`, `PREM_CALL_USD`); constancy and grid checks split into 2 and 3 Checks rows; separate "Extended grid: put break-even vs forward" chart; "Put intrinsic payoff" reference column; formula-built grid index `i`; "Legend-Key" tab name; green MoneyMarket parity cell; fixed 1.05 chart x-axis minimum (§6.2 item 6); `build-model.ps1` added to rebuild the workbook |
| 0.6 | 2026-11-20 | Vanessa Louie | Removed the forward-source toggle: `FWD_SOURCE` (`Inputs!C16`) and `F_USED` are gone, so `USD_FWD` and `BREAKEVEN_PUT_FWD` read `F0_in` directly; the Stage 4 source for `F0_in` is the bank's quote, or a requote from the bank. `build-model.ps1` and `model.xlsx` rebuilt to match; Checks tab results unchanged (26 PASS, 1 FAIL: parity). `Inputs!C16` is left empty |
| 0.7 | 2026-11-20 | Vanessa Louie | Stage 4 structural fixes after loading live inputs: Cover provenance block now records the live sources (Yahoo Finance spot, 20 Nov 2026 22:29:46 GMT; Term SOFR and Euribor from global-rates.com, rate date 19 Nov 2026, accessed about 13:00 HST 20 Nov 2026; `F0_in` stays the bank's quote); chart x-axes switched from a fixed 1.05 minimum to automatic; extension block widened to +6% to +8% so the extended chart reaches the live break-even. §5.1 figures and the Checks Expected values recomputed for the live inputs and verified by hand (Checks: 26 PASS, 1 FAIL: parity) |
| 0.8 | 2026-12-02 | Vanessa Louie | Bank requote: `F0_in` = 1.1007 (bank requote, 2026-11-20), replacing the scenario's 1.1653, which sat 5.82% above the CIP-implied forward; requote requested by email, and the instructor confirmed 3-month rates for the 91-day tenor. §5.1 forward figures, Cover provenance block, Notes tab, `build-model.ps1` and `model.xlsx` updated; no formula changed. Checks: 27 PASS, 0 FAIL (parity gap −0.048% vs. 0.05% tolerance). Brought §3, the §4 parity note, §6.3 and §7 up to date, and added Stage 4 status lines to §6.2 items 1–4 and 6 (the original review text is kept) |
