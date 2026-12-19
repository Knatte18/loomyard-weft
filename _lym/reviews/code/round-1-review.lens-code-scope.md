```yaml
lens: code-scope
outcome: reported
```

**Lens list — decisions (board Goal points + Added after Discussion entry):**
- D-Aim: replace narrow tests of `internal/fabriccli` with few broad flow tests over one fixture each.
- D-Done1: every old assertion is asserted by a flow test, or the change description names why it is dropped.
- D-Done2: package git calls per tier run fall by at least half (parent entry: a measured fall under half lands with the figure stated).
- D-Opt1 (Added after Discussion, parent, 2026-12-19): (a) broad flows on '.' and '.+pair' templates, keep each verb's CLI contract; (b) drop only CLI re-tests of rules that fabriccore rows or fabricengine/pairteardown tests hold, naming each drop; (c) file a board note naming remaining `remote get-url` / `config --list` call sites, only if they remain after df347ad19.

**Per change:**
- C1 — clone flow fold into `cli_test.go` TestCommand_CloneFlow, deletion of clonereinterpret and worktreeseam, blocker dir in `makeCLICloneWarpBare` → D-Aim, D-Opt1(a). Test-side `remote get-url` swap in the hooks step → part of C1's rewrite (not D-Opt1(c), which concerns production call sites).
- C2 — TestCommand_PushAndSyncFlow absorbing hubmutation and weftskippush, both files deleted → D-Aim.
- C3 — add pre-flight envelope step moved to TestCommand_AddAndReconcileOverOneHub on a leftover warp → D-Aim, D-Done1.
- C4 — remove scenario on the one-pair template over two copies, landedPairHub deleted → D-Opt1(a) ('.+pair').
- C5 — dropped rows in adoptremote, cleanupremove, removelanding, anchor → D-Opt1(b), D-Done1 (license holds only partly; F1).
- C6 — `docs/research/README.md` and `test-git-call-sources.md` preamble → forced by C1–C5 under PATTERN-research-preamble.

**Per decision:**
- D-Aim: C1, C2, C3, C4.
- D-Done1: C3, C5 (partly; F1, F2).
- D-Done2: change description figure (4,997 → 3,502, 30 percent), accepted by the parent's entry; no code change needed.
- D-Opt1(a): C1–C4.
- D-Opt1(b): C5, partly (F1).
- D-Opt1(c): none (F3).

**Findings**

F1 — BLOCKING, scope — `internal/fabriccli/adoptremote_integration_test.go`, `cleanupremove_integration_test.go`, `removelanding_integration_test.go`, `anchor_integration_test.go` (the C5 drops) — Several drops exceed D-Opt1(b)'s license: the rule they checked is held by no lower-layer test, and the change description's reason is false.
  Evidence:
  - No-origin weft fork (`CheckoutForksWithoutOriginRemote`, `ReconcileForksDormantWeftWithoutOriginRemote`): the rule lives in `fabricengine/weftbranch.go:33-35` (`RemoteURL` failure → fork), not fabriccore; grep of fabricengine/fabriccore tests for a removed origin remote found no test of it.
  - Origin-only sweep's run-need and review rules (unlisted names, review-kept/unmarked-tag, no-board-file skipped reason): live in `fabricengine/cleanuporiginonly.go:44-56,66-98,129-140,173-193`; no fabricengine test sets `SetRunOwnerReader` (only caller `fabriccli/cleanup.go:35`), so `runNeed`, `setAsideTagReviewed` and `readCleanupRuns` are reached by no remaining test.
  - Pushes-still-off teardown row: `pairteardown/landingstands.go:44` short-circuits on SkipPush, a different path from the kept pushes-back-on row; grep of pairteardown tests for SkipPush/SKIP_PUSH found none, so the summary's "run the same path whatever the flag" is false for this row.
  - Child forked before its parent's move and merged into the moved parent: grep of fabricengine/fabriccore tests found no child-anchor or merge-across-move case.
  - Squash-merged branch: the rule is held by the `fabriccore/remotewarp_test.go:171` row, but the merged-PR lookup's wiring through the CLI seam (`SetMergedPRForTest`) into `fabricengine/cleanupremotewarp.go:36` is now driven by no assertion.
  Fix: restore a flow step (or a fabricengine/pairteardown test) for each listed rule, or correct the change description's reason and defer the drop to the parent.

F2 — MEDIUM, scope — `internal/fabriccli/cli_test.go` CloneDoesEverything — Unnamed drop: the old assertion that a healthy clone's `seam_warning` is present and empty (envelope contract, `clone.go:226`) is gone; no test in the package asserts it now, and neither the commit message nor the change description names the drop.
  Evidence: diff 003 lines 189-191 (removed) vs grep of `seam_warning` showing only failing-seam assertions.
  Fix: add one healthy-clone assertion or name the drop in the change description.

F3 — MEDIUM, scope — `_lym/landing/summary.md` — D-Opt1(c) is unbuilt: remaining `remote get-url` fallbacks exist after df347ad19 (`gitrepo/pushdestination.go:97`, `gitexec/gitexec.go:279` "remote get-url where git answers"); the board listing shows no note naming them, and the change description says nothing about the check.
  Fix: state in the change description whether these sites run on this package's paths, and file the board note the ruling asks for if they do.

Tool calls: none (all evidence was in inherited context).
Throwaway repositories created: none.
