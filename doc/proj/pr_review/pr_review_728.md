## Summary

PR #728 adds one line, `` `ASSERT_KNOWN(AlertKnownO_A, alert_tx_o)` ``, to `rv_plic`'s RTL, in both the generated file and its vendored template, plus the matching vendor patch.
It closes a genuine gap: `alert_tx_o` was the only top-level output of `rv_plic.sv` without a KNOWN check, and every sibling IP in the tree (clkmgr, pwrmgr, gpio, rstmgr, i2c, lc_ctrl, rom_ctrl, spi_host, spi_device, rv_timer, uart, entropy_src, kmac) already carries the equivalent assertion at its own module boundary.

Scope reviewed: `mocha/` tree, RTL-only (no UVM/DV env touched), covering `hw/top_chip/ip_autogen/rv_plic/rtl/rv_plic.sv`, its vendored source `hw/vendor/lowrisc_ip/ip_templates/rv_plic/rtl/rv_plic.sv.tpl`, and the new `hw/vendor/patches/lowrisc_ip/rv_plic/0002_Add_Missing_Output_Assertion.patch`.
`rv_plic` is in Mocha's ip_autogen category, so this is reviewed as a narrow SVA completeness fix, not a milestone sign-off.

Verification risk: this strengthens output-completeness checking and does so correctly (macro form, clocking, reset guard, naming, and file placement all match the established convention exactly).
The one open question is that no evidence is offered, and none of the CI jobs that ran can supply it, that the assertion has ever actually been elaborated and exercised in a live simulation.

## Blockers

None.

## Major

None.

## Minor

1. `hw/vendor/patches/lowrisc_ip/rv_plic/0002_Add_Missing_Output_Assertion.patch` - filename casing is inconsistent with the existing patch in the same directory.
`0001_context_interrupt_enable_stride.patch` uses lowercase snake_case; the new file uses TitleCase_With_Underscores.
Cosmetic only, other IPs' patch directories are split between both conventions, but within one IP's own directory it should be consistent.
Fix: rename to `0002_add_missing_output_assertion.patch` to match its own directory's precedent (optional, not worth a resubmission on its own).

## Questions

2. No CI job in this PR's run can actually exercise the new assertion.
`ASSERT_KNOWN` expands to a no-op under `` `ifdef VERILATOR` `` (`hw/vendor/lowrisc_ip/ip/prim/rtl/prim_assert_dummy_macros.svh:16`), and it is wrapped in `` `ifndef FPV_ON` `` even in the standard macro form (`hw/vendor/lowrisc_ip/ip/prim/rtl/prim_assert_standard_macros.svh:89-92`), so it is compiled out of both the Verilator jobs and any JasperGold FPV proof for `rv_plic`.
The PR's passing checks (`fpga-build`, `fpga-cache-check`, `fpga-test`, `lint-check`, `verilator-debug-test`, `verilator-test`) therefore give no signal on this line at all; the only place it is live is a non-Verilator, non-FPV dynamic simulation (an Xcelium `dvsim`/`sim_uvm` run at `top_chip` level, since `rv_plic` has no block-level UVM env).
Has that been run, even informally, to confirm the assertion elaborates and doesn't fire spuriously (e.g. on an X-propagation quirk during reset or on the `AlertAsyncOn`/`AlertSkewCycles` async path)?
This matters here specifically because the companion PR #735 (D1 sign-off, draft, "Depends on #728") cites this exact addition as evidence for its ASSERT_KNOWN_ADDED: Done checklist row, linking directly to `rv_plic.sv#L277-L283`.
The claim's content is accurate (it does now cover every output), but "added" and "verified" are different claims, and D1's own table correctly defers verification to V1 ("Not yet started"), so this is a question for the author/reviewer to close consciously rather than a defect in this PR.

## Artefacts not updated

None required by this PR itself.
For completeness: `hw/top_chip/ip_autogen/rv_plic/data/rv_plic_fpv_testplan.hjson` and `hw/top_chip/ip_autogen/rv_plic/fpv/rv_plic_expected_failure.hjson` need no changes, since none of the file's existing `KnownO_A` assertions are tracked as individual testplan entries or FPV waivers either, so this one is consistently excluded from both by the same precedent.
Note for the record only (not this PR's file): PR #735's `doc/proj/rv_plic.md` anchors its ASSERT_KNOWN_ADDED evidence link to a hardcoded line range (`rv_plic.sv#L277-L283`) in the file this PR edits; that link will silently drift the next time anything above it in the file changes, which is a #735 documentation concern, not a #728 one.

## Not verified

- No simulation was run for this review. Whether an Xcelium/`dvsim` top-level regression has actually exercised this new assertion is unconfirmed (see Question 2); this rests on static analysis of the macro definitions and cross-IP precedent, not on a live run.
- JasperGold FPV proof status for `rv_plic` was not checked beyond confirming, from the macro definitions, that `ASSERT_KNOWN` is excluded from FPV entirely (`` `ifndef FPV_ON` ``); no proof log or CI job for it exists in this PR's run.
- Did not verify whether any `top_chip`-level (chip) testplan node separately claims coverage of "all `rv_plic` outputs known"; based on the block-level precedent (no such tracking for the five pre-existing `KnownO_A` assertions) this was not chased further.
- The dvt_mcp tool server failed to connect in this session (ENOENT), so all code navigation here was done via direct `git show`/`grep`/`Read` rather than compiler-backed lookups; this shouldn't change any conclusion given how narrow and mechanically verifiable the change is (patch dry-run applied cleanly against the pre-PR upstream template, confirming the vendoring mechanism will reproduce this change correctly on the next re-vendor pull).
- Confidentiality note: `rv_plic_expected_failure.hjson` was read as a static waiver-name list, not failing-proof output, so it was not treated as confidential; no CVE, key, or credential material was encountered.
