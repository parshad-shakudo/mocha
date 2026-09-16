## Summary

PR #727 adds `doc/proj/rom_ctrl.md`, a D1 (Design stage) sign-off checklist for ROM control, and moves its row in `doc/proj/stages.md` from D0 to D1.
It is a documentation-only change: no RTL, DV/UVM, SVA, or hjson testplan files are touched (confirmed via `gh pr view --json files`, which lists exactly these two files).

Note on scope: this PR is a Design (D1) sign-off, not a Verification (V1) one; per `stages.md`, ROM control's Verification stage stays at V0 after this PR.
Mocha's D1 checklist (SPEC_COMPLETED, CSR_DEFINED, CLKRST_CONNECTED, IP_TOP, IP_INSTANTIABLE, PHYSICAL_MACROS_DEFINED_80, FUNC_IMPLEMENTED, ASSERT_KNOWN_ADDED, LINT_SETUP) is a design-readiness checklist, not a DV one, so sections 3-14 of the house DV review methodology (reachability, factory, reusability, SVA, coverage, simulation cost) largely do not apply here; there is no testbench code in this diff to apply them to.
Because rom_ctrl is a security-sensitive block (ROM digest/integrity checking, boot flow), any change touching it, including its sign-off record, is flagged for the note that this requires additional security review per the lowRISC AI Adoption Guidelines; not a blocker, since nothing here is RTL or countermeasure logic.

Verification risk: neutral.
This PR changes no check, test, or RTL; it only updates a documentation record.
The risk that matters here is the accuracy of that record, since it is the audit trail for a security-critical block's design maturity.

Read both new/changed files in full at the PR head commit, and cross-checked every factual claim in the new checklist (module list, line references, parameter values, patch contents, external links) against the actual vendored RTL, core files, lint waivers, and the linked upstream commit/PR.
Everything checked out except the two items below.

## Blockers

None.

## Major

1. `doc/proj/rom_ctrl.md:24` - CLKRST_CONNECTED evidence is incomplete: the enumerated module walk omits a real clocked submodule.
Failure scenario: the row lists "modules containing submodules checked: `rom_ctrl.sv`, `rom_ctrl_fsm.sv`, `rom_ctrl_compare.sv`, `rom_ctrl_mux.sv`, `rom_ctrl_scrambled_rom.sv`, `rom_ctrl_regs_reg_top.sv` and `rom_ctrl_rom_reg_top.sv`" plus a list of modules "confirmed purely combinational" (`prim_buf`, `prim_sec_anchor_buf`, `prim_subreg_ext`, `prim_subst_perm`, `tlul_cmd_intg_chk`, `tlul_rsp_intg_gen`), with everything else covered by "the shared `prim_*` and `tlul_*` submodules ... covered by their own OpenTitan sign-offs."
But `hw/vendor/lowrisc_ip/ip/rom_ctrl/rtl/rom_ctrl_counter.sv` is a project-local (`rom_ctrl_*`) module with its own `clk_i`/`rst_ni` ports, instantiated inside `rom_ctrl_fsm.sv` (`rom_ctrl_counter #(...)`, line 113).
It's neither in the "checked" list, nor the "purely combinational" list, nor covered by the `prim_*`/`tlul_*` blanket exemption.
A future reader relying on this checklist as the complete clock/reset audit trail for a security-sensitive, integrity-checking block would reasonably believe every submodule was walked, when one clocked module was missed entirely.
Per the review process, a document that would mislead a future reader about what was actually checked is a Major even though the checklist item itself is probably still true in substance.
Fix: add `rom_ctrl_counter.sv` to the enumerated list (its clk/rst do appear correctly connected from the port list), or state explicitly why it's excluded if there is a reason.

## Minor

2. `doc/proj/rom_ctrl.md:7` - the vendor-patch summary undercounts what the patches touch.
It states "the vendor patches only adjust testplan and simulation config paths, a DV core file and the DV scrambler model; no RTL is modified," but `0001_Path_And_Tool_Fixes.patch` also modifies `hw/vendor/lowrisc_ip/util/scramble_image.py` (a `sys.path` fix), which is none of the four named categories.
The bottom-line "no RTL modified" claim is still correct, but the enumeration is incomplete.
Reword to also cover the path fix in the utility script.

## Questions

3. `hw/top_chip/rtl/top_chip_system.sv` (not touched by this PR, pre-existing): `rom_ctrl`'s `alert_tx_o` is left unconnected (`.alert_tx_o ( )`) and `alert_rx_i` is tied to `prim_alert_pkg::ALERT_RX_DEFAULT`.
The vendored RTL raises fatal alerts on integrity/fault-injection mismatches (`CompareFsmAlert_A`, `CheckerFsmAlert_A`, `CompareAddrCtrCheck_A`), and `doc/proj/stages.md`'s module table has no "Alert handler" row at all, so it's unclear whether Mocha currently has anywhere for this alert to land.
This is out of scope for a doc-only PR and predates it, but given rom_ctrl's security role, is this gap already tracked, and should it be called out before any future integration/verification sign-off for rom_ctrl?
Flagging per the standing policy that anything touching rom_ctrl's integrity/countermeasure path warrants security-team visibility.
4. `stages.md`'s sign-off procedure requires at least three approvals, ideally including someone not involved in rom_ctrl's own design/verification, before the stage-table change takes effect.
This review is a first pass; worth confirming the other two approvals (and their independence) are tracked separately from this comment thread.

## Artefacts not updated

None found to be missing.
This PR's deliverable is the checklist document itself, and the corresponding `stages.md` table row and cross-reference link (`[ROM control]: rom_ctrl.md`, inserted in correct alphabetical order alongside `[TileLink crossbar]` and `[UART]`) were both updated consistently.

## Not verified

- No SystemVerilog/DV/RTL code is part of this diff, so the UVM responsibility matrix, factory-registration, reusability, SVA, coverage-placement, and simulation-cost checklists had nothing to apply to.
- `gh pr checks 727` reports no CI checks configured on this branch, so there is no automated markdown-link or lint signal; every link and reference in the new file (`README.md`, `registers.md`, the `top_chip_system.vlt` waivers, the `rom_ctrl.sv` assertion line range, the `bf4a2b2` OpenTitan commit against `hw/vendor/lowrisc_ip.lock.hjson`, and OpenTitan PR #7114) was resolved manually instead, and all matched.
- Did not check reviewer/approval history against the "three approvals, one independent" sign-off procedure in `stages.md`; that's a merge-gating step outside this diff.
- rom_ctrl's own upstream OpenTitan verification status and any FPV proof output were not opened; not needed here since this PR only advances the Design stage and the block's Verification stage remains V0, untouched by this diff.
- Linked issue #487 ("D1 sign-off: ROM control") was read in full; it contains only a pointer to the D1 checklist definition, no embargoed or CVE-adjacent material.
