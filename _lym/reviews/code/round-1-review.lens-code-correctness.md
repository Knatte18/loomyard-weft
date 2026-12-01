```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff changes, I ran one concrete case through it.

**Per function or branch, the case run and the verdict**
- `beamsetting.PullRequestValues`: a value of merge-in at a worktree, local or run_settings layer is refused with `[review off trail]`. Correct.
- `dobbyengine.LookupPullRequest` / `isBeamMergeTask`, board chain:
  - `[b-merge-in-2 (Entry, MergeTask), b (beam, Entry false), prime (Name "")]` answers merge-in. Correct.
  - A top-level task `x-merge-in` gives `[x, prime]`. `primePlace` has an empty Name (`hubgeom/tasksetting.go:135`), so it reads its setting. Correct.
  - A merge task in a grouping project (`Entry` true) reads its setting. Correct.
- `isBeamMergeTask`, chain from `parentOfChain`: head `t-merge-in` is not on the board and its parent worktree is a task pair. That place has `Entry` false and a Name set, so it is taken for a beam and answers merge-in. Wrong in this edge (F4).
- `hubgeom.TaskSettingChainFromBoard` / `parentOfChain` MergeTask mark: a slug with and without the suffix. Correct.
- `ReinterpretPullRequestMergeIn`:
  - merge-in in the worktree file only, local file only, both, and a file that cannot be read. Each is flagged or skipped as documented, and the hub bytes come back unchanged. Correct.
  - A merge task's own worktree, whose local file an older Seed-Child wrote with merge-in: flagged with a way forward to set review, off or trail. That is harmless, since the lookup short-circuits. Correct.
- `CarryBeamTaskSettings`: merge-in is deleted before the carry. Correct.
- Board `run_settings` holding merge-in, on a merge task filed by the previous binary and still open:
  - `PrepareRunSettings` → `checkLocalDocument` → `CheckLocalValues` now refuses it (`configreg/runsettings.go:228`, `dobbyengine/config.go:256-271`).
  - Seed-Child (`battenshed/seamchild.go:152`) and `battencli`/`boardcli` run settings refuse that entry.
  - No walk strips the value from the board or flags it. Wrong (F2).
- `judgeReadyLanding` under review:
  - No pull request recorded, commits present, GitHub origin: `prOpen` runs, the record is re-read, then `judgeRecordedPullRequest`. Correct.
  - No commits: no pull request, and `judgeNoPullRequest` passes. Correct.
  - Origin missing a fact with rules required: `ResolvePullRequest` halts, and the refusal names the fact. Correct.
  - `prOpen` refused by `judgeOpenable` (conflicts) or by `judgeLandOwners`: the error is wrapped, but its way forward ends at `lym beam pr open &lt;slug&gt;` and never says to run `lym beam ready` again (F3).
- `openForReview` with a recorded pull request:
  - At the beam's head: no call. Correct.
  - Behind the head and open: `prUpdate` pushes, edits, re-reads the record, then `judgeRecordedPullRequest`. Correct.
  - Behind the head and merged or closed: `prUpdate` pushes the beam and rewrites the title and body of the merged or closed pull request, then `judgeRecordedPullRequest` refuses. It mutates GitHub before a refusal it could have given first (F5).
- `judgeRecordedPullRequest`, review, open, at the head:
  - blocked and not a draft: passes. Correct.
  - blocked and a draft: refused, naming `pr update`. Correct.
  - Under trail, blocked: refused as before. Correct.
- `reviewWait`:
  - trail: "". review with no record: "". Origin missing: "". API nil: error. Status error: error.
  - Open, approved at the head with no change requested: "".
  - Approved at an older head, a change requested, or closed: URL.
  - merged: "".
  - All correct as documented.
- `beamLandReading`: `hubLandDeps` sets `PullRequestMode`, `PullRequestSide`, `BeamHead` and `Landing` (`deps.go:261-410`), so the dobby hits no nil seam. Correct.
- `landBeam`:
  - awaiting, awaiting, passing: one notice, then one Land. Correct.
  - A Notice failure records nothing and retries. Correct.
  - Land fails after a `ReviewWait`: a refusal is posted with `Refused`. Correct.
  - A closed episode (Land already asked, `Refused` and `ReviewWait` false) followed by an awaiting reading: wrong (F1).
- `recordLand` / `postLandNotice` with a `LandState` value: `At` is stamped and the pointer is to a local copy. Correct.
- `mergeParent`: no beam block in `run_settings`, and the `beamsetting` and `dobbyengine` imports are dropped. Correct.

**Findings**

F1 — MEDIUM, design, `internal/dobbyengine/land.go:52-57`. The AwaitsReview check runs before the closed-episode check, so an awaiting reading after the landing was already asked reopens the episode.
- Case: Land was asked (`record.Land` = {Refused false, ReviewWait false}), and Beam-Await or Finalize is landing. Finalize merges the parent into the beam again and pushes. The standing approval no longer covers the new head, so `reviewWait` returns the URL.
- `landBeam` then posts the notice "it waits at its pull request ... for the operator's review" and records `ReviewWait:true`, while Finalize is merging that pull request at once.
- On the next passing reading it calls `d.deps.Land()` a second time. That breaks the `recordLand` contract that a closed episode is never acted on again (`land.go` recordLand doc, lines 101-103).
- Fix: skip the awaiting branch when `record.Land` is a closed episode (`record.Land != nil &amp;&amp; !Refused &amp;&amp; !ReviewWait`).

F2 — MEDIUM, design, `internal/dobbyengine/config.go:256-271` with `internal/configreg/runsettings.go:228`. An open merge task filed before this change still holds `run_settings` `beam.pull_request: merge-in`.
- That entry is written by `mergeParent` in the previous binary.
- `PrepareRunSettings` now refuses it through `CheckLocalValues`, so the task's Seed-Child (`battenshed/seamchild.go:152`) fails.
- No reconcile step strips the value from the board or reports it. The carry and the new reinterpretation cover only worktree files.
- Fix: drop merge-in from a beam merge task's `run_settings` in the reconcile walk, or have `CheckLocalValues` admit it on the walk's rename path, and report it.

F3 — LOW, consistency, `internal/beamcli/land.go:265-283` (`openForReview`). Refusals from `prOpen` and `prUpdate` come back wrapped as "lym beam ready: open the beam's pull request ...: lym beam pr open: ...".
- Their way forward ends "then `lym beam pr open &lt;slug&gt;`" (for example `judgeOpenable`, `judgeLandOwners` at `land.go:552`/`:568`).
- It never says to run `lym beam ready` again, so the ready flag is left unset with no named step to set it.

F4 — LOW, design, `internal/dobbyengine/tasksetting.go:94-100` (`isBeamMergeTask`). On a chain built by `parentOfChain`, every non-head place has `Entry` false (`hubgeom/tasksetting.go:100`).
- So the head of a merge-suffixed slug that the board lacks, and whose parent worktree is a task pair rather than a beam, is judged a beam's merge task and lands by a true merge.
- "Not an entry and named" does not identify a beam on that path.

F5 — LOW, design, `internal/beamcli/land.go:259-264`. When the recorded pull request is merged or closed and its pushed head is not the beam's head, `openForReview` calls `prUpdate`.
- `prUpdate` pushes the beam branch and edits the title and body of the merged or closed pull request (`pr.go:156-200`).
- Only then does `judgeRecordedPullRequest` refuse it as closed, or as merged without beam commits.
- GitHub is changed before a refusal the verb could give first.

**Tool calls**
1. `hubgeom` `primePlace`, the `hubLandDeps` fields, `judgeLandOwners` and `CheckLocalValues`: the manifest lacked the prime place's Name, the dobby deps wiring, the owner refusal text and the run_settings check.
2. Callers of `CheckValues` and the renaming walk: to learn whether a `run_settings` merge-in is checked anywhere or rewritten.
3. `configreg/runsettings.go` around `checkLocalDocument` and the callers of `PrepareRunSettings`: to confirm Seed-Child runs that check.
4. The `hubLandDeps` field list: to confirm `reviewWait`'s seams are wired in the dobby process.

I created no throwaway repositories.
