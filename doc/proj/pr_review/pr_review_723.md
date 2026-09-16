## Summary

The PR adds `doc/proj/spi_host.md`, a new D1 (design) sign-off checklist for the vendored OpenTitan `spi_host` block, and updates `doc/proj/stages.md` to move SPI host's design stage from D0 to D1 (verification stage stays V0, explicitly "Not yet started").

Scope reviewed: `mocha` tree, documentation only (`doc/proj/`).
No RTL, no DV SystemVerilog, and no vendored DV library (`hw/vendor/lowrisc_ip/dv/sv/`) is touched by this PR; confirmed by diffing the PR head against its actual merge-base (`b597321`), which shows only the two files also listed by `gh pr diff`.
`spi_host` is Mocha's OpenTitan-vendor, PRE_VERIFIED-category IP; this PR correctly limits itself to a design-stage sign-off and does not attempt to re-verify the block's own internals (V1 is explicitly deferred), which is the right scope per Mocha's calibration for this IP category.

Verification risk: unchanged.
No test, checker or coverage code is touched, so this PR neither strengthens nor weakens Mocha's ability to catch bugs.
Its value is purely as an audit-trail document gating a formal stage promotion (the sign-off procedure requires three approvals), so the review below focuses on whether that document's own evidence actually supports its "Done" claims.

Most claims in the new checklist were spot-checked directly against the vendored RTL and core files at the PR's head commit and confirmed accurate: the vendor patch touches only DV path hjson (no RTL), `spi_host` is instantiated in `top_chip_system.sv` with `NumCS` correctly defaulted to 1, the block-level and top-level Verilator lint targets both carry `-Wall`, the `spi_host.vlt` Verilator waiver file is empty (no waived warnings), the cited OpenTitan revision hash matches Mocha's actual latest `lowrisc_ip` vendor pin, and the ASSERT_KNOWN_ADDED note's claim that every output except `passthrough_o` is covered by a KNOWN assertion, with `passthrough_o` covered instead by a connectivity assertion (`PassthroughConn_A`), is exactly correct against the full port list.

## Blockers

None.

## Major

1. `doc/proj/spi_host.md` - CLKRST_CONNECTED row: the "modules without clocks and resets, confirmed purely combinational" list is incomplete, and the blanket justification for skipping the rest does not actually establish what this checklist item requires.
The note lists only `prim_onehot_enc`, `prim_subreg_ext`, `tlul_cmd_intg_chk` and `tlul_rsp_intg_gen` as clock/reset-free, then says "the shared `prim_*` and `tlul_*` submodules are covered by their own OpenTitan sign-offs and are not walked here."
That sentence answers a different question than the one CLKRST_CONNECTED asks: a submodule's own OpenTitan sign-off establishes that its internal design is sound, it says nothing about whether this instantiation in `spi_host` actually wires `clk_i`/`rst_ni` to it.
Several submodules instantiated directly by the files this checklist item claims to have "checked" do have their own `clk_i`/`rst_ni` ports and are neither in the "checked" list nor the "purely combinational" list: `prim_subreg` (30+ instances in `spi_host_reg_top.sv`), `prim_reg_we_check`, `tlul_socket_1n`, `tlul_adapter_reg` (all in `spi_host_reg_top.sv`), `tlul_adapter_reg_racl`, `tlul_adapter_sram_racl` (in `spi_host_window.sv`), and `prim_racl_error_arb`, `prim_alert_sender`, `prim_intr_hw` (instantiated directly in `spi_host.sv`).
Every one of these instantiation sites was independently checked in the vendored RTL and `clk_i`/`rst_ni` are in fact correctly connected at each (e.g. `spi_host_reg_top.sv:71-75` `.clk_i(clk_i), .rst_ni(rst_ni)` for `prim_reg_we_check`; `spi_host.sv:71-72` and `:120-121` for `prim_racl_error_arb`/`prim_alert_sender`).
So there is no live RTL wiring defect today.
The problem is with the document, not the design: as written, the checklist's own stated evidence does not demonstrate the "Done" conclusion for these submodules, which matters because this file is a formal, three-approver sign-off record that future D2/D3 reviewers and auditors will take at face value.
Fix: either extend the note to explicitly name these submodules as "shared primitives with clock/reset ports, connection confirmed at this instantiation" (distinct from the "purely combinational, no clock/reset needed" category), or state plainly that connectivity for shared `prim_*`/`tlul_*` instances was spot-checked and confirmed.
Either is a small text change; the underlying engineering conclusion does not need to change.

## Minor

2. `doc/proj/spi_host.md` - `[ot checklist]: ../../hw/vendor/lowrisc_ip/ip/spi_host/doc/checklist.md` is defined but never referenced anywhere in the body text; it is dead content.
`uart.md`'s equivalent link (`[OpenTitan UART checklist]`) is actually used in its V1 section, so this looks like a leftover from drafting rather than an intentional inclusion.
3. `doc/proj/spi_host.md` - `[design stages]: stages.md#design-stages` and `[verification stages]: stages.md#verification-stages` point at anchors that do not match the actual generated headings (`## Hardware IP block design stages` / `## Hardware IP block verification stages` slug to `#hardware-ip-block-design-stages` / `#hardware-ip-block-verification-stages`), so the links resolve to the page but not the intended section.
This is copied verbatim from `checklist_template.md` and is already present identically in the already-merged `uart.md` and `xbar_peri.md`, so it is inherited template debt rather than something introduced by this author.
Worth a single fix at the template level rather than in this PR specifically.
4. The PR currently reports `mergeable: CONFLICTING` against the current `main` tip.
Three other D1 sign-off PRs (Clock manager, KMAC, I2C) merged into `main` after this branch was cut, each adding a row and a link reference to the same `doc/proj/stages.md` table this PR edits.
Not a content defect, but the branch will need a rebase before merge.

## Not verified

- Did not execute the Verilator lint flow; the "lints clean with no warnings" claim is accepted on the strength of the empty `spi_host.vlt` waiver file plus the `-Wall` lint target in `spi_host.core`, not an actual tool run.
- No CI checks are configured or have run on this branch (`gh pr checks 723` reports none), so there is no independent CI evidence for any of the claims either.
- Confirmed OpenTitan PR lowRISC/opentitan#6762 exists, is merged, and is titled "[spi_host] Transition to D1", but did not diff its full historical content against the checklist claims made in it five years ago; that PR's own text is taken as a reasonable trust anchor for the D1 precedent, not independently re-derived.
- FUNC_IMPLEMENTED and IP_TOP are accepted as straightforward, low-risk claims about a directly-vendored, unmodified block; did not attempt a functional read-through of the FSM/command-queue logic beyond what CLKRST_CONNECTED and ASSERT_KNOWN_ADDED required.
