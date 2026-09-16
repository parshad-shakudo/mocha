## Summary

PR #732 adds `doc/proj/pwrmgr.md`, a D1 (design) sign-off checklist for the Power manager, and moves the block from D0 to D1 in `doc/proj/stages.md`.
It contains no RTL, DV, or testplan changes; it is pure project-governance documentation.
Per the ip_autogen category context, pwrmgr's DV environment was already imported from OpenTitan, so this PR is correctly scoped to design-only sign-off formalities and correctly leaves V1 verification sign-off untouched.

Scope reviewed: `mocha/doc/proj/`, a project-governance document, not SV/UVM code, so sections 4-13 of the checklist mostly do not apply.
I applied section 0.1 (vendored-library boundary, not touched here), section 1 (read whole files at the PR head commit, verify every claim rather than trust it), and section 14.1's spirit (reviewing a plan/checklist as a plan: traceability of every claim to something real).
Every factual claim in the new checklist was checked against the actual RTL, `.core` files, and lint waivers at the PR's head commit (`3581dcc8`), and against git history for the two referenced commit hashes.

Verification risk: this PR does not itself change any testbench, but it is a verification-adjacent record, and one row of it currently overstates the state of X/unknown-value checking on real chip outputs.
If trusted as written, that gap in "known" coverage on the power-up/low-power-relevant outputs would not be re-checked at V1, where "X / unknown checks on DUT outputs added" is an explicit gate.

## Blockers

1. `doc/proj/pwrmgr.md` (ASSERT_KNOWN_ADDED row) - the row is marked "Done" and states "Output assertions are here and cover every output," but this is false at the commit the sign-off itself cites.
Failure scenario: the doc's own "based on commit `b597321`" links to `b5973217f704923917e7761f73df7dfcb8d0c345`.
Confirmed via `git merge-base --is-ancestor` (full, non-shallow history, 677 commits reachable from `main`) that this commit is the fork point shared by both this PR and the still-open, unmerged PR #729 ("depends on #729" per the PR body); #729 is the change that actually adds `ASSERT_KNOWN` for `fetch_en_o`, `strap_o`, `low_power_o` and `esc_rst_rx_o`.
Neither #729's commit nor this PR's base commit is in `main`.
At the cited commit, and at this PR's own branch tip, `pwrmgr.sv` has `ASSERT_KNOWN` on only 8 of the block's 12 outputs (`tl_o` via `d_valid`/`a_ready`, `alert_tx_o`, `pwr_ast_o`, `pwr_rst_o`, `pwr_clk_o`, `pwr_otp_o`, `pwr_lc_o`, `intr_wakeup_o`); `fetch_en_o`, `strap_o`, `low_power_o` and `esc_rst_rx_o` have none.
The `pwrmgr.sv#L703-L715` line-anchor in the note is in fact written for the post-#729 state (13 assertion lines, matching 703-715 once #729's 4 lines land after line 711), not for the commit currently being certified, which only has lines 703-711.
If this document is approved or merged before #729 lands, the D1 record permanently asserts full known-value coverage that does not exist, on outputs that include the two most relevant to the project's known power-up/low-power sequencing fragility (`low_power_o`, `esc_rst_rx_o`).
Fix: do not mark this row Done, and do not take this PR out of draft, until #729 is merged.
Then rebase onto the merged commit, update the `d1-commit` hash (and the short form in the prose) to the post-merge commit, and re-check that `pwrmgr.sv#L703-L715` still spans exactly the assertion block at that commit before re-affirming "Done."

## Major

None beyond the item above.

## Minor

2. `doc/proj/pwrmgr.md` (LINT_SETUP row) - "The block lints clean with no warnings in its own RTL" omits a real, wired-in waiver: `hw/top_chip/ip_autogen/pwrmgr/lint/pwrmgr_pkg.vlt` waives a Verilator `SYMRSVDWORD` warning in `pwrmgr_reg_pkg.sv` (a register field named `abort` clashing with a C++ reserved word), and this waiver file is referenced by `pwrmgr_pkg.core`'s `files_verilator_waiver` fileset, so it is part of the same block's lint flow.
`uart.md`'s precedent for a real waiver is to name it explicitly ("Two lint warnings are waived as they are stylistic") rather than claim zero warnings.
Reword to name the waived warning, or narrow the claim explicitly to `pwrmgr.sv`/`pwrmgr.vlt` if that narrower scope is what's intended.
3. `doc/proj/pwrmgr.md` (D1 intro) - "This sign-off is based on commit `b597321`" omits the "(nightly yyyy-mm-dd)" qualifier that both `checklist_template.md` and the merged `xbar_peri.md` include for this exact sentence.
Minor traceability gap versus established convention; worth adding once the commit reference is corrected per item 1.

## Questions

4. `doc/proj/pwrmgr.md` (V1 section) - V1 is recorded as a one-line "Not yet started," but the pwrmgr DV environment already looks substantially built (`pwrmgr_env.sv`, a scoreboard, roughly 15 sequences including low-power/wakeup/reset vseqs, SVA binds, a coverage model), consistent with pwrmgr's ip_autogen category where DV was already imported and "only Mocha-specific V1 sign-off formalities" should remain.
The template's pattern for a not-yet-reached stage whose checklist already exists (as V1's does, fully spelled out in `stages.md`) is a fully populated table with "Not Started" per row, not a collapsed placeholder sentence (that collapsed form is otherwise only used here for D2/D3/V2/V3, whose checklists are themselves undefined).
Is a follow-up V1 sign-off PR already planned, and would it be worth reflecting the real per-item state now rather than a blanket "Not yet started"?
Not a blocker on this D1-scoped PR.
5. `doc/proj/pwrmgr.md` (CLKRST_CONNECTED row) - the "modules containing submodules checked" list names `pwrmgr.sv`, `pwrmgr_fsm.sv`, `pwrmgr_slow_fsm.sv`, `pwrmgr_cdc.sv` and `pwrmgr_reg_top.sv`, but not `pwrmgr_wake_info.sv`, which is instantiated directly inside `pwrmgr.sv` (`i_wake_info` at line 666).
Is this omitted because its connection is already covered while walking `pwrmgr.sv` itself, or was it simply missed?
Could not resolve this by reading alone.

## Not verified

- Did not independently verify, in the OpenTitan repository's own commit graph, that the vendored template revision `bf4a2b2` postdates OpenTitan PR #24191 (confirmed merged, title "Declare pwrmgr at D3," 2024-08-06) as its ancestor; the dates make it plausible but this was not walked in OpenTitan's own graph.
- Did not recursively walk every `prim_*`/`tlul_*` submodule inside `pwrmgr_fsm.sv`, `pwrmgr_slow_fsm.sv`, `pwrmgr_cdc.sv` and `pwrmgr_reg_top.sv` for clock/reset connectivity; spot-checked the top-level instantiation list in `pwrmgr.sv` and the port map at `top_chip_system.sv` only.
- No simulation, lint, or regression evidence exists to check since this PR contains no RTL/DV changes; this is expected and correct for a D1-only, design-stage PR.
- Did not review `pwrmgr_sec_cm_testplan.hjson` or `pwrmgr_testplan.hjson` contents in depth, since neither is touched by this PR and V1 is explicitly out of scope here.
- The local `/scratch/mvelay/mocha` working tree has pre-existing uncommitted changes unrelated to this PR; left untouched as instructed, and confirmed irrelevant to this review.
