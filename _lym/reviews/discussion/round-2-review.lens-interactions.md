```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked every pair of decisions that act on the same state, then each criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 pull cap × D2 one status per side and phase × D3 gate "checks as today": **broken** (F-a).
- D1 records-side pull list × D2 "fetches its side at most once per phase" × D3 one runner per existing action kind: **broken** (F-b).
- D1 pull's fast-forward list × the core pull rule D5 keeps: **broken**, the reanchor commit is not on that path (F-a).
- D1 engine target × D1 fabric target × Open risks × Notes arithmetic: **broken** (F-c).
- D1 before side ("no engine production change but the lock-wait hook") × D7 hook extended to gitrepo's remote-refs lock: held. The engine can fire the hook with the lock path before it calls into gitrepo, so gitrepo needs no change.
- D1 counting run with per-call trace2 dirs × D7 tests, the non-parallel add case included: held.
- D1 detached child counted toward its call × D2 "a detached child reads its own snapshot": held.
- D2 re-read under a later lock × D1 pull cap: held. Pull asks only the PreLock and Origin phases (`internal/fabriccore/pull.go:264-393`), so no field is read again under a later lock.
- D2 in-process reads × the refStorage constraint: held.
- D2 hooks-path git read × D4 "only destroy.go and housekeeping.go run gitexec": held, because the read is a new gitrepo typed read.
- D3 ResetHard runner only in destroy.go × D4 "gitrepo.New only in the reader, the registry takes the reader's handles": held.
- D3 token store × D8 "mutation record entries kind for kind": held.
- D3 merging action kinds × D8 "refusal classes stay": held.
- D4 parsers into gitrepo × D7 "a moved parser takes no test unless no gitrepo test reaches it": held.
- D4 "engine reads gitexec error types" × D5 "the engine alone maps an error to its class": held.
- D6 doc.go cut × D10 PATTERN text × the PATTERN-code-conventions constraint: held.
- D7 "every other engine test goes" × the constraint that the builder cap holds at every card: held.
- D7 assertions on before-side names × D8 "message wording may change" × D9 "API stays": held.
- D7 × D10 Tests rewrite: held.
- D8, D9 criterion × the gitrepoPinnedRunBoundMethods constraint: held.

**Findings**

F-a — MEDIUM, design, `_lym/discussion/decision-record.md:45-48` (with D2 :76 and D3 :97-98)
- **Summary:** D1's 10-process list for pull's fast-forward case conflicts with D2 and D3, and with the core rule, in two ways.
  - D3 keeps the destruction gate checking dirtiness "as today". The code side's ResetHard therefore runs the gate's own live `git status --porcelain` beside the core's WarpDirty status. That is two statuses on one side in one phase, which breaks D2's "one `git status` per side and phase", and the second status is missing from the list of 10.
  - The list counts a reanchor commit, but the core runs one only on the rewrite path. On the fast-forward path it runs the reset alone.
- **Evidence:**
  - Gate: `internal/fabricengine/destroy.go:2187-2192` (`resetHardTo` calls `checkPathRequest`), `destroy.go:931-937` (`checkPathDirtiness` calls `worktreeDirty`), `internal/fabricengine/dirtiness.go:44-54` (runs `git status --porcelain`), `destroy.go:2667` (`dirtyScopeTracked`).
  - Core rule: `internal/fabriccore/pull.go:356-360` (fast-forward runs `reset` only) and `pull.go:397` (the reanchor runs only after the index rebuild on the rewrite path).
- **Fix:**
  - Either let D2 or D3 state that the gate's dirtiness probe reuses the same-phase status read, with its bound against PATTERN-fabric-core's "the core's action never replaces a probe made just before acting".
  - Or count the gate's status in D1's list and adjust the cap.
  - Either way, drop the reanchor commit from the fast-forward list, or define "pull's fast-forward case" as the case that runs it.

F-b — MEDIUM, design, `_lym/discussion/decision-record.md:72-73` (with D1 :46 and D3 :86-91)
- **Summary:** D2 bounds fetches only for field reads. Pull's records side reads FieldWeftFetch, which fetches, and then runs ActionWeftPull.
  - Today ActionWeftPull's runner is `gitrepo.Repo.Pull`, which runs `git pull --ff-only` and fetches from origin a second time.
  - D3 keeps one runner per existing action kind "for the same git effect". No decision turns that action into a local fast-forward.
  - So D2's once-per-phase fetch bound is outrun by an action runner. D1's records-side list ("a fetch, … a fast-forward") also rests on a change no decision makes.
- **Evidence:** `internal/fabricengine/pull.go:361-365` (the FieldWeftFetch read), `pull.go:585` and `pull.go:601-607` (ActionWeftPull calls `PullWeft`), `internal/fabricengine/recordsgit.go:269-273` (`f.records.Pull()`), `internal/gitrepo/pull.go:36-41` (`pull --ff-only` under the remote-refs lock).
- **Fix:** State in D2 or D3 that the records-side pull action becomes a local `merge --ff-only` against the fetched upstream, or something equivalent, so the phase's one fetch serves it. Alternatively, extend D2's bound to cover action runners that fetch.

F-c — MEDIUM, consistency, `_lym/discussion/decision-record.md:265-269` (with D1 :32-33 and Notes :309)
- **Summary:** The Open risk says the engine estimates (a 14.5k to 16.5k cut) leave the engine at 18.1k to 20.1k, above the 17,500 target. The Notes derive the fabric target purely from engine 17,500 + 20,101 + 0.6k + 1.5k.
  - So by the record's own figures, fabric lands at about 40.3k to 42.3k. That misses the <40,000 target and the entry's 40,442.
  - The Open risk names only the engine shortfall. The two D1 targets are both unsupported by the record's own sizing, and the risk is silent on the second.
- **Evidence:** `decision-record.md:266-267`, `decision-record.md:309`, and the measured other-fabric total of 20,101 (54,685 − 34,584).
- **Fix:** Name the sources that close the engine gap, or reset both targets to what the estimates reach. Extend the Open risk to the fabric target.

No throwaway repositories created.

Tool calls:
1. grep for `PullWeft` and FieldWeftFetch: my context lacked what the ActionWeftPull runner runs.
2. Read of `pull.go:355-375` and `gitrepo.Repo.Pull`: to confirm the weft fetch read and that `PullWeft` runs `git pull --ff-only`.
