```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering callers, tests, docs, rule documents and commit messages affected by each change.

**Per change, the set found:**

- **`ParentDeps.RunLanding` (new seam)**
  - Set: `parentSeams` fills it (`internal/runpusher/parentseams.go:267`), and `parent_settle_test.go:77` sets it in its fake.
  - The fakes in `run_test.go:610` and `:634` don't set it. Both seed `LandingCommits` returning nil, so `unrecordedBlockers` never reaches `RunLanding`. No nil call is reachable. Covered.
- **`blocker.landing`, `refusal.awaited`, `hold` and `merge`**
  - Set: `decideParentPush` and `holdWholeParentPush` (`parent.go:663`, `:688`), `pushParent` (`:621`), `settleParent` (`:773`) and `SettleRefused` (`:805`).
  - `SettleRefused` only uses `settleLandings`/`payOwedSteps`, which never add awaited causes. Its `held.standing()` gate is unchanged and still correct.
  - `parent_decide_test.go` asserts only `held.reasons` and `held.waysForward`. Its blockers carry `landing: false`, so the change leaves those assertions true. Covered.
- **`settleParent` now returns an owed retry for awaited causes**
  - Set: `attemptPush` (`run.go:819`), the `Owed` classifier (`run.go:195`), `recordAttempt` (`run.go:639`) and `owedStreak.note`.
  - Also dobby's `owedLine` (`dobbyengine/pushsummary.go:215`), which shows `LastFailure` as "retried after its last failure", not as a refusal.
  - The retry wakes on the push-now mark through `waitForWake`. Covered.
- **Unrecorded reason text** (`unrecordedReasonFormat`, `unrecordedReason`)
  - Unchanged. `clearRecordedGap` still parses only recorded refusals. Covered.
- **The refusal's way forward** (`lym loom resume` or rebase)
  - Unchanged text, now raised only for halted or dead-driver runs.
  - `PushBeam`'s own unrecorded-landing refusal (`beamcli/deps_integration_test.go:76-80`) goes through another path with its own way forward. Not affected.
- **Package doc** (`internal/runpusher/doc.go:119-121`): updated in the diff. Covered.
- **Other descriptions of the unrecorded-landing hold**
  - `pairteardown/doc.go:59` and `pairteardown/landingstands.go:60` describe pair teardown's own hold, not the parent push. Not affected.
  - `landingshed/finalize_handoff.go:27` and `loomcli/landingdeps.go:1078` describe the landing record, whose order the doc comments rely on (records commit, then `RecordLanding`). Consistent.
- **Rule documents**
  - PATTERN entries touching this: `PATTERN-pair-remote`, `PATTERN-landing`, `PATTERN-run-fsm`, `PATTERN-owner-machine`. None describes the unrecorded-landing refusal or its notice, so none goes stale.
  - The directive declares no PATTERN changes, and the diff edits no `PATTERN.md`.
  - `docs/overview.md` doesn't describe the parent push's held-back record (its only `held_back` hit is about `notice_held_back`). No stencil or spec names the refusal. Covered.
- **Commit messages**
  - `53676cd` carries `Root-Cause:` naming `unrecordedBlockers`' conversion of every unrecorded commit into a recorded refusal. The diff changes exactly that.
  - `5fa5185` carries no trailer and needs none, since one commit in the range carries it.
  - There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and no existing test assertion is loosened. Covered.

**Findings:** none. Every member of the affected set is either updated by the diff or stays correct under it.

**Tool calls:**
1. `grep` for "unrecorded landing" and "records its landing" across the repository, to find docs and stencils describing the refusal; the manifest held only runpusher.
2. `grep` of the hits in landingshed, pairteardown, loomcli and beamcli, plus PATTERN backgrounds; needed to judge whether each still holds.
3. Read `beamcli/deps_integration_test.go:30-85`, to see whether `PushBeam`'s unrecorded-commit refusal goes through the changed path.
4. `grep` of rule docs and stencils for held-back push wording; the manifest held none.
5. `grep` of `docs/overview.md` around its `held_back` hit, to confirm it's unrelated.

I created no throwaway repositories.
