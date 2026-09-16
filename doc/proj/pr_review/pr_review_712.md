This review supersedes my 2026-09-10T14:41:42Z approval of this PR.
The branch was force-pushed after that approval (four times in total, most recently 2026-09-11T10:25:42Z), so this is treated as a fresh review of the current head commit (26266d6), not an incremental re-check.

## Summary

PR #712 adds `doc/proj/gpio.md`, a D1 design-stage sign-off checklist for GPIO, and moves GPIO from D0 to D1 in `doc/proj/stages.md`.
No RTL, DV, or Python is touched; the PR is documentation-only.
GPIO is Mocha's ip_autogen category, generated via `ipgen` from a pinned OpenTitan revision, and this is a Design-stage (D1) sign-off, not a Verification-stage (V1) one; the doc correctly and honestly records V1 as "Not yet started."

Scope reviewed: mocha tree, doc-only, against `doc/proj/checklist_template.md` and `doc/proj/stages.md`'s own D1 checklist definitions and sign-off procedure, and against the actual RTL state at the PR's cited base commit.

Verification risk: the PR adds no test or check itself, so it does not change what regression catches.
It does add a formal entry to the project's design-maturity ledger, and one of its checklist rows is marked "Done" against RTL that is not present on this branch (or on current `main`) at all; it exists only in a separate, still-open PR.
Merging this as-is would make the ledger assert something false, which is worse for future readers than leaving GPIO at D0.

## Blockers

1. `doc/proj/gpio.md:30` - ASSERT_KNOWN_ADDED is marked "Done", "cover every output", linking to `gpio.sv#L242-L249`, but that claim is false at the commit this sign-off cites.
Failure scenario: fetched the PR's own merge-base (`b5973217`, exactly the commit cited at `doc/proj/gpio.md:19`) and current `mocha` `main` tip (4 commits further on, `gpio.sv` unchanged since `b5973217`).
At both, `gpio.sv` lines 242-249 contain only the five original `ASSERT_KNOWN` checks (`intr_gpio_o`, `cio_gpio_en_o`, `cio_gpio_o`, `alert_tx_o`, `racl_error_o.valid`).
There is no `ASSERT_KNOWN` on `tl_o` (`d_valid`, `a_ready`, `d_opcode`, `d_param`, `d_size`, `d_source`, `d_sink`, `d_error`, `d_user`) or on `sampled_straps_o` anywhere in the repo except on the branch of the separate, still-open PR #721 ("[gpio] add missing output known assertions", which closes issue #711, confirmed still OPEN via `gh issue view 711`).
If a reset or integrity bug drives X onto GPIO's TL-UL response channel, nothing in the current tree catches it, which is exactly the class of bug ASSERT_KNOWN_ADDED exists to close off; the sign-off table says this is already closed.
Fix: do not mark this "Done" until #721 is merged.
Either hold this PR until then and repoint the D1 commit hash / `[output asserts]` link to the post-#721 commit, or mark the row "In progress, blocked on #721" and defer the D0->D1 stage-table bump until it is genuinely true.
The author's own PR comment ("Depends on #721 being merged first") confirms this was known but never made it into the document itself.

2. Sign-off procedure not met on the current head; both existing approvals are stale.
`doc/proj/stages.md`'s own sign-off procedure requires the checklist PR to be "approved by at least three people."
The PR has exactly two recorded approvals (marnovandermaas, myself), and both were submitted against commits (`a89407d`, `94700eac`) that no longer exist on the branch after the 2026-09-11T10:25:42Z force-push.
The current head commit (`26266d6`) therefore has zero valid approvals, and even the stale approvals never reached three.
Fix: re-request review from at least three people (ideally including someone not involved in GPIO's design or verification) against the current head commit before merging.
Do not merge on the strength of the earlier approvals.

## Major

None found.
This is a documentation-only change; sections 4-14 of the checklist (UVM structure, factory, SVA, coverage, Python/hjson) do not apply here.

## Minor

3. `doc/proj/gpio.md:58,71` - two dead markdown reference-link definitions, `[missing asserts]` (-> mocha issue #711) and `[ot checklist]` (-> the vendored `doc/checklist.md`), are defined but never cited anywhere in the prose.
Either wire `[missing asserts]` into the ASSERT_KNOWN_ADDED row (making the #721/#711 dependency visible instead of buried in a PR comment) or delete both.
4. `doc/proj/gpio.md:19` - "This sign-off is based on commit [b597321][d1-commit]." drops two things `doc/proj/checklist_template.md` specifies for this exact sentence: the hash is not backtick-wrapped, and the "(nightly yyyy-mm-dd)" annotation is omitted entirely, so there's no record of which nightly run this commit corresponds to.

## Questions

5. `doc/proj/gpio.md:27` - IP_INSTANTIABLE is marked "Done" on the strength of "it is instantiated in top chip system," but the D1 definition in `stages.md` is "the IP compiles and elaborates without errors."
Is there a specific build/CI run being relied on, or is instantiation plus the existing block-level DV/lint runs considered sufficient evidence?
Low risk (gpio.core lint and the existing DV tb already exercise it), but no evidence is cited.
6. On #721, my own recorded approval comment said "needs an answer about the test you ran," and that PR was also force-pushed after that approval (`86066a1` -> `656be34`).
Is the "gpio_smoke 3/3 Xcelium" evidence in #721's commit message still valid against its current head?
This directly gates when finding 1 can be closed.
7. Given ASSERT_KNOWN_ADDED's truth depends entirely on #721, why are the RTL fix and the sign-off claim in two separate PRs rather than one atomic change?
Splitting them is exactly how a checklist ends up asserting something the RTL doesn't back up yet, as it does here.

## Artefacts not updated

`doc/proj/gpio.md`'s ASSERT_KNOWN_ADDED status and its `[output asserts]` line-anchor are stale relative to the actual RTL (see Blocker 1); once #721 merges, both need updating to the new commit and the new line range, since the assertions will move to lines ~247-257 rather than 242-249.

## Not verified

- No lint or simulation tool was actually run; "lints clean" rests on the empty `gpio.vlt` waiver file and the `-Wall` verilator lint target in `gpio.core`/`top_chip_system.core`, not a live run.
- Did not review PR #721's own diff for DV/code quality; only checked its RTL delta to confirm the dependency claimed above.
- Did not audit `theory_of_operation.md` / `programmers_guide.md` for genuine "90% spec complete" accuracy, only confirmed they exist with substantive (109/123-line) content.
- Did not check CI status on either PR #712 or #721.
- Confirmed upstream OpenTitan PR #676 ("GPIO Signoff", merged 2019-11-05) and the vendored revision lock (`hw/vendor/lowrisc_ip.lock.hjson` = `bf4a2b24e41742151cfce9c4041e959a3ba76ca3`) both match the doc's citations; did not read OpenTitan's own 282-line `checklist.md` line-by-line against this doc's claims beyond that.
