## Summary

PR #735 is a documentation-only change.
It adds `doc/proj/rv_plic.md`, a D1 (design) sign-off checklist for the PLIC, and updates the block's row in `doc/proj/stages.md` from D0/V0 to D1/V0.
No RTL, DV testbench, testplan, or vPlan files are touched.
This is Mocha's design-stage sign-off, not the verification-stage (V1) sign-off.
The PR correctly leaves the block's verification stage at V0 ("Not yet started"), and that is unaffected by this merge.

Scope reviewed: `mocha/` tree, project-tracking documentation level.
No DV libraries, block env, or top env code is in the diff, so sections 4-13 of the checklist mostly do not apply.
This review focuses on section 1 step 5 (check every artefact moved with the code) and the factual accuracy of the sign-off claims against the actual RTL/tooling state.

Verification risk: unchanged in the DV sense, since no test, check, or coverage code changes here.
The risk this PR does carry is to the accuracy of the project's own sign-off record.
One checklist item is marked "Done" against a claim the current RTL does not actually satisfy, which is precisely the kind of thing a D1 gate exists to catch.

The PR correctly cites its own base commit for `d1-commit` (verified: `b5973217f7...` is exactly the merge-base with `main`), correctly cites the vendored OpenTitan revision (verified against `hw/vendor/lowrisc_ip.lock.hjson`, `rev: bf4a2b24e41742151cfce9c4041e959a3ba76ca3` matches), correctly scopes the LINT_SETUP claim to the Verilator flow only (the empty `rv_plic.vlt` confirms Verilator lint is genuinely warning-free; a separate `rv_plic.waiver` file waives seven AscentLint findings under a different fusesoc target entirely, so the claim as worded is not contradicted), and follows the established `doc/proj/*.md` template and `[proj] <Block> D1 sign-off` commit-subject convention used by five prior sign-offs in this repo.

## Blockers

None.

## Major

1. `doc/proj/rv_plic.md` (ASSERT_KNOWN_ADDED row) - the checklist claims this item is "Done" and that the output assertions "cover every output," but the RTL does not currently support that claim.
Failure scenario: `rv_plic.sv` has five output ports: `tl_o`, `alert_tx_o`, `irq_o`, `irq_id_o`, `msip_o`.
The assertions block at the referenced link (`rv_plic.sv#L277-L283`) contains `ASSERT_KNOWN` for `tl_o.d_valid`, `tl_o.a_ready`, `irq_o`, `msip_o`, and `irq_id_o[k]`, but none for `alert_tx_o` (port declared at line 44).
This is exactly the gap that open, unmerged PR #728 ("[rv_plic] add missing output known assertion") is written to close.
PR #735's own description says "Depends on #728," so the author is aware, but as currently written the sign-off document asserts a criterion is met when the commit it cites (and the current tree) does not meet it.
A future reader or auditor relying on this record to confirm "all outputs are known" would be misled, and the omission is on the alert path, which is exactly the kind of signal an X-propagation check is meant to protect.
Fix: do not mark ASSERT_KNOWN_ADDED "Done" (or merge this doc) until #728 lands, then re-point `[output asserts]` at the post-merge line range that includes `alert_tx_o`, and re-verify it actually covers all five outputs before re-asserting "cover every output."

## Minor

2. `doc/proj/rv_plic.md`, D1 section - "generated from the OpenTitan template at revision `bf4a2b2`... where it reached D2 in [this pull request]" implies the cited revision is connected to the D2 milestone.
It isn't: `bf4a2b24e41742151cfce9c4041e959a3ba76ca3` in `lowRISC/opentitan` is an unrelated, much later commit ("[crypto] ML-DSA-87: Keygen NIST ACVP OTBN tests").
The actual D2 sign-off happened in PR #1480, merged in 2020, many commits earlier.
The vendored revision is simply OpenTitan's tip at vendor time, not "the commit where D2 was reached."
Suggest decoupling the two clauses (state the vendored revision on its own, and cite the D2 PR separately without implying a temporal link), consistent with how `uart.md` phrases the equivalent sentence.

## Questions

3. `doc/proj/stages.md`'s sign-off procedure requires at least three approvals on this PR, ideally including someone not involved in the block's design or verification, before advancing a stage.
The PR is currently Draft with zero reviews.
Is there a plan to get three qualifying reviewers before this is marked ready, and can one of them be someone uninvolved with the PLIC's design/verification?

## Artefacts not updated

None found.
Checked for other stage-status references outside `doc/proj/stages.md` (`doc/ref/arch.md`, `doc/proj/xbar_peri.md` mention "PLIC" but only in an address-map/topology context, not stage status) and found nothing else this PR should have touched.

## Not verified

- Did not run Verilator or AscentLint myself; the "lints clean" claim is corroborated only by inspecting `rv_plic.vlt` (empty) and `rv_plic_component.core`'s target wiring, not by executing the tools.
- Did not independently judge whether the referenced spec (`theory_of_operation.md`, `programmers_guide.md`) meets the "90% complete" bar in stages.md's SPEC_COMPLETED definition beyond confirming the files exist and have substantive content.
- Did not verify PR #728 will be an exact, complete fix (only confirmed its stated intent and file list); once merged, the line-range link and "cover every output" claim need re-checking, not just trusting that it closes the gap.
- Did not check whether other repos/dashboards outside this git tree hold a stage-status copy that would also need updating.
- Left the pre-existing, unrelated local working-tree modifications in `/scratch/mvelay/mocha` untouched, as instructed; they are not part of this PR and were not reviewed.
