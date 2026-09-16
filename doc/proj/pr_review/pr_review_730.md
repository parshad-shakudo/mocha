## Summary

PR #730 adds a single `ASSERT_KNOWN` on `sw_rst_req_o`, the one rstmgr output port in `hw/top_chip/ip_autogen/rstmgr/rtl/rstmgr.sv` that lacked a known-value check.
Because rstmgr is ipgen-generated, the author correctly made the same one-line edit in three places: the generated RTL, the vendored template (`hw/vendor/lowrisc_ip/ip_templates/rstmgr/rtl/rstmgr.sv.tpl`), and a new numbered vendor patch (`0004_Add_Missing_Output_Assertions.patch`) that keeps the delta reproducible across re-vendoring.

Scope reviewed: `mocha` tree, `ip_autogen` category (rstmgr), block-level RTL (no DV environment, testplan, or hjson changes in this diff).
This is a pure RTL-embedded SVA addition using the existing `prim_assert.sv` `ASSERT_KNOWN` macro, not a DV bind file.

Verification risk: strengthens.
`sw_rst_req_o` feeds the power manager's reset-request logic; previously an X on that signal during normal operation would propagate silently with no assertion to catch it.
This closes that gap without touching or weakening any existing check.

Read the whole file (not just the diff hunk): the module's full port list, the `assign sw_rst_req_o = prim_mubi_pkg::mubi4_t'(reg2hw.reset_req.q)` driver, the `u_reg` instantiation, the full assertions block, and the `ASSERT_KNOWN`/`ASSERT` macro definitions in `prim_assert.sv` and `prim_assert_standard_macros.svh`.
Specifically verified:
- Correctly bound, not duplicated: `sw_rst_req_o` is a standalone output port not covered by any of the six pre-existing `ASSERT_KNOWN` lines (`tl_o.d_valid`, `tl_o.a_ready`, `alert_tx_o`, `pwr_o`, `resets_o`, `rst_en_o`). With this line added, every output port of the module now has a known-value check; the PR's "add missing" claim is literally accurate, not an overstatement.
- Correct clock/reset domain: the macro expands with the file-wide defaults `clk_i` / `!rst_ni` (`disable iff ((__rst) !== '0)`), and `u_reg` (the source of `reg2hw.reset_req.q`) is instantiated with `.clk_i`/`.rst_ni` tied directly to the module's own primary clock and reset, so there's no cross-domain mismatch between the new assertion and the signal it checks.
- Reachable, not vacuous: `ASSERT_KNOWN` has no antecedent, so it evaluates every cycle once out of reset; it isn't gated behind a condition that could leave it untriggered. The rstmgr smoke testplan (which the author's `dvsim ... rstmgr_smoke --reseed 3` run, 3/3 pass, exercises) explicitly drives "Configure a software request for peripheral reset," so the signal is toggled away from its reset value during the run that already passes.
- Style match: naming (`SwRstReqKnownO_A`), indentation, and even column alignment (`SwRstReqKnownO_A` and `sw_rst_req_o` are each exactly as long as the strings on the `TlDValidKnownO_A`/`tl_o.d_valid` line they align with) match the surrounding lines exactly.
- Vendoring mechanics sound: `hw/vendor/lowrisc_ip.vendor.hjson` points at `patch_dir: "rstmgr"`, which already held `0001`-`0003`; `0004` follows the same bare `diff --git` format (no `format-patch` headers, matching precedent) and its embedded blob hashes (`ead332ab`/`3768a457`) are exact prefixes of the real commit's hashes (`ead332abb`/`3768a4578`), confirming patch and actual diff are byte-identical. This is the correct workflow, not an in-tree edit to a vendored DV library (`hw/vendor/lowrisc_ip/dv/sv/` is untouched by this PR).
- No DV-side duplication: checked `rstmgr_sw_rst_sva_if.sv` (the DV-bound SVA interface with "sw_rst" in its name); it checks timing of the per-leaf `ctrl_ns`/`rst_ens`/`rst_ns` reset-enable signals, an entirely different signal set from `sw_rst_req_o`. No overlap.
- CI on the PR is fully green, including `lint-check`.

## Blockers

None.

## Major

None.

## Minor

None identified; this is about as clean a single-line SVA addition as this checklist sees.

## Questions

1. The Mocha tracker has a running sweep of near-identically-titled issues for this exact class of fix: #711 `[gpio] Add missing ASSERT_KNOWN assertions for output signals` (open), #713 `[entropy_src] ...` (open), #707 `[kmac] ...` (closed), #708 `[i2c] ...` (closed).
But no corresponding `[rstmgr] ...` issue exists, and this PR's body doesn't close or reference one.
Was that intentional, or should one be filed for traceability consistency with the sibling sweep?
2. Since this fix looks generic (unlike patches 0001-0003, which encode Mocha's custom reset-domain topology), is it worth upstreaming to OpenTitan's `rstmgr` `ip_template` directly, so the local patch can eventually be dropped and other OT-template consumers get the same fix?
Not a blocker either way, just worth asking before the patch queue grows further.

## Artefacts not updated

No testplan/hjson update is needed here; none of the imported generic testplans (`csr_testplan`, `alert_test_testplan`, etc.) key off individual `ASSERT_KNOWN` lines, and `rstmgr_testplan.hjson` has no per-signal known-assertion testpoint convention to update.

One dependency worth flagging explicitly: the companion PR #731 (`[proj] Reset manager D1 sign-off`, currently draft, body already states "Depends on #730") marks its `ASSERT_KNOWN_ADDED` sign-off row as "Done," linking to `hw/top_chip/ip_autogen/rstmgr/rtl/rstmgr.sv#L698-L704` and claiming the output assertions "cover every output."
Confirmed line 704 in that range is exactly the new `SwRstReqKnownO_A` line added by this PR, so that sign-off claim is correct only once #730 merges, and is currently false against `main`.
Merge order (#730 before #731 signs off) needs to be preserved; this is already acknowledged in #731's own body, so this is confirmation rather than a new issue.

## Not verified

- Did not run `hw/vendor/lowrisc_ip/util/ipgen.py` to regenerate `rstmgr.sv` from the patched template and diff its output byte-for-byte against the PR's hand-edited generated file. Confirmed the two are textually consistent with each other (identical added line, matching blob-hash prefixes between the actual commit diff and the content encoded in the `0004` patch), but did not independently execute the generator.
- Did not run the DV regression. Relying on the author's stated `dvsim hw/top_chip/ip_autogen/rstmgr/dv/rstmgr_sim_cfg.hjson --tool xcelium -i rstmgr_smoke --reseed 3` result (3/3 pass) and the green `lint-check`, `verilator-test`, `verilator-debug-test`, and `fpga-test` CI checks on the PR.
- No waveform-level inspection to directly witness the new property evaluating against a non-default value of `sw_rst_req_o`; reachability is inferred from the smoke testplan's stated stimulus and from `ASSERT_KNOWN`'s unconditional per-cycle evaluation, not from a log or coverage artifact.
