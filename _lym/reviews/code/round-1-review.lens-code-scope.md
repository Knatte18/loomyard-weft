```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Per change**
- **C1:** `internal/gaterun/child_unix.go` changes `coreDumpsOffPrelude` from `"ulimit -c 0; "` to `"ulimit -S -c 0; "` and rewrites its comment. This traces to G1, the prelude setting only the soft limit.
- **C2:** `internal/gaterun/doc.go` rewrites the prelude paragraph, saying the limit is soft only and the hard limit stays. This traces to G2, updating the prelude's docs in `gaterun`.
- **C3:** `internal/gatecli/doc.go` rewrites the matching paragraph and adds the hard-limit and raise sentences. This traces to G2, updating the prelude's docs in `gatecli`.
- **C4:** `internal/gatecli/tierrun_spawn_test.go` makes three edits:
  - the command-line assertion now expects `ulimit -S -c 0;`;
  - it adds a soft and hard core-limit read from a child of the shell, compared against the test process's own hard limit;
  - it adds the `syscall` import and updates the doc comment.

  C1 forces this change, because the existing assertion pinned the old prelude string. The new assertion pins the behaviour G1 asks for, so it is not unrequested scope.

**Per decision.** The record has no `Added after Discussion` entries.
- **G1** (the prelude sets only the soft limit): C1, with C4 as the forced test edit.
- **G2** (update the prelude's docs in `gaterun` and `gatecli`): C2 and C3.
- **G3** (check that `farmserve`'s `LimitCoreDumps` pipe-helper guard still holds):
  - The goal asks for a check, not a code change.
  - The diff rightly leaves `internal/farmserve/sandbox_linux.go` and `cmd/lymfarm/main.go` alone.
  - `_lym/landing/summary.md` records the check's outcome under "Design decisions": `LimitCoreDumps` now lowers the hard limit to 1, which needs no privilege, and still ends at 1/1.
  - That outcome matches `internal/farmserve/sandbox_linux.go:21-33`: `Setrlimit` with {1,1} where the hard limit is at least 1 only lowers it.
  - No change is missing.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

Outside my lens, for the affected-set fork: comments and skip messages that still name a `ulimit -c 0` shell remain at `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:52`, `internal/farmserve/runner_integration_linux_test.go:308`, `internal/farmserve/ramroot_integration_linux_test.go:166` and `cmd/lymfarm/main.go:7`.

Tool calls: none. I made no throwaway repositories.
