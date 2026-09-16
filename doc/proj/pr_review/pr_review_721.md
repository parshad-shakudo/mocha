This supersedes my prior approval of 2026-09-10T14:44:06Z.
The head_ref_force_push at 2026-09-11T09:45:21Z landed after that approval, and the current head commit (656be344) is materially different from what was reviewed; this is a fresh review of 656be344, not confirmation of the earlier state.

## Summary

The PR adds `ASSERT_KNOWN` coverage for two previously-unchecked GPIO outputs, `tl_o` and `sampled_straps_o`, closing issue #711.
It touches the vendored ipgen template (`gpio.sv.tpl`), the generated RTL copy (`gpio.sv`), and adds the corresponding vendor patch; that three-way consistency is done correctly and is the right pattern for an ip_autogen block.

However, the current head adds far more than the PR description states or than any sibling IP does.
The description says "tl_o follows the convention used by the other blocks, asserting on the d_valid and a_ready handshakes," but the diff adds 7 additional per-field `ASSERT_KNOWN_IF` checks (`d_opcode`, `d_param`, `d_size`, `d_source`, `d_sink`, `d_error`, `d_user`) that exist in no other IP in the tree and substantially duplicate an already-bound checker on the same port.
Line-count evidence (detailed below) indicates this extra content was not part of what marnovandermaas and I reviewed and approved; it was introduced by the force-push.

Scope reviewed: `mocha/` tree, `hw/vendor/lowrisc_ip/ip_templates/gpio/` and `hw/top_chip/ip_autogen/gpio/rtl/gpio.sv`.
This is RTL-embedded SVA (ip_autogen category), reviewed as a focused assertion change, not a milestone sign-off.
Not reviewed as a UVM/DV-environment change since none is touched.

Verification risk: the `d_valid`/`a_ready`/`sampled_straps_o` assertions genuinely close the gap issue #711 identified and match house convention; that part strengthens bug-catching.
The 7 extra per-field assertions are neutral to correctness (nothing is weakened or disabled) but add no incremental detection capability and cost real per-cycle simulation time across every seed of every regression that instantiates GPIO, for the life of the block.

## Blockers

None.

## Major

1. `hw/top_chip/ip_autogen/gpio/rtl/gpio.sv:250-256` (mirrored in `gpio.sv.tpl:429-435` and the vendor patch) - the 7 new `ASSERT_KNOWN_IF` checks on individual `tl_o.d_*` fields duplicate an already-bound checker and were not part of the reviewed/described scope.
Evidence: every other IP in the tree that has this exact pattern (`entropy_src`, `rv_timer`, `i2c`, `spi_host`, `kmac`, `pwrmgr`, `alert_handler`, `clkmgr`, `rstmgr`, `rv_plic`) uses exactly two bare assertions, `ASSERT_KNOWN(..., tl_o.d_valid)` and `ASSERT_KNOWN(..., tl_o.a_ready)`, matching this PR's own description.
None assert the individual D-channel fields this way; `rom_ctrl` is the only one that goes further, and it does so with a single combined `ASSERT_KNOWN_IF` over the whole struct, not seven separate calls.
More importantly, `gpio_bind.sv` already binds `tlul_assert` (`EndpointType("Device")`) directly onto this same `tl_i`/`tl_o` pair, and it is compiled into the block-level environment (`gpio_sim_cfg.hjson: sim_tops: ["gpio_bind", ...]`), i.e. into the exact `gpio_smoke` run cited as this PR's evidence.
`tlul_assert.sv` already contains: `` `ASSERT_KNOWN(aReadyKnown_A, d2h.a_ready)`` (duplicates `TlAReadyKnownO_A`), `` `ASSERT_KNOWN_IF(dKnown_A, {d2h.d_source, d2h.d_sink, d2h.d_error, d2h.d_user}, d2h.d_valid)`` (duplicates `TlDSourceKnownO_A`, `TlDSinkKnownO_A`, `TlDErrorKnownO_A`, `TlDUserKnownO_A`), and equality checks on `d_opcode`/`d_param`/`d_size` against the expected response (`respOpcode_A`, `legalDParam_A`, `respSzEqReqSz_A`) that are strictly stronger than a known-check and subsume it.
Worse: `prim_assert.sv`'s `ASSERT_KNOWN_IF` macro itself expands to two assertions, `` `ASSERT_KNOWN(__name``KnownEnable, __enable)`` plus the conditional check on the signal.
So each of these 7 new lines silently emits its own extra `ASSERT_KNOWN(tl_o.d_valid)` under the hood (`TlDOpcodeKnownO_AKnownEnable`, `TlDParamKnownO_AKnownEnable`, etc.), on top of the explicit `TlDValidKnownO_A` two lines above.
That is 8 separate assertions of "`tl_o.d_valid` is known" inside this one file, plus a 9th from the externally-bound `tlul_assert`, for a fact that needs checking once.
Failure scenario: not a false pass/fail, but wasted assertion evaluation on every clock edge of every seed in every regression (block and top level) that instantiates GPIO, for zero incremental ability to catch a real bug, while making the file harder to read against every sibling IP's established pattern.
Fix: drop the 7 `ASSERT_KNOWN_IF` lines and keep the 3 assertions the description and issue #711 actually call for (`TlDValidKnownO_A`, `TlAReadyKnownO_A`, `SampledStrapsKnownO_A`).
If per-field checking is genuinely wanted for a stated reason, fold it into one combined `ASSERT_KNOWN_IF` the way `tlul_assert.sv`'s own `dKnown_A` and `rom_ctrl.sv`'s `RomTlODDataKnown_A` do, rather than one call per field.

2. `doc/proj/gpio.md` (companion PR #712, also force-pushed and under re-review) cites `hw/top_chip/ip_autogen/gpio/rtl/gpio.sv#L242-L249` as evidence that "Output assertions ... cover every output" for the ASSERT_KNOWN_ADDED D1 checklist item.
The 5 pre-existing assertions occupy lines 242-246.
`L242-L249` (8 lines) matches exactly a 3-assertion addition (`TlDValidKnownO_A`, `TlAReadyKnownO_A`, `SampledStrapsKnownO_A` at lines 247-249), i.e. the scope the description and issue #711 describe, and (by this arithmetic) what was approved before the force-push.
In the current head, those same 3 lines are still at 247-249, but `SampledStrapsKnownO_A` has been pushed down to line 257 by the 7 inserted lines, and the comment now stops at "`// d_data intentionally omitted.`" without ever reaching the `sampled_straps_o` assertion.
The pre-force-push blob (86066a1e) cannot be fetched to confirm this directly since GitHub has GC'd it, so this reconstruction is inferential (from line arithmetic, the PR description, and the linked issue), not a literal diff, but the numbers line up exactly and this is flagged with that caveat.
If PR #721 merges as-is, PR #712's line-anchor citation becomes wrong: a reviewer following that link sees an incomplete assertion list and misses the very `sampled_straps_o` assertion the checklist item claims as evidence.
Fix: whichever of #721/#712 merges second must update the `#L242-L249` anchor to match wherever the assertions actually land, ideally as a commit-pinned permalink rather than a bare relative line-range link, so future edits to `gpio.sv` don't silently invalidate the citation again.

## Minor

3. `gpio.sv:249` / `gpio.sv.tpl` / the vendor patch - `// d_data intentionally omitted.` carries a trailing period; house convention for a single-sentence code comment is no trailing period.

## Questions

4. Was the `gpio_smoke --reseed 3` run (and its "3/3 pass" claim, repeated unchanged in both the PR description and the commit message) taken against the current 11-line head, or only against the smaller, originally-approved diff?
The commit's authored/committed dates span the force-push and the wording wasn't updated to reflect the larger change, so it's not clear the 7 additional per-field checks were exercised at all before being pushed, as opposed to just the 3 that were reviewed.
5. Given the touched file (`hw/top_chip/ip_autogen/gpio/rtl/gpio.sv`) is the exact copy instantiated in `top_chip_system`, was any wider run (top-level chip regression, or the `gpio_csr_assert_fpv` FPV target also bound in `gpio_bind.sv`) done, or is block-level `gpio_smoke` considered sufficient given these are plain in-module macros rather than bound checks?
Risk here looks low since the assertions are level-agnostic and the block-level run already compiles them, but it wasn't stated either way.

## Artefacts not updated

`doc/proj/gpio.md` in companion PR #712: the ASSERT_KNOWN_ADDED line-range citation is stale against this PR's current head (see Major #2).

## Not verified

- Simulation was not run; the "3/3 pass" claim is taken at face value except for the timing question raised in #4.
- The exact pre-force-push content of `gpio.sv` is reconstructed from line-count arithmetic and cross-referencing PR #712, issue #711, and sibling-IP convention, not from a direct diff; GitHub does not expose the old blob (86066a1e) once force-pushed over and it is not in the local clone's reflog.
- Surveyed 10 sibling IPs for the `tl_o` assertion convention via grep; this is broad but not an exhaustive audit of every IP in the tree.
- `racl_error_o`'s other sub-fields (only `.valid` has an `ASSERT_KNOWN`) are pre-existing and out of scope for this PR, not re-checked here.
- No FPV proof output was touched by this diff, so the confidentiality rule on failing proofs in `*/fpv/` does not apply here.
- PR #712 itself (the companion D1 sign-off PR) was not otherwise reviewed beyond the specific citation cross-check in Major #2.
