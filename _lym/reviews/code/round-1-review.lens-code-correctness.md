```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each changed function and branch in the Ahead-Check row, the board's `ahead_of` field and the fabric snapshot read, with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`aheadCheck.Call`, entry**
  - Cancelled context: `entryErr` returns the error. Correct.
- **`startOver` with a record that holds a verdict**
  - `SetAheadOf(nil)` fails because the origin fetch fails (`ErrOwnerOriginUnreachable`): the record, verdict file and snapshots are already removed, so the next call reads no record and never retries the clear. **Wrong** (F1).
  - `removeRecord` fails: it returns an error, the record still holds its verdict, and the next call retries. Correct.
  - A corrupt record: hard error. Acceptable, since Go writes the record.
- **`startOver`, other records**
  - No record, or a record holding only `first_yield`: kept and returned. Correct.
- **`Call`, every dependency landed**
  - `removeRecord`, then Done, with no mark write. Correct only while the board's mark already matches; after F1 the stale mark stays (F1).
- **`Call`, not-planned branch**
  - `{a Planned, b not planned, c Landed}`: reasons are a=not judged and b=not planned, `tips` is nil and SourceTip is empty. Correct.
- **`takeSnapshots`, unreadable tip**
  - The second dependency is unreadable after the first was written: Stuck with the way forward, and the partial snapshots are cleared by the next call's RemoveAll. Correct.
  - A non-sentinel Snapshot error: hard error. Correct.
- **`takeSnapshots` with a check session still live from an interrupted pass**
  - The snapshots are removed and rewritten under the running session. The record then gets the new tips while the verdict may have been judged on the old files. If the new snapshot is unapproved, or a dependency is no longer planned, the pass yields or writes a verdict while the old session keeps running with nobody waiting on it. **Questionable** (F5).
- **`writeSnapshot`**
  - Empty Plan map: not approved. Correct.
  - Plan whose `ParsePlan` returns an error: the error is swallowed as "not approved". The run yields for `snapshot_wait_min`, then records the reason "snapshot plan not approved" for a plan that may be approved but unparseable. **Misreported** (F4).
  - Nil Record: no record file is written, yet the stencil tells the session to read it. Minor; no finding.
- **`awaitApproval`**
  - First yield: `first_yield` is set to now, then Yield. Correct.
  - now − first = 59m: Yield. At exactly the wait: the wait verdict. A clock that runs backwards: Yield. All correct.
  - SnapshotWait error: hard error, and the message names its way forward. Correct.
  - All dependencies approved on a later pass: the session runs and `writeVerdict` keeps `first_yield`. Correct.
- **`writeVerdict`**
  - `UpdatePlanAhead` succeeds, then `SetAheadOf` fails: error. The next call removes the verdict record and runs a fresh session. It converges, but re-runs the session.
  - `SetAheadOf` refused because the entry has no run status: the same sequence repeats on every resume, re-running the session each time. Only reachable when the board's status mirror failed. LOW, not filed.
- **Session outcome**
  - Session returns Stuck: passed through, and the record is untouched. Correct.
  - Session Done with a stale verdict file from an interrupted pass: the MultiLLM producer's fresh path archives stale outputs before it spawns (`internal/shedadapters/multillm.go:139`), so an old verdict is never reused. Correct.
- **`ParseAheadVerdict`**
  - Empty input: EOF is refused.
  - `reasons: {a: }`: refused as having no reason.
  - An extra key: refused.
  - A reason for a slug with no snapshot: refused.
  - All correct.
- **`snapshotSlugs` and `NewAheadVerdictGate`**
  - Absent directory: none. Missing verdict file: findings. Listing error: gate error. All correct.
- **`aheadCheckEntry`**
  - nil `env.Now`: `p.now` falls back to `time.Now`. Correct.
  - A Config key that names no setting: refused. Correct.
- **`aheadCheckModel`**
  - nil, `""` or `[]any{}` as the fallback: refused. A fallback list whose first entry is a string: taken. Correct.
- **`aheadSnapshotWait`**
  - 1.5, nil and `"soon"`: refused. 0: refused. 60: one hour. Correct.
- **`Store.SetAheadOf`**
  - nil on an entry that holds none: no change.
  - `[b a b]`: stored as `[a b]`.
  - A non-empty list on a `done` entry: refused.
  - All correct.
- **`writePushed` when nothing changes**
  - `write` returns nil and nothing is committed. The fetch still runs first, so an offline no-op clear returns `ErrOwnerOriginUnreachable`. Correct as documented.
- **`SetStatusPushed` refactor**
  - Same behaviour, and the refusal text for a status write is unchanged. Correct.
- **`clearEndedRunFacts` and `normalizeTask`, through `SetStatus`, `ApplyPatch` and replay's `changeEntry`/`addEntry`**
  - A nil, `done` or `draft` status clears `ahead_of`; `paused · X` keeps it. Correct.
- **`renameSlug` over `AheadOf`**
  - The rename replaces the slug in place, so the list may no longer be sorted. A later `SetAheadOf` with the same set then sees a change and rewrites it. Harmless; not filed.
- **`Prune` and `removeEntry`**
  - A pruned or removed slug is stripped from every entry's `ahead_of`. Correct.
- **`aheadText`, `atCell` and `metaLine`**
  - nil `ahead_of`: no text. Producer Ahead-Await: "parked". Any other producer: "plans". Correct.
- **`countsAsPlanned` and `PastPlanApproval`**
  - jacquard at Code-Burler-Review: the walk starts at Plan-Bouncer's `on_done` (Drift-Await) and runs Drift-Expect, Webster, Parent-Align, Drift-Verify, Code-Bouncer, Drift-Recheck, Describe, PR-Review, Finalize, Friction-Reflect. Code-Burler-Review and Code-Burler-Fix are never on it, so the result is false. **Wrong** (F2).
  - A dependency whose entry has no recipe field: judged against tapestry. **Wrong** (F3).
  - Status nil: not planned. Correct.
- **`pairRecordsTip`**
  - Pair worktree present with the local records branch absent: wrapped as unreadable, so Stuck. Correct.
  - Pair worktree present but `git worktree list` fails, or `pairTaskBranchLocal` errors: returned unwrapped, so a hard error where D2 asks for Stuck. **Wrong** (F6).
  - Origin branch absent, origin unreachable, or the fetch fails: wrapped. Correct.
- **`aheadSnapshot` filter**
  - Only top-level plan files are kept, keyed `00-overview.md` and `NN-slug.md`. That matches what `ParsePlanFrom` reads. Correct.

**Findings**

1. **F1 — BLOCKING, design**
   - Location: `internal/loomshed/aheadcheck.go:328-343` (`startOver`), with `:281-286`.
   - Summary: `startOver` removes the verdict record before it clears the board mark. When the clear fails, the next call finds no record and never clears again. On the every-dependency-landed path the row is then Done with a stale `ahead_of`.
   - Why it matters:
     - D2 and D9 require the clear on entry, and the record and the board stop matching.
     - `countsAsPlanned` reads `len(AheadOf) &gt; 0` (`internal/loomcli/aheadwiring.go:1408`), so every task that depends on this run then judges it "not planned" for the rest of the run.
   - Trigger: `SetAheadOf` returns `ErrOwnerOriginUnreachable` when the Bolt fetch fails (`internal/boardengine/board.go` `writePushed`; `internal/fabricengine/bolt.go:203-213`).
   - Fix: clear the mark (`SetAheadOf(nil)`) before `removeRecord`. A failed removal then leaves the verdict record in place, so the next call retries both.
2. **F2 — MEDIUM, design**
   - Location: `internal/loomrecipe/names.go` `PastPlanApproval` (diff lines 720-741).
   - Summary: the walk follows `on_done` only, so a dependency standing in its Code-Review ring (Code-Burler-Review, Code-Burler-Fix) reads as not past plan approval. That is well past approval, yet B gets the verdict wait with the reason "dependency no longer counts as planned" and no session.
   - Evidence: `contracts/recipes/jacquard-recipe.yaml:372-376,420-427,479-486`. Code-Bouncer's `on_stuck` ring is reached only through `on_stuck`.
   - Gap: `TestPastPlanApproval` has no ring-row case.
   - Fix: also take the `on_stuck` ring rows of every segment whose Bouncer lies on the post-approval path, leaving out only the Plan-Review segment. Add rows for Code-Burler-Review and Code-Burler-Fix.
3. **F3 — LOW, design**
   - Location: `internal/loomcli/aheadwiring.go:1415` (`countsAsPlanned` → `peerRecipe(nil, dependency)`).
   - Summary: a dependency whose entry has no recipe field runs `board.default_recipe`, which is `darn` by default (`internal/boardengine/template.yaml:3`). `peerRecipe` instead maps it to tapestry (`internal/loomcli/peers.go:263-265`).
   - Effect: a darn run at Drift-Await, Code-Bouncer, Describe, PR-Review or Finalize counts as planned. Darn writes no plan, so its snapshot has none and B yields for `snapshot_wait_min`, then waits with the wrong reason "snapshot plan not approved". Under the darn recipe it would get the wait verdict at once.
   - Evidence: `contracts/recipes/darn-recipe.yaml:88-318` shares those row names.
   - Fix: resolve an empty recipe through the board's `default_recipe`.
4. **F4 — LOW, design**
   - Location: `internal/loomshed/aheadcheck.go:411-414` (`writeSnapshot`).
   - Summary: a `planparser.ParsePlan` error is swallowed and treated as "not approved". An approved plan that fails to parse yields for the full wait and is recorded as "snapshot plan not approved", with the parse fault never reported.
   - Fix: return the parse error, or read only the overview's `approved` flag.
5. **F5 — LOW, design**
   - Location: `internal/loomshed/aheadcheck.go:299-308` (`takeSnapshots` runs before `session.Call`), with `internal/loomshed/interruptpolicy.go` (Reinvoke).
   - Summary: on a reinvoke with a check session still live, the snapshots are removed and rewritten under the running session. The record can get tips the verdict was not judged on.
   - Further effect: if the fresh snapshot now yields, or a dependency is no longer planned, the pass ends while the live session runs on with nobody waiting on it.
   - Evidence: `internal/shedadapters/multillm.go:117-127` resumes a live chair only inside `session.Call`.
6. **F6 — LOW, design**
   - Location: `internal/fabricengine/recordsreads.go` `pairRecordsTip` (diff lines 1743-1747).
   - Summary: when the pair's worktree path exists but `pairTaskBranchLocal` fails (for example a failed `git worktree list` on a broken or half-removed worktree), the error is not wrapped in `ErrRecordsTipUnreadable`. The row then fails with a plain error, not the Stuck with a way forward that D2 asks for.
   - Fix: wrap it, as the other unreadable-tip branches are.

Outside my lens: `FetchWithArgs` in `pairRecordsTip` is not taken under the remote-refs lock that `PATTERN-gitrepo-client-boundary` asks for. That belongs to the affected-set lens.

Tool calls:
1. `internal/fabricengine/bolt.go` `CommitWritten`/`PullThenCommitWritten` and `boardengine.pushOwnerCommit`: my context lacked how a write with no change and a failed fetch behave for `SetAheadOf`.
2. `darn-recipe.yaml` row names and `bolt.go` fetch-first lines: my context lacked darn's rows, which F3 needs.
