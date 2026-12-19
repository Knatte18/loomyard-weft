```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal's scope items and the record's one `Added after Discussion` entry.

**Changes and the decision each traces to**
- C1, the in-process loop: `LoopSpec.InProcess`, `runLoopInProcess`, the branch in `runUntilStop`, the shedverbs doc and `LoopSpec` comments, and `drivewiring.go` setting `InProcess` with its loomcli doc line. Traces to Scope item 1.
- C2, the new row in the `TestUntilStop_EnvelopeCurrency` table. Forced by C1, as its test.
- C3, hubview's templates and markdown renderer built at first use: `parsedOnce`, `sync.OnceValue`, every `xTemplate()` call site, the hubview doc line, and the `html/template` imports it drops. Traces to Scope item 2.
- C4, the start heap report: `startheap.go`, the hook in `main.go`'s root pre-run, and `LYM_START_HEAP_REPORT`. Traces to Scope item 3, as the measuring hook the test needs.
- C5, `TestWaitingProcesses_StartHeapStaysWithinBudget` with its parsing and attribution helpers. Traces to Scope item 3 and the 2026-12-19 entry (calls A to C, a start-floor test per kind).
- C6, the figures, the per-run total and the before table in `_lym/landing/summary.md`. Trace to Scope item 3 and the 2026-12-19 entry. The summary is not part of the diff, so it is read here only as the writer's claim.

None of the changes traces to no decision.

**Decisions and the changes that build each**
- Scope item 1, fold each process that only waits for another: C1 builds it in part. It folds the keeper and the loop process of a Go-driven run only. The prompt-driven waiter's keeper and batten's keeper and loop stay, with reasons given in the summary and the abf2a9c commit. `loom checklist` and `creel hook-wait` stay too, and nothing gives a reason for them. The entry's Problem names both as kept alive.
- Scope item 2, load only what each verb needs at start: C3 builds it in part. The summary's after table shows `internal/gatecli` at 128 KiB, `regexp/syntax` at 132 KiB, `internal/boardcli` at 80 KiB and `internal/loomcli` at 79 KiB still loaded at start. gatecli holds 15 package-level `regexp.MustCompile` vars, boardcli 2. Nothing says why these were left out of the item.
- Scope item 3, heap-profile every long-lived kind, gate kinds included, from a test, with figures and a per-run total before and after: C4, C5 and C6 build it. The test walks every command with the waiting annotation, the gate ones included. The summary states the per-run before and after.
- Added after Discussion (parent, 2026-12-19), the start-floor scope and calls A to C: C5 and C6 build it. The test is the one the entry names. The per-run total is the process count times the start figures, beside the earlier live before table. The board note it asks for exists as board entry T8 (`wait-process-live-after-figures`), filed as kind `task`. Who filed it is not visible from the diff, so this lens raises nothing on it.

**Findings**

1. MEDIUM, scope.
   - Location: `internal/loomcli/drivewiring.go:80`, the only fold the diff makes, and the commit messages of the range.
   - Summary: Scope item 1 asks to fold each process that only waits for another. The diff folds only the Go driver's keeper and loop. `loom checklist` and `creel hook-wait`, which the board entry's Problem names as kept alive, are neither folded nor explained as left out.
   - Evidence: the board entry body ("Each run keeps `loom drive`, an `--until-stop` keeper and its detached waiter, `loom checklist` and `creel hook-wait` alive"). Commit abf2a9c explains only batten's driver. The summary's Design decisions explain only batten and the prompt-driven waiter. `internal/loomcli/checklist.go:101-119` shows checklist is the loom-status strand's pane process. `internal/creelcli/hookwait.go:25-31` shows hook-wait is the process a strand's idle-waiter hook runs.
   - Fix: fold each one where it can be folded, or state in the change description why each cannot be. For example, checklist is a pane's own process and hook-wait is the engine hook's process, so neither has a waiting lym process to fold into.

2. MEDIUM, scope.
   - Location: `internal/gatecli/counters.go:25-39` and the other package-level `regexp.MustCompile` vars in gatecli and boardcli.
   - Summary: Scope item 2, "load only what each verb needs at start", is built for hubview alone. The start profile the diff records still shows gatecli, regexp/syntax, boardcli and loomcli loaded by every waiting verb, and nothing records why they were left.
   - Evidence: the summary's Figures section ("the runtime 376 KiB, `regexp/syntax` 132 KiB, `internal/gatecli` 128 KiB, ..."). grep found 15 package-level regexp vars in gatecli and 2 in boardcli.
   - Fix: defer the remaining eager package-level values that waiting verbs do not use, as C3 does, or state in the change description why the remaining shares are left. For example, they are below the goal's "few MB per waiting process".

Tool calls:
- One Bash call: read the command docs in `internal/loomcli/checklist.go:95-125` and `internal/creelcli/hookwait.go:20-45` to see what each process waits on. My context held only their annotation lines.

No throwaway repositories were created.
