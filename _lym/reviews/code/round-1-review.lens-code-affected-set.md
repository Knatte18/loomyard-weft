```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I traced what the diff's changes force outside the lines it touches. Two members of the affected set are left stale, both LOW.

**Per change, the set found and whether it is covered**

1. **`Deps.EndHolder` added; `NewDeps` fills `Lock` with `lockAsHolder` and `EndHolder` with `endHolder`.**
   - `internal/loomcli/pusher.go:207` builds its deps with `NewDeps` and runs `Run`. Covered.
   - `internal/beamcli/dobbydeps.go:326` (`settleRefusedParent`) builds deps with `NewDeps` but calls only `SettleRefused`, never `Run`. Nothing is forced there. Covered.
   - `internal/loomcli/landingdeps.go:1111` builds a `Deps` literal with only `HubPath` and `Key`. A nil `EndHolder` leaves every holder alone, as its doc says. Covered.
   - `run_test.go` fake: the diff adds `EndHolder`. Covered.
   - The integration tests (`newdeps_integration_test.go`, `newdeps_conditions_integration_test.go`) call `NewDeps` but never `Lock`, and assert nothing about the pusher directory. Nothing is forced there. Covered.

2. **`Run` and the pusher verb now take over from a stalled holder instead of always exiting.**
   - `Run` doc (`run.go:265-268`), package doc (`runpusher/doc.go`) and the `pusher` verb help (`loomcli/pusher.go:44-45`) are all updated. Covered.
   - `pattern/PATTERN-pair-remote.md:23` still says "Every detached push spawn starts the pusher of its target, or leaves the commit to the one running." A start can now end the running pusher. Not covered: see finding F2.
   - `PATTERN-child-processes` "Run process owner": the holder is ended through `runproc.EndRecord`, one of the allowed end verbs, under `HubOwner`. That matches how both spawn paths register a pusher (`runpusher/start.go:295`, `fabricengine/spawn.go:85`). Covered; nothing for it to change.
   - `PATTERN.md` entry `PATTERN-pair-remote`: its one-line summary is unaffected.

3. **`Start` / `StartIfAhead` treat a stalled holder's lock as free.**
   - `Start` doc (`start.go:69-71`) is updated, and "Two racing starts may both spawn: the loser exits at the lock" still holds.
   - Callers: `beamcli/dobbydeps.go:361,400` use `LockPath` only as the episode key, which is unchanged.
   - `TestStart` gains a row. Covered.

4. **New holder record `<target>.holder.json`, with its state lock `<target>.holder.json.lock`, in the pusher directory.**
   - `lymdirs.PusherDirName` doc (`internal/lymdirs/dirs.go:114-115`) and the `lymdirs` package doc (`internal/lymdirs/doc.go:27`) still say the directory holds only the pusher locks, one per target. Not covered: see finding F1.
   - `PATTERN-lym-files`: the file sits under the `lymdirs`-named directory, `holderSuffix` is one named constant, and it is written through `internal/state` (also `PATTERN-tolerant-records`). Covered.
   - No other code reads or lists the pusher directory; the only `LockPath` callers outside `runpusher` are in `beamcli/dobbydeps.go`. Covered.

5. **`pusherLockSuffix` constant replaces the `".lock"` literal in `LockPath`.** It keeps the same path, so no caller is affected. Covered.

6. **Commit messages and departures.** The range is one commit, 0345f1ee3. It carries no `Pattern-Departure:` trailer, so there is nothing to judge under that rule. No PATTERN changes are declared, so "Declared PATTERN changes landed" raises nothing. The `Root-Cause:` trailer belongs to the root-cause bullet, which this lens does not own.

7. **Stencil wording.** The diff changes no stencil.

**Findings**

- **F1** — severity LOW, class `consistency`, location `internal/lymdirs/dirs.go:114`.
  - Summary: the `PusherDirName` doc, and the `lymdirs` package doc at `internal/lymdirs/doc.go:27`, say the pusher directory holds only the pusher locks, one per target. The diff now also writes each holder's pid record and that record's state lock there.
  - Evidence: `internal/lymdirs/dirs.go:114-115`, `internal/lymdirs/doc.go:27`, `internal/runpusher/holder.go`: `holderPath` and `lockAsHolder`.
  - Fix: name the holder records in both docs.

- **F2** — severity LOW, class `consistency`, location `pattern/PATTERN-pair-remote.md:23`.
  - Summary: the background still says a detached push spawn "starts the pusher of its target, or leaves the commit to the one running". Under the diff, a start over a holder whose owed attempt is an hour past due ends that holder and takes the lock.
  - Evidence: `pattern/PATTERN-pair-remote.md:23`, `internal/runpusher/start.go:222-228`, `internal/runpusher/holder.go`: `lockOrTakeOver`.
  - Fix: add the takeover from a stalled holder to that bullet.

Throwaway repositories created: none.

Tool calls:
1. grep for `PusherDirName`, `NewDeps` and `Deps{` builders and for docs on the pusher lock: the manifest held no callers outside `runpusher`.
2. Read `beamcli/dobbydeps.go` near `settleRefusedParent`, the `lymdirs` docs and the pusher lines of `PATTERN-pair-remote`: needed for those `NewDeps` callers and for the directory and rule docs.
3. Read `PATTERN-pair-remote.md:18-48`, `newdeps_integration_test.go` and grepped the `LockPath` callers: needed for the background's pusher text, the real `NewDeps` tests and the users of the lock path.
4. Read that call's saved output, trimmed: the output was too large to show inline.
