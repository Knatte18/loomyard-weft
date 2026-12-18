```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the goal points of the board entry. The record has no `Added after Discussion` entries.

**Decisions (goal points under `## Goal`):**
- **G1:** the cleanup verb's temp sweep removes a dead run's sub-uid tree itself, through the same user-namespace mapping the test used. The alternative is that the own-user farm test creates its store so the owner of `/tmp/lym-<uid>` can remove it.
- **G2:** cleanup tests never depend on what other runs left in the shared temp root.

**Per change:**
- **C1** traces to G1 (the sweep side). `lymtemp` gains the `Root.removeDenied` field, `Root.SweepRemovingDenied`, a denied-removal branch in `removeRunDirectory`, and a `doc.go` paragraph (`internal/lymtemp/root.go:23-24`, `sweep.go:103-112,120,131-136`, `doc.go:39-41`).
- **C2** traces to G1 (the namespace removal). `cleanupcli` gains `removeSubordinateTree`, which on Linux runs `unshare --map-auto --map-root-user rm -rf -- <path>` and returns `errors.ErrUnsupported` elsewhere. `sweepUserTemp` is wired to `SweepRemovingDenied`, and a `doc.go` temp-segment paragraph is added (`subordinatetree_linux.go`, `subordinatetree_other.go`, `segments.go:74-87`, `doc.go:58-60`). The mapping is the same one the farm tests' own cleanups use (`internal/gatecli/farmlink_integration_linux_test.go:137`, `lymnet/farmserve/ownuser_integration_linux_test.go:100`).
- **C3** is forced by C2. Adding `ctx` to `tempSweep`, to the `segmentsOver` call and to the test stand-in `sweepNoTemp` follows from the remover's need for a context (`segments.go:72,178`, `cleanup_integration_test.go:63`).
- **C4** is forced by C1 and C2: the new denied-remover rows in `TestSweep` and `TestRemoveSubordinateTreeRemovesATreeTheUserCannot` (`sweep_test.go:311-356`, `subordinatetree_linux_test.go`).

**Per decision:**
- **G1** is built by C1 and C2, with C3 and C4 forced. The diff lands the first option, the sweep removing the tree, and leaves the farm tests unchanged. Since the board entry offers the two as alternatives, not taking the second is no gap.
- **G2** gets no change, and none is needed. At the review base, `sweepNoTemp` already existed: commit 8f35ed38e, 2026-12-17, the latest commit in the base's history that changed it. No base cleanupcli test reaches `sweepUserTemp` or `Command()`, which the empty grep at the base commit shows. The diff keeps it that way, and the new Linux test builds its tree under its own `t.TempDir()` (`subordinatetree_linux_test.go:19`). The change description says the same in its design decisions.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and each goal point is either built or was already true at the base.

Out of lens, one sentence: the denied-removal fallback also covers dead session directories, because `removeSessionDirectory` calls `removeRunDirectory` (`internal/lymtemp/session.go:144-149`). That is within G1's purpose; the correctness and affected-set lenses own judging it.

Tool calls:
1. `git log -S sweepNoTemp` and `git grep` at the base commit, to see whether G2 already held at the review base. My context had only the diff's signature change to `sweepNoTemp`, not when it was added or what the base tests called.

No throwaway repository was created.
