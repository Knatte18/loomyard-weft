```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Goal points.** The record holds no `Added after Discussion` entries, and its Scope and Decisions sections are empty.
- **G1:** before the takeover ends a stalled holder, capture the holder's goroutine stacks, for example by SIGQUIT.
- **G2:** route the holder's stderr to a file kept under the hub's `.lym/`.
- **G3:** name that file in the takeover's log line.

**Changes and what they trace to.**
- **C1** `proc.QuitProcess`, Linux and Windows (`internal/proc/proc_linux.go:306-311`, `proc_windows.go:124-127`): traces to G1.
- **C2** `runproc.QuitRecord`, the `quitProcess` seam on `ender`, `quitRecord`, and the end.go header (`internal/runproc/end.go:89-99`, `:129-159`): traces to G1. It sits in runproc because `PATTERN-child-processes` lets only runproc signal a registered process.
- **C3** `spawnRequest.Stderr`, `pusherRequest` setting it, `spawnPusher` opening the file, and `openStderrFile`/`stderrPath` (`internal/runpusher/start.go:41-42`, `:302`, `:314-321`; `holder.go:67-83`): traces to G2. The file sits under the hub's board-level `.lym/pusher/`.
- **C4** `lockAsHolder` empties the stderr file once it takes the lock (`holder.go:113-115`): traces to G2. It keeps the routed file to the current holder's output, so the copy shows the stalled holder's stacks and not every earlier pusher's output.
- **C5** `endHolder` sends SIGQUIT before `EndRecord`, and `keepStalledStderr` copies the file to `.stalled.stderr` (`holder.go:138-207`): traces to G1 and G2. The quit comes before the end, and the kept file stays under `.lym/pusher/`.
- **C6** `Deps.EndHolder` returns `stacks`, and the takeover log line carries the `stacks` attribute (`run.go:115-119`, `:173`; `holder.go:258`, `:265-266`): traces to G3.
- **C7** prose in `lymdirs/dirs.go` (PusherDirName), `runpusher/doc.go`, `runproc/doc.go`, `pattern/PATTERN-child-processes.md` and `pattern/PATTERN-pair-remote.md`: forced by C2, C3 and C5, which make these descriptions stale.
  - The split of the merged "...dobby last.- `EndProcess`" line in `PATTERN-child-processes.md` is forced too: the new `QuitRecord` bullet goes between those two items.
- **C8** test updates in `run_test.go` (fake `EndHolder` signature), `start_test.go` (expected `Stderr` path), `takeover_integration_test.go` (holder stderr routed to the file, kept stacks asserted), and commit 010229506 (records-sibling name in the start test): forced by C3, C5 and C6.

**Goal points and the changes that build them.**
- **G1:** built by C1, C2 and C5.
- **G2:** built by C3, C4 and C5.
- **G3:** built by C6, but only on the path where this pusher takes the lock (see finding 1).

No change traces to nothing. None is unrequested scope, so no `Pattern-Departure:` trailer is needed.

**Findings.**
1. **LOW, scope, `internal/runpusher/holder.go:258-281` (`lockOrTakeOver`).** G3 is only partly built.
   - The only log line that names the captured file is the one at `:265-266`, and it is written only when `EndHolder` succeeds and the next `deps.Lock()` returns acquired.
   - Two paths capture the stacks but name the file nowhere: `EndHolder` returns an error after `keepStalledStderr` ran (`holder.go:167-168`), or another pusher takes the lock first (`:270-281`).
   - `stacks` is dropped on both, so a takeover that captured a dump leaves it unnamed in the log.
   - Evidence: `holder.go:258`, `:264-268`, `:271-281`.

Tool calls: none. Everything I needed was already in the inherited context. I created no throwaway repositories.
