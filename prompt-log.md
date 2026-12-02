To be appended after each use of AI

## 2026-11-06
- **Asked:** Fill the course Stage 2 spec template with my scenario (34, erp-software).
- **Produced:** Restructured `capabilities/fx-hedging/spec.md` into the template layout, carrying over my existing inputs, assumptions, calculation flow, and check figures; filled §5.1 base-case values; left §6.1 and §6.2 (model review) for me to write.
- **What was wrong:** Template defaults did not fit the scenario (1-year tenor, GBP 365-day basis, payable variant); the template's premium sign is negative, while my draft subtracted a positive premium.
- **How it was caught:** Claude recomputed every figure in Python and compared it with my draft's check figures (all matched); the sign convention and the template defaults were flagged for me to review.

## 2026-11-06 (second request)
- **Asked:** Check spec.md against the Stage 2 rubric, then restructure it and fix the problems found in my §6.2 text.
- **Produced:** Rubric check (5 met, 2 partial, 2 failed); spec v0.3 in the course template's 8-section structure (§1–8), with my model review in §6.1–6.2, tab purposes in §5, and validation rules in §6.3.
- **What was wrong:** Claude's earlier move into the long course template (v0.2) broke the rubric: it dropped the purpose of each tab, buried the validation rules in a checklist, and roughly doubled the length. In my §6.2: "almost every grid row" should be "every grid row" (the forward beats the put at all 11 rows); the +6%/+7% rows contradicted the "exactly 11 rows" grid check; and one cross-reference pointed to the wrong section. Claude changed the layout once again moving 6.1 and 6.2 to 7.3 and 7.4
- **How it was caught:** Compared the spec line by line against the rubric and recomputed the put proceeds at every grid row. Claude also misread which 8 sections the rubric means and first moved the spec back to my v0.1 layout; I caught it and pointed to the template's §1–8.

## 2026-11-13
- **Asked:** Check that the FX hedging spec is at `capabilities/fx-hedging/spec.md` (move it with `git mv` if it was in `docs/specs/`), and create `capabilities/fx-hedging/README.md` with a one-paragraph description of the folder.
- **Produced:** Confirmed the spec was already in place (no `docs/specs/` folder, so no move); drafted and saved `capabilities/fx-hedging/README.md` describing the Scenario 34 receivable hedge, `spec.md`, and `model.xlsx`.
- **What was wrong:** Claude first tried to save the README without showing the draft, against the "show me every file" rule; I rejected the write. The README names `model.xlsx`, which does not exist until Stage 3; Claude flagged this and I chose to keep the wording.
- **How it was caught:** I rejected the unshown write in the permission prompt; Claude listed the folder contents and found that `model.xlsx` is missing.

## 2026-11-13 (second request)
- **Asked:** Check `spec.md` against the 7-item build contract and list the gaps; then update the spec to v0.4 with my decisions, show the diff, revise, save, commit, and push.
- **Produced:** Gap list (named-range count and cells, legend conflict, call excluded, provenance in three places, Checks tab undefined, "§7" vs §5.1 numbering); spec v0.4 with the ten contract named ranges at `Inputs!C4`–`C14`, `STEP_FRAC` (C15) and `FWD_SOURCE` (C16), strikes as `=S0_in`, a fill-color legend, the call for comparison only (`CALL_NET`, `USD_CALL`), `F_USED` with parity kept on `F0_in`, a single Cover provenance block, and a Checks tab (§5.2).
- **What was wrong:** My first decisions message still had two template placeholders (the ten names, the strike choice); Claude asked instead of guessing. The first v0.4 draft defined the call as payoff only, not proceeds; left gray vs. green undefined; gave the forward toggle and `STEP_FRAC` no name or cell; and had typed Expected values that conflicted with "formulas only." Cell addresses and Checks tolerances were Claude's proposals. My item to remove the +6%/+7% rows was reversed in my next message.
- **How it was caught:** Claude flagged each problem under the draft diff; I decided each fix. Claude recomputed the new call figures in Python ($57,710 premium, −$58,303 `FV_PREM_CALL`, $3,177,227 `USD_CALL` at spot); still drafts until I verify them.

## 2026-11-13 (third request)
- **Asked:** Build the workbook specified in spec v0.4 as `capabilities/fx-hedging/model.xlsx`, ask about ambiguities first, do not commit.
- **Produced:** `model.xlsx` (9 tabs, 39 named ranges, two charts, 27-row Checks tab), built through Excel by a script kept outside the repo. Before building, Claude asked two questions; I chose named tolerance inputs and a separate second chart for the +6%/+7% rows.
- **What was wrong:** The first build runs failed: PowerShell passed array numbers to Excel in a form it could not take, and the script's "§" characters were misread until the file was re-saved with the right encoding. Claude added `TOL_EXACT` (a fifth tolerance) and helper named ranges not listed in the spec; the "/" in "Legend/Key" is not allowed in Excel tab names, so the tab is "Legend-Key."
- **How it was caught:** The build script stopped on the bad cell and reported it; Claude read back every Checks row (26 PASS, parity FAIL as expected), scanned all tabs for error cells (none), and switched `FWD_SOURCE` to "Implied" to confirm the parity check still fails. I still need to audit the workbook.

## 2026-11-13 (fourth request)
- **Asked:** Update `spec.md` to match the built workbook (Legend-Key tab name, five `TOL_*` ranges, five helper ranges, actual check rows, fixed chart x-axis minimum, green MoneyMarket parity cell) and copy `build-model.ps1` into `capabilities/fx-hedging/`.
- **Produced:** Spec edits in §2, §2.1, §2.2, §5, §5.2, §6.2 (new item 6), §6.3, and §7; `capabilities/fx-hedging/build-model.ps1`.
- **What was wrong:** The spec still lags the build in three places I did not list (the second chart, the extra "Put intrinsic payoff" column, the formula-built grid index), and the version and change log were not updated.
- **How it was caught:** Claude compared the build against the spec after the edits and flagged them.

## 2026-11-13 (fifth request)
- **Asked:** Fix those four gaps (separate extension chart with the break-even marked, the intrinsic column, the formula-built `i`, v0.5 with a change-log row), then commit spec, README, workbook + script, and prompt log separately, pushing after each.
- **Produced:** Spec v0.5; `build-model.ps1` updated so the second chart is smaller, titled "Extended grid: put break-even vs forward," and marks the break-even at (`BREAKEVEN_PUT_FWD`, `USD_FWD`); `model.xlsx` rebuilt from it; four commits.
- **What was wrong:** The workbook built earlier did not match the new chart wording in v0.5, so it had to be rebuilt. The first rebuild failed because I had `model.xlsx` open in Excel; Claude stopped and asked instead of closing my window.
- **How it was caught:** Excel refused to overwrite the open file; Claude found the lock file and my open Excel window. After the rebuild Claude re-read the checks (0 error cells, only parity FAIL) and both charts (titles, sizes, marker at x = 1.1802).

## 2026-11-20
- **Asked:** In `spec.md`, remove `FWD_SOURCE` and `F_USED` so every forward output reads `F0_in`, and change the Stage 4 source for `F0_in` (§2.1 and Next steps item (b)) to "the bank's quote, or a requote from the bank."
- **Produced:** Spec edits in §2, §2.1 (`FWD_SOURCE` row removed, new `F0_in` source), §2.2 (`F_USED` row removed), §4 Steps 2–4 (`USD_FWD` and `BREAKEVEN_PUT_FWD` on `F0_in`, toggle sentence removed), §5 legend, §5.1, and §8 item (b).
- **What was wrong:** The edit leaves the spec out of step with other files: §6.2 item 1 still calls for the toggle and a "live or CIP-implied" forward, `Inputs!C16` is now unused, the version and change log were not updated, and `model.xlsx` and `build-model.ps1` still contain the toggle.
- **How it was caught:** Claude searched the spec and the build for the removed names after editing and flagged what remained.

## 2026-11-20
- **Asked:** Do items 3 and 4 from the previous entry: remove `FWD_SOURCE` and `F_USED` from `build-model.ps1`, rebuild `model.xlsx`, confirm the Checks tab results are unchanged, and bump `spec.md` to v0.6 with a change-log row. I will rewrite §6.2 item 1 myself.
- **Produced:** `build-model.ps1` without the toggle (Inputs row 16 and its dropdown, the Forward tab's toggle and `F_USED` rows, the MoneyMarket toggle note, the Sensitivity summary "Forward source" row, and `FWD_SOURCE` in the legend); `USD_FWD` and `BREAKEVEN_PUT_FWD` now read `F0_in`. `model.xlsx` rebuilt. Spec v0.6: version, date, LLM-used note, and change-log row.
- **What was wrong:** Nothing failed. Removing the toggle leaves `Inputs!C16` and the Sensitivity summary row 4 empty; rows were not renumbered, because the Checks tab and `USD_FLOOR_PUT` point at fixed Sensitivity cells.
- **How it was caught:** Claude dumped the Checks tab before and after the rebuild and compared them: identical (27 rows, 26 PASS, parity FAIL at 4.1177%), with 0 error cells and neither name left in the Name Manager.

## 2026-11-21
- **Asked:** Move the Engagements section from the end of `RESUME.md` to the end of `README.md`, show both files before committing, and commit with a message that says what changed.
- **Produced:** `RESUME.md` now ends at the Skills and Interests section; `README.md` ends with `## Engagements` and the `[Resume](RESUME.md)` link.
- **What was wrong:** In `RESUME.md` the section was indented two spaces and the link pointed to the resume from inside the resume itself. Claude removed the indent when moving it and also removed the whitespace-only line above it.
- **How it was caught:** Claude showed the `git diff` and both full files before committing.

## 2026-12-02
- **Asked:** Stage 4 (sessions from 2026-11-20 to 2026-12-02): help me choose and record live inputs (spot, 3-month Term SOFR, 3-month Euribor), enter them in `model.xlsx`, fix what broke, and add their sources and times to the Cover provenance block; set up the market-data memo skeleton; draft my requote email to the bank. After the bank's requote and the 2026-11-22 review: put the verified Expected values into the Checks tab, enter the 1.1007 requote in `F0_in`, bring the spec and memo up to date, check my memo TODOs, and commit.
- **Produced:** Live inputs in `Inputs!C5`, `C7`, `C8` only (spot 1.0975, Term SOFR 4.20063%, Euribor 2.847%); a second calculation of every check figure in Python; `build-model.ps1` updated (provenance with URLs and access times, automatic chart x-axes, +8% extension row, placeholder labels replaced) and `model.xlsx` rebuilt; spec v0.7 and v0.8; the memo skeleton (`data/2026-11-20-scenario34-market-data-memo.md`) with fact tables, and later the requote tables and TODO notes for my explanations; the requote email draft. Three commits: verified Expected values (26 PASS, parity FAIL), the requote (27 PASS, parity gap −0.048%), and the memo update.
- **What was wrong:** The Stage 4 instructions call for 1-year rates; Claude suggested 3-month rates to match the 91-day tenor, which the instructor later confirmed. Claude first presented "Pair A / Pair B" without saying they were its own labels, not the instructor's. Claude's sanity rule that rates move "a few hundredths" in two weeks was too tight (Term SOFR rose 0.13 points). Live data broke three things: 17 typed Expected values went stale (18 FAIL), the fixed 1.05 chart minimum cut off the 1.0426 grid row, and the +7% extension row stopped short of the 1.1802 break-even. My committed memo §8 said the Expected values had been retyped while the committed workbook still had the old ones, which cost three points. My first push of that fix did not reach GitHub. The committed memo dated the requote 2026-11-23 in §4 and §10 (the date I received it, not its 2026-11-20 date), kept an outdated "Recommendation framing" bullet in §10, and showed the old gap in §9 as −$185,807 while the workbook shows +$185,807; all three were fixed in a follow-up commit.
- **How it was caught:** Claude read the workbook back after loading live data (Checks tab, error scan, chart axis bounds). The professor's 2026-11-22 review found the memo/workbook mismatch in `Checks!B8` and `Checks!C4`. Claude compared `git ls-remote` with my local commit and found the push missing. Claude reviewed my memo against the workbook before the final commit and found the TODOs, the date, and the sign. Claude declined to write the memo's explanations, per AGENTS.md, and left them for me.
