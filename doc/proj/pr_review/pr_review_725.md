## Summary

PR #725 adds `doc/proj/spi_device.md`, a D1 design sign-off checklist for the SPI device, and bumps its row in `doc/proj/stages.md` from D0 to D1.
The change is documentation only: no RTL, DV code, testplan, or vPlan files are touched.
This is correctly scoped for a PRE_VERIFIED OpenTitan vendor IP at D1 (a design-stage record, not new verification), and the doc leaves the Verification column at V0 and states V1 is "Not yet started," so it does not overclaim verification status or attempt to re-verify OpenTitan's own block-level work.

Scope reviewed: `mocha/` tree, block-level design documentation for `spi_device` (vendored from OpenTitan, `hw/vendor/lowrisc_ip/dv/sv/` conventions apply per section 0.1, though no vendored DV library code is touched here).

Verification risk: unchanged in itself (no test/check code moves), but the doc can create a false sign-off record if merged out of sequence with its dependency, PR #724 (see Blocker 1).
Everything else checked against the actual vendored RTL (hierarchy, lint waivers, SRAM sizing, pinned OpenTitan revision) matched the doc's claims.

Traced the full submodule instantiation hierarchy under `hw/vendor/lowrisc_ip/ip/spi_device/rtl/`, cross-checked every output port of `spi_device.sv` against existing and pending `ASSERT_KNOWN` coverage, confirmed the pinned OpenTitan revision (`bf4a2b24e41742151cfce9c4041e959a3ba76ca3`) against `hw/vendor/lowrisc_ip.lock.hjson`, confirmed the lint waiver cross-references against `hw/top_chip/lint/top_chip_system.vlt`, and confirmed the SRAM depth/width claim against `spi_device_reg_pkg.sv`.
All of that substance holds up; the problems found are sequencing and link-accuracy issues, detailed below.

## Blockers

1. `doc/proj/spi_device.md` (ASSERT_KNOWN_ADDED row) - the checklist marks this item "Done" and its evidence link (`spi_device.sv#L1958-L1980`) depends entirely on companion PR #724, which is a separate, unmerged, unreviewed PR (draft PR #725 body itself says "Depends on #724").
Failure scenario: at #725's own head commit, the four outputs the doc claims are covered by the new assertions (`tl_o.d_valid`/`tl_o.a_ready`, `ram_cfg_rsp_sys2spi_o`, `ram_cfg_rsp_spi2sys_o`, `sck_monitor_o`) have no `ASSERT_KNOWN` at all; they only exist in #724's diff.
If #725 merges before #724 (nothing enforces the ordering GitHub-side, and #725 is a doc-only PR that could be approved independently), the merged design record asserts a checklist item is complete when the tree it lands in does not actually contain the assertions it cites.
The line-anchor link would also silently point at the wrong span (it currently bounds the pre-existing assertions, not the new ones).
Fix: do not merge #725 until #724 has landed, or make the PR's mergeability conditional on #724 (draft status already signals this, but nothing stops an approver merging #725 alone).
Once #724 lands, re-verify the `#L1958-L1980` anchor still bounds the full new assertion block (line numbers shift by +5 once #724's insert lands) before marking it ready for review.

## Major

2. `doc/proj/spi_device.md` (intro paragraph) - "The vendor patches only adjust testplan and simulation config paths and the default simulator; no RTL is modified" directly contradicts the sign-off's own dependency.
Failure scenario: PR #724 adds `hw/vendor/patches/lowrisc_ip/spi_device/0004_Add_Missing_Output_Assertions.patch`, which does modify the vendored `spi_device.sv` RTL (five new `ASSERT_KNOWN` lines).
Once #724 and #725 both land, this blanket statement in the merged design doc is false, and nothing in #725 qualifies or updates it.
A future reader relying on this doc to assess re-vendoring risk or patch scope (a real concern per section 0.1, since vendored-library edits are meant to be tracked and re-appliable) would be misled about whether the patch set touches RTL.
Fix: reword to something like "vendor patches 0001-0003 only adjust testplan and simulation config paths and the default simulator; patch 0004 (added by #724) adds output-known assertions to the RTL," or simply drop the "no RTL is modified" clause once #724 lands.

## Minor

3. `doc/proj/spi_device.md` - the link references `[design stages]: stages.md#design-stages` and `[verification stages]: stages.md#verification-stages` are broken anchors.
The actual headings in `stages.md` are "## Hardware IP block design stages" and "## Hardware IP block verification stages," which GitHub slugs to `#hardware-ip-block-design-stages` and `#hardware-ip-block-verification-stages`.
Both links currently point nowhere in the rendered doc.
4. `doc/proj/spi_device.md` - the link reference `[ot checklist]: ../../hw/vendor/lowrisc_ip/ip/spi_device/doc/checklist.md` is defined but never used anywhere in the body text; it is an orphaned reference.
5. `doc/proj/spi_device.md` (CLKRST_CONNECTED row) - `spid_readbuffer.sv` is listed among "modules containing submodules checked," but a hierarchy walk shows it has no child instantiations of its own (it is a leaf instantiated from `spi_readcmd.sv`, which is separately and correctly listed).
Harmless since nothing is actually missed, but the categorization is imprecise.

## Questions

None that could not be resolved by reading the tree; the two candidates checked (whether the ASSERT_KNOWN completeness claim holds across all 16 output ports, and whether the cited OpenTitan revision/PR references are accurate) both resolved cleanly in the author's favor once cross-checked, so they're recorded as confirmed-good above rather than left as questions.

## Artefacts not updated

None beyond what is captured in Blocker 1.
The `stages.md` table edit and the new `spi_device.md` file are the only artefacts this change should touch, and both are present and mutually consistent (D1 checklist item names in `spi_device.md` match the canonical list in `stages.md` exactly, 9 of 9).

## Not verified

- External OpenTitan links: confirmed `lowRISC/opentitan#898` exists, is merged, and is titled consistently ("[spi_device] D1 Checklist"); did not independently verify every other external anchor beyond that.
- Did not exhaustively verify instantiation sites for every `prim_*`/`tlul_*` module named as "purely combinational" in the CLKRST_CONNECTED note (spot-checked `prim_buf`, `prim_slicer`, `tlul_rsp_intg_gen`; did not chase `prim_onehot_enc`, `prim_subreg_ext`, `tlul_cmd_intg_chk` instantiation sites to full depth).
- Reviewer quorum: `stages.md`'s sign-off procedure requires three approvals, ideally including someone uninvolved in the block's design/verification. PR #725 currently has zero reviews and is Draft, which is expected for a first look, not a defect.
- Did not open the linked OpenTitan spec/register docs (`README.md`, `registers.md`) themselves; only confirmed the linked paths exist in the vendored tree.
- No simulation, lint, or build evidence was run or needed to be run; this is a documentation-only change.
