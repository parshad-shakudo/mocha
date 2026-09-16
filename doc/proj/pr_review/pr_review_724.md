## Summary

PR #724 adds five missing `ASSERT_KNOWN` assertions to the vendored `spi_device.sv` (`tl_o.d_valid`, `tl_o.a_ready`, `ram_cfg_rsp_sys2spi_o`, `ram_cfg_rsp_spi2sys_o`, `sck_monitor_o`), carried through Mocha's vendor-patch mechanism as `hw/vendor/patches/lowrisc_ip/spi_device/0004_Add_Missing_Output_Assertions.patch`.
`cio_sd_o` and `passthrough_o` are deliberately left out as legitimately-undefined SPI-domain data.

Scope reviewed: `mocha/`, vendored tree (`hw/vendor/lowrisc_ip/ip/spi_device/rtl/spi_device.sv`), IP block level.
spi_device is Mocha's PRE_VERIFIED-upstream category, so this was reviewed purely as a focused SVA addition (are these five assertions correct, triggered right, non-duplicate, and in the file's own style), not as a milestone sign-off.

Vendored-tree check (done up front): this is not the section-0.1 Blocker (in-tree edit to a vendored library, reverted by re-vendoring).
The PR edits `spi_device.sv` directly and adds the matching `0004_...patch`, in the same `diff --git a/rtl/... b/rtl/...` format as the pre-existing `0001`-`0003` patches for this IP.
`util/vendor.py`'s `Mapping1.import_from_upstream` globs every `*.patch` under the IP's `patch_dir` and runs `git apply --directory <to_path> -p1` on each in sorted order, so `0004` will be picked up automatically on the next re-vendor and reapplied to a fresh upstream checkout.
The two artefacts are byte-identical, so there is no drift risk.
This is the sanctioned mechanism, used correctly.

Verification risk: strengthens.
These are new X-propagation checks on outputs that previously had none; no existing behaviour is weakened or hidden.

## Blockers

None.

## Major

1. `hw/vendor/lowrisc_ip/ip/spi_device/rtl/spi_device.sv:1976-1980` (and the PR description) - no regression evidence is given that the spi_device testbench still passes with these checks newly active.
The PR body and commit message state the rationale for what is included/excluded but never say which `spi_device` `sim_cfg` (2p and/or 1r1w) was run, on how many seeds, or that it is clean.
The PR's own CI (`lint-check`, `verilator-test`, `verilator-debug-test`, `fpga-build`, `fpga-test`) does not include an spi_device block-level constrained-random DV regression, so nothing in the PR demonstrates that no reachable DUT state drives one of these five signals to X.
All four non-excluded signals were traced by hand and found low actual risk: `tl_o.d_valid`/`tl_o.a_ready` use the identical pattern already present in `entropy_src`, `i2c`, `kmac`, `rom_ctrl`, `rv_timer` and `spi_host`; `ram_cfg_rsp_sys2spi_o`/`ram_cfg_rsp_spi2sys_o` resolve, in the `SramType2p` / generic-target configuration Mocha instantiates, to a hardwired hierarchy (`spid_dpram.sv` ties `cfg_rsp_spi2sys_o = '0` outright for the 2p branch, and `cfg_rsp_sys2spi_o` passes straight through `prim_ram_2p_async_adv` to `prim_generic_ram_2p.sv:51`, `assign cfg_rsp_o = '0;`, a constant, always known); `sck_monitor_o` is a direct passthrough of `cio_sck_i` (`spi_device.sv:694`), and the DV agent's `spi_host_driver.sv` drives `sck` continuously from the start of the test and never floats it.
None of that is a substitute for actually running the regression, though.
Fix: state in the PR description which sim_cfg(s) were run and that they pass with the new assertions enabled.

## Minor

2. Style, batched:
- `spi_device.sv:1976-1980` - the five new `ASSERT_KNOWN` lines are not comma-aligned to match the immediately preceding lines in the same block (e.g. `AlertKnownO_A,         alert_tx_o` pads the comma; the new lines do not), a small readability inconsistency within one contiguous assertion block.
- No inline RTL comment records why `cio_sd_o` and `passthrough_o` are excluded. The reasoning exists in the commit message and in the companion PR's doc, but not in the file itself, unlike the adjacent `// make sure scanmode_i is never X (including during reset)` comment two lines above that documents a similar deliberate choice. A one-line comment near the new block would keep a future reader from mistaking the omission for an oversight.

## Questions

3. `sck_monitor_o` (`spi_device.sv:1980`) is a combinational passthrough of `cio_sck_i`, the SPI-domain pad clock, checked here on the module's default `clk_i`.
The companion PR's D1 doc notes the block "spans two clock domains ... submodules take clocks and resets named for the domain they belong to."
Was sampling this known-check on `clk_i` (rather than a SPI-domain clock) a deliberate "this is only an eventual X-check, not a same-domain protocol check" choice?
No failure could be constructed from it (`ASSERT_KNOWN` just needs some clock to periodically sample on, and the driver keeps the signal defined throughout), so this reads as fine, but wanted it confirmed rather than assumed.
4. Companion PR #725 ("[proj] SPI device D1 sign-off", draft, states "Depends on #724") adds `doc/proj/spi_device.md`, which says: "The vendor patches only adjust testplan and simulation config paths and the default simulator; no RTL is modified."
That sentence becomes incorrect the moment this PR merges, since patch `0004` does modify RTL (the five new assertion lines).
This is outside #724's own diff, but since #725 explicitly depends on #724 and is still open, worth flagging now so that line gets corrected before #725 merges (its ASSERT_KNOWN_ADDED row is otherwise accurate and correctly links to `spi_device.sv#L1958-L1980`).

## Artefacts not updated

None that this PR itself should have touched: spi_device has no `fpv/` directory in this tree, and no testplan, `sim_cfg`, or the existing DV-side SVA bind file (`dv/sva/spi_device_bind.sv`) references these specific `ASSERT_KNOWN` checks by name, so there is nothing block-level to regenerate for a pure RTL known-check addition.
The one stale artefact this change creates is in companion PR #725 (Question 4 above).

## Not verified

- No `dvsim`/Xcelium regression was run; the low-risk assessment above for `tl_o`, `ram_cfg_rsp_sys2spi_o`/`spi2sys_o`, and `sck_monitor_o` comes from static reading of `spid_dpram.sv`, `prim_ram_2p_async_adv.sv`, `prim_generic_ram_2p.sv`, `spi_if.sv` and `spi_host_driver.sv`, not from a simulation.
- `verible-verilog-lint` was not run independently; CI's `lint-check` reports pass, but whether that job's globs include `hw/vendor/lowrisc_ip` RTL was not confirmed.
- Did not trace `cfg_rsp_o` generation in the `SramType1r1w` path (`prim_ram_1r1w_async_adv.sv`) for clock-domain behaviour, since Mocha's D1 doc confirms `SramType2p` is what is actually instantiated and that path resolves to a hardwired constant.
- No specification document (register description / block README) was consulted beyond what is linked from the commit and PR #725, since this PR does not change functional behaviour, only adds X-propagation checks; nothing here contradicts spec.
