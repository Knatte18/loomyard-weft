```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I looked for what calls, reads or documents it, and checked whether the diff left any of those wrong.

**What each change affects, and whether it is covered**

1. **Plain pushes now go out in a push round** (`pushPlainWithRetry` → `pushInRound`, `pushRefspecs`).
   - Covered: callers `Push`, `PushBranch`, `PushCommit`, `PushRebaseFree` and `PushCoalesced` (their error mapping is unchanged); the pinned-method list in `cmd/lym/gitrepoboundary_test.go` (now pins `pushRefspecs`); `internal/gitrepo/doc.go`; the `push.go` file header; `pattern/PATTERN-gitrepo-client-boundary.md` (the transfer still runs outside the remote-refs lock).
   - Not covered: `pattern/PATTERN-lym-files.md` does not allow the new queue and outcome files in the git common dir (F1). `pattern/PATTERN-pair-remote.md` now contradicts its own teardown rule (F2).
2. **Pusher attempts fall on wall-clock rounds** (`awaitInterval`, `roundAt`).
   - Covered: `internal/runpusher/doc.go`, the `run.go` header and `Run` doc, the `TestRun` rows, the `PATTERN-pair-remote.md` bullet, and the verb's help in `loomcli/pusher.go`. `boardengine/doc.go:493` and `PATTERN-run-fsm.md:48` still hold.
   - Not covered: the pusher's wait entry in `pattern/PATTERN-daemon-wakeups.md` (F3).
3. **New `--round-window` flag** (`PusherRoundWindowFlag`, `PusherFlags.RoundWindow`).
   - All three production callers of `PusherCommand` pass it (`runpusher/start.go`, `boardengine/spawn.go`, `fabricengine/spawn.go`).
   - Tests: `start_test.go` and `spawn_linux_test.go` are updated. `loomcli/pusher_integration_test.go` runs the verb in-process without the flag, which is correct. No test asserts the flag on `fabricengine.pushSpawnCommand`; that belongs to the tests lens.
4. **`SetPushRoundWindow` and `RoundWindow`.** Only the pusher verb, behind the flag, sets the window; the docs that describe it are consistent.
5. **The `PATTERN.md` entry for `PATTERN-pair-remote`.** The declared text landed word for word and matches the directive's rendered entry, so there is nothing to raise.
6. **Commit messages.** None of the three commits carries a trailer, and no `Pattern-Departure:` is needed for the differences above, so there is nothing to raise.

**Findings**

- **F1** — BLOCKING · design · `internal/gitrepo/pushround.go:22-27` (`pushRoundDirName`, request and outcome files)
  - The round's queue and outcome files are never-tracked state placed in the git common dir.
  - `PATTERN-lym-files` puts never-tracked files under `.lym`, named via `lymdirs`. Its only git-dir exception is "A push lock lives in the git dir" (`pattern/PATTERN-lym-files.md`, the Tracked-file locks bullet). That covers the round lock but not `lym-push-round/*.push|.outcome|.tmp`.
  - The diff neither moves the files nor extends the rule document to cover them.
  - Fix: either place the files where the rule allows, or extend the git-dir exception in `pattern/PATTERN-lym-files.md` to a push round's queue.
- **F2** — LOW · consistency · `pattern/PATTERN-pair-remote.md:13,66` against the new bullet at line 36
  - The rule says a teardown's push of the weft branch "goes alone", and lines 66-67 say "pushes the weft branch alone".
  - The added bullet says a teardown's push "joins the round open on its repository or starts one", so it can share a git push with other queued refs.
  - Fix: state that "alone" means with no code branch, and that the push may still share its repository's round.
- **F3** — LOW · consistency · `pattern/PATTERN-daemon-wakeups.md`, the entry "the pusher's interval wait in `internal/runpusher/run.go`"
  - The entry still says the wait runs from `fabric.push_interval_s`, doubling to the ceiling.
  - It does not say that waits now end on the wall clock's multiples of the base interval, or that a first attempt now waits for the next round.
  - This is the declared list's description of the loop the diff changed.

**Tool calls**

1. Grep for pusher argv tests and for docs describing the interval: to find the tests and docs affected beyond the manifest.
2. Read the hits in those docs, the in-process verb run in `pusher_integration_test.go`, and other `lym-push` references: to check whether each still holds.
3. Grep for other pusher argv assertions and for references to `--round-window`: to complete the set of callers and tests for the flag.

I created no throwaway repository.
