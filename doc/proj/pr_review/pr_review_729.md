## Summary

PR adds `ASSERT_KNOWN` (X-propagation) checks on four `pwrmgr` output ports that had none: `fetch_en_o`, `strap_o`, `low_power_o`, `esc_rst_rx_o`.
Since `pwrmgr` is generated via ipgen from a vendored template, the change is applied in three places: the generated RTL (`hw/top_chip/ip_autogen/pwrmgr/rtl/pwrmgr.sv`), the vendored template (`hw/vendor/lowrisc_ip/ip_templates/pwrmgr/rtl/pwrmgr.sv.tpl`), and a new vendor patch (`hw/vendor/patches/lowrisc_ip/pwrmgr/0005_Add_Missing_Output_Assertions.patch`) that will replay the template edit on re-vendor.
Evidence given: `pwrmgr_smoke --reseed 3`, 3/3 pass.

Scope reviewed: `mocha/`, block (IP) level, RTL only (no DV/testplan files touched).
Not a milestone sign-off; reviewed as a focused SVA addition, since `pwrmgr` is in the ip_autogen category.

Read the whole `pwrmgr.sv` at the PR head commit (748 lines), the port list, the two FSM instantiations (`u_slow_fsm`, `u_fsm`) and the escalation receiver (`u_esc_rx`) that drive the four new signals, the `ASSERT_KNOWN`/`ASSERT` macro definitions in `prim_assert_standard_macros.svh`, the vendor patch mechanism (`util/vendor.py`, `hw/vendor/lowrisc_ip.vendor.hjson`), and the pwrmgr DV testlist and two seq files (`pwrmgr_esc_clk_rst_malfunc_vseq.sv`) relevant to the escalation clock domain.

Verification risk: this strengthens verification; it closes a real gap (confirmed below) and does not touch any existing check, coverage, or countermeasure logic.

Findings that turned out not to be problems, stated here so they aren't re-litigated: `fetch_en_o`, `strap_o`, `low_power_o` are all driven by `u_fsm` on `clk_i`/`rst_ni`, the same domain `ASSERT_KNOWN`'s default clock/reset resolve to in this file (no override present), so those three are correctly clocked with no CDC concern.
`esc_rst_rx_o` is driven by `u_esc_rx` on the separate `clk_esc`/`rst_esc_n` domain, and the new assertion still uses the file's default `clk_i`/`rst_ni` rather than an explicit override; but this is exactly the same pattern already used for every multi-clock output in this codebase (`pwrmgr`'s own pre-existing `AstKnownO_A` on the slow-clock `pwr_ast_o`, `rstmgr.sv`'s `ResetsKnownO_A` on `resets_o` which spans four clock domains, `alert_handler.sv`'s `EscPKnownO_A`/`EdnKnownO_A`, `clkmgr.sv`'s `ClocksKownO_A`), so it is established house convention, not a defect this PR introduces.

## Major

1. `hw/top_chip/ip_autogen/pwrmgr/rtl/pwrmgr.sv:712-715` (and the mirrored template lines) - the regression evidence given (`pwrmgr_smoke`, reseed 3) does not exercise the paths that actually stress the four newly-checked signals, so the new assertions have not been run through the corner cases they exist to protect.
`fetch_en_o`/`strap_o`/`low_power_o` are `pwrmgr_fsm` outputs that only move through their interesting states during low-power entry/exit and reset sequencing (tests `pwrmgr_aborted_low_power`, `pwrmgr_lowpower_wakeup_race`, `pwrmgr_reset`, none run).
`fetch_en_o` also carries a `SEC_CM: LC_CTRL.INTERSIG.MUBI` tag exercised by `pwrmgr_sec_cm_lc_ctrl_intersig_mubi` (not run).
`esc_rst_rx_o` sits in the separate `clk_esc_i`/`rst_esc_ni` domain, and the one test that deliberately manipulates that domain independently of the main reset (stopping `clk_esc_i` or asserting `rst_esc_ni` while the DUT is active and `rst_ni` stays high, `hw/top_chip/ip_autogen/pwrmgr/dv/env/seq_lib/pwrmgr_esc_clk_rst_malfunc_vseq.sv:29-41`) is `pwrmgr_esc_clk_rst_malfunc`, also not run.
Failure scenario: if any of these four checks misfires (or fails to fire when it should) specifically during escalation clock/reset skew, low-power sequencing, or LC/MUBI fault injection, the first place that shows up is someone else's unrelated nightly regression, not this PR's own CI evidence.
Fix: before merge, run `pwrmgr_esc_clk_rst_malfunc`, `pwrmgr_sec_cm_lc_ctrl_intersig_mubi`, and at least one low-power test (`pwrmgr_aborted_low_power` or `pwrmgr_lowpower_wakeup_race`), or the full `pwrmgr` regression, and report the pass/fail counts alongside the smoke result already in the PR description.

## Minor

2. `hw/vendor/patches/lowrisc_ip/pwrmgr/0005_Add_Missing_Output_Assertions.patch` - unlike the four existing patches in this directory (clock ratio, DV paths, reset register naming, reset index params), all of which encode genuinely Mocha-specific deviations from upstream, this fix is generic to OpenTitan's `pwrmgr` and would apply equally upstream.
Carrying it only as a local patch means it has to be kept in sync by hand indefinitely and could silently conflict with a differently-shaped upstream fix later.
Worth raising upstream in OpenTitan and letting Mocha pick it up on the next re-vendor, retiring the patch once it lands.
Not blocking, since Mocha's stated priority for ip_autogen blocks is sign-off formalities over upstream contribution.

## Questions

3. Companion PR #732 ("[proj] Power manager D1 sign-off", draft, "Depends on #729") - worth confirming before #732 leaves draft that its D1 checklist isn't assuming a fuller regression than what #729 currently provides (see finding 1) already passed with these assertions in place.

## Artefacts not updated

None expected.
This is a structural X-propagation check, not a new testpoint; no testplan, vPlan, sim_cfg testlist, or documentation entry needs to change for it.
Confirmed by cross-checking the full port list against the assertions block: every output port of `pwrmgr` (`tl_o`, `alert_tx_o`, `pwr_ast_o`, `pwr_rst_o`, `pwr_clk_o`, `pwr_otp_o`, `pwr_lc_o`, `fetch_en_o`, `strap_o`, `low_power_o`, `esc_rst_rx_o`, `intr_wakeup_o`) now has a corresponding `ASSERT_KNOWN`, so the PR's "missing output known assertions" claim is exhaustive, not partial.
No duplicate of an existing check was introduced.
The vendor patch is correctly registered via `patch_dir: "pwrmgr"` in `hw/vendor/lowrisc_ip.vendor.hjson` (glob-applied by `util/vendor.py` in sorted filename order), in the same raw `git diff -p1`-compatible format as the four existing patches, so no manifest edit was needed and none is missing.

## Not verified

- Simulation was not run directly; the `pwrmgr_smoke` 3/3 result is taken from the PR description as stated, not reproduced.
- Could not confirm by simulation whether `pwrmgr_esc_clk_rst_malfunc`, `pwrmgr_sec_cm_lc_ctrl_intersig_mubi`, or a low-power test would pass with these assertions in place (finding 1); the recommendation to run them is based on structural analysis of which sequences manipulate which clock/reset domains and FSM states, not on observed results.
- No RTL lint (`verible-verilog-lint`) output was provided or run; the project's lint gate in `CLAUDE.md` is currently commented out/unconfigured for this trial, so this isn't treated as a gate here.
- PR #732 was read only for its title/body/dependency declaration, not reviewed in full.
- No written functional specification for `pwrmgr` states "every output port must carry ASSERT_KNOWN"; the expectation is inferred from the file's own pre-existing convention and from sibling autogen IPs (`alert_handler`, `clkmgr`, `rstmgr`), not from a spec document.
