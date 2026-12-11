---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/boltrealign.go#GatherRealignFacts
    summary: A head that descends from no reflog value costs one git merge-base process per distinct value, unbounded, under the board write lock and push lock on every pull and reconcile
    fix: "Answer which values the head holds in one read instead of one IsAncestor per value. Replace RealignReads.IsAncestor's use in the value loop with a new callback, such as `Ancestors func(head string) (map[string]bool, error)`, that lists every commit reachable from head once; pick the first of values, newest first, that the set holds; keep IsAncestor for the one LastHeld-versus-originTip probe. In internal/fabricengine/boltrealign.go#readBoltRealign wire it to a gitrepo read that runs one `git rev-list <head>`; add that method's name to gitrepoPinnedRunBoundMethods in cmd/lym/gitrepoboundary_test.go. Unverified: whether gitrepo already holds a method that lists every ancestor of a tip (FirstParentSHAs lists the first-parent chain only, which misses a value reached through a second parent). Update TestRealignVerdict's fake reads to supply the new callback."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabricengine/broadreconcile_test.go#TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin
    summary: No engine test drives a realign over a real repository; the base-handed replay read, the full-reflog read with push entries, and the move under the locks are untested, though a break moves or rewrites the board branch
    fix: "Extend the broad reconcile flow test TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin (internal/fabricengine/broadreconcile_test.go:81) with one squashed-origin Bolt case: give origin's board branch a rewritten history that holds the twin of the Bolt's tip (same tree, message, author and dates, as `git commit-tree` with GIT_AUTHOR_DATE and GIT_COMMITTER_DATE set builds), add one local board commit past that tip, push from the Bolt once so its tracking reflog holds an `update by push` entry, then run ReconcileOrigin and assert the board branch ends on origin's tip plus the replayed commit and that no set-aside tag was written. Unverified: that this test's hub fixture builds a Bolt store whose tracking ref keeps a reflog, and that TestEngineTests_StayWithinTheBuilderCallCap leaves room for the extra gitkit calls; if either fails, extend TestPull_FastForwardsBothSidesAndHandlesARewrittenOrigin (internal/fabricengine/broadsync_test.go:176) instead."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/originreconcilemoves.go#readOriginEnded
    summary: For a Bolt the realign verdict places, the ended-set candidates come from Realign.Local read at judge time, while head is read again here, so a board commit written between the two reads is left out of the candidates
    fix: "In readOriginEnded, when fabriccore.RealignBase(judged[i].Realign) is non-empty, compute `ahead, err = repo.CommitsNotIn(head, fabriccore.RealignBase(judged[i].Realign))` from the head just read, instead of taking judged[i].Realign.Local; keep the CommitsNotIn(head, outcomes[i].OriginHead) branch for every other target."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/boltrealign.go#GatherRealignFacts
    summary: A Bolt the verdict keeps diverged (a rollback, or an absent Bolt past the window) re-reads both whole first-parent chains with every message on every later pull and reconcile, under the board write lock
    fix: "Read the Twin and Folded facts only when they can change the verdict: when Head equals LastHeld, read both; when Head is past LastHeld, read only the twin, and stop the origin-chain walk at the first twin found. Concretely, in GatherRealignFacts skip `facts.Folded = ChainFoldsDay(...)` when head != LastHeld, since RealignVerdict reads Folded only for a head at LastHeld, and keep LastHeldDay's read for the Folded case alone. The keep-diverged case where head equals LastHeld still reads both chains; name that remaining cost in GatherRealignFacts' doc comment."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabriccore/originjudge_test.go:133
    summary: The new TestOriginJudge row ABoltBranchTheRealignVerdictMovesNeedsReplay duplicates ABoltBranchNeitherSideContains, since JudgeBranch's existing Repo != RepoCode fallthrough already gives a diverged Bolt needs_replay, so the row passes with the new case removed
    fix: "Delete the row ABoltBranchTheRealignVerdictMovesNeedsReplay from TestOriginJudge in internal/fabriccore/originjudge_test.go; ABoltBranchNeitherSideContains already pins the needs_replay state for a Bolt neither side contains. Keep the JudgeBranch case, which the task asks for."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccore/action.go:232
    summary: The Action.Base doc still names only the merge base a by-entry apply reads at, while the diff also sets Base on records_replay as the last-held tip a realign counts its local commits from
    fix: "Reword the doc above Before and Base in internal/fabriccore/action.go so Base names both uses: the merge base a by-entry apply reads its base at, and, on a board records_replay, the commit a realign counts and applies the local commits from."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:63
    summary: The change description says a Bolt whose tracking ref keeps no reflog fails the realign read, but git prints nothing and exits 0 for such a ref, so the values come back empty and the Bolt keeps the ordinary path
    fix: "Replace the bullet at _lym/landing/summary.md:63-64 with: A Bolt whose tracking ref keeps no reflog reads no values, so the realign verdict keeps the ordinary path. The board stores are non-bare clones, where `core.logAllRefUpdates` defaults to true."
---

### [MEDIUM] Unbounded ancestry probes when the head holds no reflog value

**Location:** `internal/fabriccore/boltrealign.go#GatherRealignFacts`, wired at `internal/fabricengine/boltrealign.go:23-30`.

**Issue:** The value loop calls `reads.IsAncestor(value, head)` for each distinct reflog value until one is held.
`repo.Reflog` returns every entry, and the record measured 20,036 entries on the live Bolt.
When the head descends from none of them, every value is probed with its own `git merge-base --is-ancestor` over a history of about 45k commits.
D6 names one such case: a Bolt whose last-held entry git expired keeps the diverged path, and every later fetch adds a value the head does not hold.
That Bolt then repeats thousands of git processes on every pull and reconcile, under the board write lock and the push lock.

### [MEDIUM] No engine flow test drives a realign

**Location:** `internal/fabricengine/broadreconcile_test.go#TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin`

**Issue:** The diff adds no test in `internal/fabricengine`.
The tier0 rows test `GatherRealignFacts` over a fake history and `BoltPullRule` over made-up facts.
No test covers `readAhead`'s base branch, the reflog read with its `update by push` entries, `judgeBoltRealign`'s tracking-ref choice, the zero-commit `reset --keep` move, or the three engine paths.
A break in any of them would leave a board branch wrongly moved or replayed, so the change guards something critical.
PATTERN-fabric-core asks that a new effect extend its family's broad engine test.
The rubric caps a missing test at MEDIUM.

### [LOW] Ended-set candidates for a realigned Bolt use judge-time commits

**Location:** `internal/fabricengine/originreconcilemoves.go#readOriginEnded`

**Issue:** `ahead := judged[i].Realign.Local` was read in `judgeBranch`, which held the remote-refs lock but not the board write lock.
`head` is read again just above with `CurrentSHA`.
A board commit made between the two reads is left out of the candidates.
Its run is then not in the ended set, so the replay re-applies it instead of setting it aside.
The ordinary path still computes `ahead` from the current head.

### [LOW] Kept-diverged Bolts re-read both whole chains on every pull

**Location:** `internal/fabriccore/boltrealign.go#GatherRealignFacts`

**Issue:** Once origin's tip does not descend from the last-held tip, the function reads both first-parent chains, every message included, and computes all of Twin, Folded and LastHeldDay.
That happens whatever the verdict.
For a rollback or an absent Bolt the verdict keeps the diverged path, and that path repeats on every pull until the operator acts.
`RealignVerdict` reads Folded only when the head is at the last-held tip, so a head past it pays for the folded read for nothing.

### [LOW] Redundant JudgeBranch test row

**Location:** `internal/fabriccore/originjudge_test.go:133`

**Issue:** `judgeBranch` reads realign facts only for a Bolt that is neither behind nor ahead.
`JudgeBranch` already gives such a Bolt `needs_replay` through its `facts.Repo != fabriclayout.RepoCode` case.
So the new case changes no outcome, and the new row passes with it removed.
The row duplicates `ABoltBranchNeitherSideContains`.

### [LOW] Action.Base doc names only one of its two uses

**Location:** `internal/fabriccore/action.go:232`

**Issue:** The doc reads "Base the merge base it reads its base at", about a by-entry apply.
`BoltPullRule` now sets `Base` on `ActionRecordsReplay`, and `replayBoardCheckout` reads it there as the realign's last-held tip.

### [LOW] Change description misstates the no-reflog case

**Location:** `_lym/landing/summary.md:63`

**Issue:** The bullet says such a Bolt "fails the realign read rather than guessing".
The code-correctness fork checked git's behaviour in a throwaway repository: `git reflog show <ref>` on a ref with no reflog prints nothing and exits 0.
`Reflog` then returns no entries, `GatherRealignFacts` finds no last-held tip, and the verdict keeps the ordinary path.
The behaviour is safe; the claim is wrong.

## Rejected

- The change description says "The daily squash builds its fold rule on these functions." The rubric's tooling-names check covers a board task named by name. This sentence describes a later feature without naming a task, so it is not flagged.
- The `two-way` merge-danger door: the diff changes no record or board format, no config meaning, and deletes no data. It pushes only through the retry that pushed before. `two-way` and `fabric` hold.
- PATTERN-fabric-core and the injected reads in `GatherRealignFacts`: fabriccore runs no git itself. The engine hands it git-backed callbacks, the same shape `ClassifyRewrite` takes in `internal/fabricengine/reflog.go`. Not a violation.
- PATTERN-single-repo-hub and the tracking ref `originRefPrefix+branch`: the records store's fetch refspec maps `refs/lym/heads/*` onto `refs/remotes/origin/*`, and nothing spells `refs/lym/`.
- Scope: every change traces to the amended board entry's goal points, and each point is built. The reflog expiry is excluded by the entry.
