## Summary

This PR adds `doc/proj/rv_timer.md`, a D1 (design) sign-off checklist for the Timer block (`rv_timer`, vendored from OpenTitan), and updates `doc/proj/stages.md` to move Timer's design stage from D0 to D1.
The verification stage stays at V0, unchanged.
This is a documentation-only change: no RTL, DV/UVM code, testplan or vPlan files are touched.

Scope reviewed: Mocha tree.
Confirmed `hw/vendor/lowrisc_ip/dv/sv/` is untouched by this diff, so section 0.1's vendored-library concern does not apply.
This is not block-level or top-level DV code in the usual sense; it is a project sign-off/status artefact, so its factual claims were verified directly against the vendored RTL, `.core` files, vendor patches, and the upstream OpenTitan source rather than against a testbench checklist.

Verification risk: neutral to positive.
The PR correctly treats `rv_timer` as a pre-verified OpenTitan vendor IP: it anchors the sign-off to OpenTitan's own D1 checklist (OpenTitan PR #652) rather than re-deriving or duplicating verification, and it does not touch or claim anything about the verification stage (V0 is left as-is, appropriately, since this PR does not add or run any DV).
Every technical claim in the checklist that was checked against the actual sources held up:
- The vendored `rv_timer.sv` is byte-identical to OpenTitan at the cited commit `bf4a2b24e41742151cfce9c4041e959a3ba76ca3`.
- Both vendor patches (`0001_fix_paths.patch`, `0002_default_tool.patch`) touch only `dv/rv_timer_sim_cfg.hjson` (DV import paths and default simulator tool); no RTL patch exists.
- All submodules instantiated in `rv_timer.sv` and `rv_timer_reg_top.sv` that have `clk_i`/`rst_ni` ports are wired to the block's own clock and reset; `prim_onehot_enc`, `prim_subreg_ext`, `tlul_cmd_intg_chk` are indeed combinational (no clock/reset ports).
- All four output ports (`tl_o`, `alert_tx_o`, `racl_error_o`, `intr_timer_expired_hart0_timer0_o`) have `ASSERT_KNOWN`/`ASSERT_KNOWN_IF` coverage at `rv_timer.sv:173-177`, matching the linked line range.
- `rv_timer` is instantiated in `hw/top_chip/rtl/top_chip_system.sv:892` and is a dependency of `hw/top_chip/top_chip_system.core`, which has its own `lint:` target, supporting the "in the top" part of the LINT_SETUP claim.
- The block's Verilator waiver file (`lint/rv_timer.vlt`) is empty, consistent with the "no warnings" claim; a separate AscentLint waiver exists but that tool isn't part of Mocha's current lint flow, so it doesn't contradict the claim.
- The "based on commit `b597321`" reference is literally the PR branch's parent commit on `main`, a sensible and legitimate way to timestamp the sign-off.

No Blockers or Majors found.
The two Minor points below are documentation-precision items, not technical defects.

## Blockers

None.

## Major

None.

## Minor

1. `doc/proj/rv_timer.md:15` - The D1 sign-off's "based on commit `b597321`" line omits the "(nightly yyyy-mm-dd)" annotation that `checklist_template.md` calls for and that the sibling `xbar_peri.md` D1 entry includes ("based on commit `5d06b0e` (nightly 2026-06-25)").
Add the date so a future reader can correlate this sign-off to a point in time without cross-referencing commit history.
2. `doc/proj/rv_timer.md:24` - The CLKRST_CONNECTED note says the shared `prim_*`/`tlul_*` submodules "are covered by their own OpenTitan sign-offs and are not walked here," but doesn't state that the clock/reset connections into those instances (in `rv_timer_reg_top.sv`: `prim_subreg`, `prim_flop`, `prim_reg_we_check`, `tlul_adapter_reg`) were confirmed wired at the instantiation site, as distinct from their internal implementation being out of scope.
They are correctly wired, but the doc's phrasing leaves that ambiguous to a future reader working from the doc alone.
Suggest one clause clarifying that the connections themselves were checked even though the primitives' internal design was not re-reviewed.

## Questions

3. `doc/proj/rv_timer.md:15` - The link text calls OpenTitan PR #652 the "OpenTitan D1 sign-off," but the PR's own title ("Timer signoff") and body ("Created a commit on top of #615 for RV_TIMER checklist") don't disambiguate D-stage from V-stage.
Worth a quick confirmation that #652 specifically represents OpenTitan's D1 (design) checklist rather than a combined or V-stage-only update, since OpenTitan's checklist docs sometimes bundle both.
4. Per `stages.md`'s own sign-off procedure, advancing a stage "must be approved by at least three people, one of whom should ideally be someone who has not been involved in the design and verification of the block."
Worth confirming two more reviewers (beyond this one) are lined up before merge, since that's a repo-level gate rather than something this review alone can satisfy.

## Artefacts not updated

None.
This PR does not claim any verification-stage progress, so no testplan, vPlan, or DV collateral is implicated.

## Not verified

- Did not run Verilator, dvsim, or fusesoc; the "lints clean with no warnings" claim was corroborated indirectly (empty `rv_timer.vlt` waiver file, `rv_timer` present in both the block-level and top-level lint fileset dependencies) rather than by reproducing a lint run.
- Did not read the full diff of OpenTitan PR #652; only confirmed via the GitHub API that it exists, is merged, and is titled "[rv_timer] Timer signoff" (see Question 3).
- Did not independently confirm the repo's three-reviewer sign-off procedure is otherwise being satisfied (see Question 4); that is a process matter outside this review's diff.
