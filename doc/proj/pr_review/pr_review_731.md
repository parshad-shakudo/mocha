## Summary

PR #731 is a documentation-only change (2 files, `doc/proj/rstmgr.md` new, `doc/proj/stages.md` +2/-1) that adds the D1 (design) sign-off checklist for the reset manager and advances its Design stage from D0 to D1 in the status table.
No RTL, DV, or Python code is touched.

Scope reviewed: `mocha/` tree, no vendored DV library (`hw/vendor/lowrisc_ip/dv/sv/`) touched, so 0.1's Blocker condition does not apply.
This is a design (D1) sign-off, not a verification (V1) sign-off; rstmgr's Verification stage stays at V0 in this PR, and this was reviewed against the D1 checklist only rather than importing V1 expectations onto it.

Verification risk: the change itself doesn't touch any check, so it doesn't directly weaken regression.
But as a sign-off gate document its entire job is to state DV/design maturity accurately, and one checklist row asserts something that is currently false (finding 1), and another materially understates what already exists (finding 2).
Both matter because this table is what a future reviewer, or the top-level "IP floor" gate in `stages.md`, will take at face value without re-deriving it from the tree.

## Blockers

1. `doc/proj/rstmgr.md` (ASSERT_KNOWN_ADDED row) - claims "cover every output" while depending on an unmerged PR.
Failure scenario: the row links to `hw/top_chip/ip_autogen/rstmgr/rtl/rstmgr.sv#L698-L704` and marks ASSERT_KNOWN_ADDED "Done."
Fetched PR #731's actual head and confirmed its own cited base commit is `b5973217f704923917e7761f73df7dfcb8d0c345` (the merge-base with `main`, exactly what "This sign-off is based on commit" points to).
At that commit, `rstmgr.sv` has `ASSERT_KNOWN` for `tl_o`, `alert_tx_o`, `pwr_o`, `resets_o`, `rst_en_o` (lines 698-703) but not for `sw_rst_req_o`, which is a declared output port (line 47).
The companion PR #730 ("[rstmgr] add missing output known assertion") is the one that adds `` `ASSERT_KNOWN(SwRstReqKnownO_A, sw_rst_req_o)` ``, and #730's commit is confirmed not an ancestor of #731's branch (still open, unmerged).
So as it stands, this D1 sign-off closes a gate declaring 100% output-known coverage on RTL that is missing one.
Fix: don't merge this with ASSERT_KNOWN_ADDED marked "Done" until #730 lands; either rebase #731 on top of #730 and re-cite the resulting commit hash, or mark the row explicitly as blocked/pending on #730 rather than Done.

## Major

2. `doc/proj/rstmgr.md` (Verification sign-offs, V1) - "Not yet started" materially understates the existing DV maturity.
Failure scenario: a future reader (or a DV lead scoping V1 work) takes this line at face value and assumes rstmgr verification has not begun.
In fact `hw/top_chip/ip_autogen/rstmgr/dv/` already contains a full CIP-based UVM environment (`rstmgr_env.sv`, `rstmgr_scoreboard.sv`, virtual sequencer, ~10 sequences including smoke, stress_all, sw_rst, leaf_rst_cnsty, shadow_attack, sec_cm_scan_intersig_mubi), SVA bind files, coverage exclusion configs, a populated `rstmgr_testplan.hjson` plus `rstmgr_sec_cm_testplan.hjson`, a DV README, and rstmgr is already wired into the aggregate `hw/top_chip/dv/mocha_sim_cfgs.hjson` nightly/weekly regression.
PR #730's own description reports `dvsim ... rstmgr_sim_cfg.hjson --tool xcelium -i rstmgr_smoke --reseed 3` passing 3/3.
Compare with the sibling docs `uart.md` and `xbar_peri.md`: once a block's DV reaches this level of maturity, both fill in the full V1 table with Done/Waived/N/A rows backed by evidence (test names, seed counts, dates, dashboard links) rather than leaving a bare one-line placeholder.
The template reserves that one-liner style for D2/D3, i.e. stages whose checklist isn't even defined yet, not for V1 whose checklist is fully defined in `stages.md`.
Fix: at minimum, note inline that a DV environment already exists (imported with the block) and its current regression/smoke status, even if the formal V1 sign-off PR is deliberately being done separately, so this document doesn't read as "nothing has started" when substantial evidence to the contrary is sitting in the same repo.

## Minor

3. D1 "based on commit" citation omits the "(nightly yyyy-mm-dd)" annotation that both `checklist_template.md` and the in-tree precedent (`xbar_peri.md`'s D1 section: `` commit `5d06b0e` (nightly 2026-06-25) ``) include.
4. PHYSICAL_MACROS_DEFINED_80 is marked "Done" on just "No memory macros or analogue components," with no concrete detail cited, whereas `uart.md`/`xbar_peri.md` cite specific parameters (FIFO depths) even for a similarly-inapplicable item, or use "N/A" (as `xbar_peri.md` does for CSR_DEFINED) when an item is genuinely not applicable rather than "Done."
5. IP_INSTANTIABLE's note ("It is instantiated in top chip system") only shows instantiation, not the item's actual definition per `stages.md` ("The IP compiles and elaborates without errors"); no build/elaboration evidence is cited.

## Questions

6. The PR shows `mergeable: CONFLICTING` against `main`.
Is a rebase already planned before this leaves draft, and will that rebase be used to also resolve finding 1 by picking up #730?
7. Several D1 rows appear to be inherited unchanged from OpenTitan's own D3 sign-off (spec, CSR, macros, func-implemented), while others are independently re-verified against Mocha's own instance (CLKRST_CONNECTED, IP_INSTANTIABLE, ASSERT_KNOWN_ADDED, LINT_SETUP all cite Mocha-local files).
That distinction seems intentional and correct, but it's implicit.
Should the doc say explicitly which rows are inherited vs. Mocha re-verified, so the next block's sign-off author copies the right pattern rather than guessing from this file alone?

## Not verified

- Did not run `dvsim`, lint, or any build myself; the smoke-test-passing and lint-clean claims are taken from the PR bodies of #731/#730 and cross-checked only via static file inspection (waiver file, `.core` files), not by executing the tools.
- Did not exhaustively review the ~10 existing rstmgr DV sequences or the testplan's individual testpoints for correctness; their existence/scope was used only as evidence for finding 2, not as a full DV review of that pre-existing environment.
- Did not verify the cited OpenTitan vendor hash (`bf4a2b24e41742151cfce9c4041e959a3ba76ca3`) matches Mocha's vendored tree beyond the specific assertion lines checked; did independently confirm the cited upstream PR (#24164, "[doc,rstmgr] Declare rstmgr at D3") is real and matches its description in the doc.
- Did not check whether the "at least three approvers" sign-off process in `stages.md` has otherwise been arranged; that's a process/staffing matter outside code review scope.
- No RTL, DV SystemVerilog, Python, or hjson files are touched by this PR, so sections 4-14 of the house checklist (UVM responsibility matrix, factory registration, SVA, simulation cost, coverage collateral) had nothing to apply to.
