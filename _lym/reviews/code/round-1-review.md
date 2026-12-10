---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way and the blast radius pushers, yet the diff pushes outward and changes the dobby's describer.
    fix: "In `_lym/landing/summary.md` under `## Merge danger`, change the door line to `**Door:** one-way` and the blast radius line to `**Blast radius:** dobby`. The door is one-way because the diff pushes outward. A root-driven beam's describer now records drafts through `rewriteDescription` (`internal/beamcli/dobbyagents.go` `beamDescribeDeps` Record, reused by `drivenDescriber`), which updates the beam's pull request on GitHub. The stencil seed now starts the board pusher, which pushes Bolt commits to origin. A revert of the landing commit undoes neither. The blast radius `pushers` leaves out the dobby's landing count and describe step (`internal/dobbyengine/tidy.go` `countLandings`, `internal/dobbyengine/describe.go` `describeStep`), which run in every dobby, the prime's included. `dobby` covers those and the prime dobby's restart of the pushers. Run `lym loom validate-description` on the edited file."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/pushsummary.go#owedLine
    summary: dobbyengine now imports fabriccore and fabriclayout for the board-sync text, which widens the seam test's import allowlist with no Loosened-Check trailer and contradicts the package doc's claim that it imports no fabric package.
    fix: "Take the board's way forward through the push summary's seams instead of a fabric import. Add a field to `PushSummaryDeps` in `internal/dobbyengine/pushsummary.go`, `BoardSync string`, documented as the step that pushes the board, shown on the board's no-pusher line. In `owedLine`, the `entry.LastAttempt.IsZero() && key == pushledger.BoardKey` case becomes `entry.LastAttempt.IsZero() && key == pushledger.BoardKey && d.deps.PushSummary.BoardSync != \"\"` and uses that field in place of the `fabriccore.PushStep` call. Then drop the `fabriccore` and `fabriclayout` imports from pushsummary.go and the two allowlist lines from `internal/dobbyengine/seam_enforcement_test.go`. In `internal/beamcli/dobbypushsummary.go` `hubPushSummary`, set `BoardSync: fabriccore.PushStep(fabriclayout.FailedPush{Repo: fabriclayout.RepoBolt}, nil)`; beamcli already imports fabric packages. In `internal/dobbyengine/pushsummary_test.go`, set `BoardSync` to the literal \"`lym board sync` from the prime worktree\" wherever the harness builds `PushSummaryDeps`. Unverified: where the harness builds it, since that file's setup was not read. The doc claim is at `internal/dobbyengine/doc.go:650`: the package imports no fabric or teardown package."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/tidy.go#countLandings
    summary: When the list of driven beams does not read, countLandings still marks each fresh landing counted, so a landing into a root-driven beam is never described, while the logged episode says its description waits.
    fix: "In `countLandings` (`internal/dobbyengine/tidy.go`), replace `driven, _ = d.drivenDescribed()` with a read that keeps `ok`. When `ok` is false, return from the `UpdateState` callback before the loop over `fresh`, leaving those slugs out of `CountedLandings`, so the next tick counts them once the list reads. Return nil so the tick goes on. That defers the tidy count of those landings by the same ticks, which is acceptable because the episode already logs the failure. Add a row to the new `TestDescribeStep` subtest in `internal/dobbyengine/describe_test.go` in which `DrivenBeams` fails on one step and reads on the next, and check that `r1` reaches `DrivenDescribes[\"r\"].Landed`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/runpusher/run.go#Run
    summary: The docs say a pusher exits at its next pass or wait end once its binary is replaced, but selfexec's Replaced reports true only on the second consecutive sighting, so the exit comes one read later.
    fix: "Reword the three places that state when the pusher exits. In `Run`'s doc comment (`internal/runpusher/run.go`), write: Once two reads in a row, at a pass or at the end of a wait, find the lym binary it started from replaced on disk, it returns. In `internal/runpusher/doc.go`, write: So does a lym binary that two reads in a row find replaced on disk, read at each pass and at the end of each wait. In `pattern/PATTERN-pair-remote.md`, write: A pusher exits once two reads in a row, at a pass or at the end of a wait, find its lym binary replaced on disk. Keep the rest of each sentence."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:625
    summary: The package doc still says the draft is checked and recorded through Deps.BeamDescribe, while a driven beam's draft goes through its DrivenDescribeDeps.Describe seams.
    fix: "In `internal/dobbyengine/doc.go` lines 625-626, name the beam's seams the way line 618 does for the pull request read. Write: Once the draft passes the beam's Findings seam, Deps.BeamDescribe.Findings for the own beam and DrivenDescribeDeps.Describe.Findings for a driven one, dobby ends the agent. Then: It records the draft through the beam's Record seam, which replaces the beam's description, commits it and updates the pull request."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:691
    summary: The push summary's package doc lists no attempt yet as a reason but not that the board's no-attempt line names the board sync as its way forward.
    fix: "In `internal/dobbyengine/doc.go` line 691, after `or no attempt yet`, add: , the board's naming the board sync as its way forward. Keep the line within the comment lint's width, breaking at the comma if needed."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/runpusher/run.go#Run
    summary: Board pushers of a build older than this fix never read their binary and keep the board lock past its deploy, so the orch keeps being woken until someone ends them by hand. The change description chooses that, and no ruling records it.
    fix: "Leave the code as it is and defer to the run's parent, which chooses between two options. Accept the one-time manual end of old-build pushers that summary.md's `To check by hand` section describes. Or file a board note for a task that ends a pusher whose process runs a replaced binary from outside, such as from the prime dobby's tick."
---

### [MEDIUM] Merge danger calls a change that pushes outward two-way

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The format spec makes the door one-way for anything pushed outward.
Through the new driven-beam describer, the dobby now rewrites a root-driven beam's pull request body on GitHub,
and the stencil seed now starts a board pusher that pushes to origin.
A revert of the landing commit undoes neither, so the door is one-way.
The blast radius `pushers` also leaves out the landing count and describe step, which the diff changes for every dobby.

### [MEDIUM] dobbyengine takes a fabric import for one string, and its allowlist is widened without a trailer

**Location:** `internal/dobbyengine/pushsummary.go#owedLine`, `internal/dobbyengine/seam_enforcement_test.go:29`

**Issue:** `owedLine` calls `fabriccore.PushStep` directly.
That widens the import allowlist of a test that exists at the review base.
Commit `a52457f72` makes that change with a one-line `fix:` subject, no body and no `Loosened-Check:` trailer.
It also contradicts `doc.go:650`, which says the package imports no fabric package.
The push summary already takes its other way forward, a refused push's, through a seam that `beamcli` fills (`PushSummaryDeps.Refused`).
The board's way forward fits the same route, and the allowlist can then stay as it was.
`fabriccore` and `fabriclayout` do not bring in `lymcwd`, so the Told-Geometry rule itself still holds; the defect is the layering and the unexplained loosening.

### [LOW] An unreadable list of driven beams loses the landing from the describe count

**Location:** `internal/dobbyengine/tidy.go#countLandings`

**Issue:** `driven, _ = d.drivenDescribed()` throws away `ok`.
With `driven` nil, `describedBeamOf` reads a landing into a driven beam as not described.
The slug is still added to `CountedLandings`, so no later tick describes it.
The episode `drivenDescribed` logs says the descriptions wait.
The next member landing rewrites the whole description, which limits the harm.

### [LOW] The exit timing in the docs ignores the two-sighting rule

**Location:** `internal/runpusher/run.go#Run`, `internal/runpusher/doc.go`, `pattern/PATTERN-pair-remote.md`

**Issue:** `selfexec.Watcher.Replaced` returns true only when `changedTwice` sees the same changed identity on two calls in a row.
The first read after a deploy returns false.
A pusher can therefore wait one more full interval before it exits, up to `fabric.push_max_age_min` for a records target with no milestone.

### [LOW] The package doc names only the own beam's Findings and Record seams

**Location:** `internal/dobbyengine/doc.go:625`

**Issue:** `settleDescribe` now checks and records through `t.seams`, which for a driven beam come from `DrivenDescribeDeps.Describe`.
The doc still names only `Deps.BeamDescribe.Findings` and `Deps.BeamDescribe.Record`.

### [LOW] The push summary's package doc misses the board's way forward

**Location:** `internal/dobbyengine/doc.go:691`

**Issue:** The list of reasons ends with `no attempt yet`.
It does not say that the board's no-attempt line now names `lym board sync` from the prime worktree.

### [LOW] Old-build board pushers still need a manual end

**Location:** `internal/runpusher/run.go#Run`

**Issue:** The fix protects pushers of this build and later.
A pusher already running an older build never calls `Replaced`, holds `.lym/pusher/board.lock`, and makes every new start exit at `leaveToLockHolder`.
The change description says so and chooses that no pusher is ended from outside.
The goal asks that the orch is no longer woken to run `lym board sync`, so whether a one-time manual step is acceptable is a call for the parent.

## Rejected

- The focus asks whether anything starts a pusher of the new build after the replaced-binary exit. Nothing is wrong there: the prime dobby's tick calls `restartHubPushers` (`internal/beamcli/dobbydeps.go:637`), which restarts the board, prime and landing pushers. An entry whose `LastFailure` stands is therefore retried, and `retried after its last failure` is accurate.
- Hub-event and reconcile commits not covered: `boardengine/events.go` starts a pusher on every recorder but `AppendHeld` at `board.go:267`, whose commit rides the board write's own push. `hubreconcile/walk.go:334` spawns the board sync whether or not it committed. With the seed's new start, all three commit kinds start a pusher.
- The 09:50 stale-tip sync: the change description records the reflog investigation. The goal asks for a fix only when a stale tip is found, and none was, so no code or departure is owed.
- Beam-Await: lines 226, 267 and 488 of `beamawait.go` name `r.deps.StartCommand()`, which `pawlwiring.go` wires to `landingDobbyStartCommand`. Only the `refuse` doc comment was stale, and the diff fixes it.
- Untested pass-start and `awaitMark` exits: these are single branches beside the tested `awaitDue` one, and none of them broke before or guards critical state, so the rubric makes their missing tests no finding.
- `drivenDescriber` consistency with `beamDescribeDeps`: worktree, config dirs, facts, the pull request read and the drafts dir all come from the beam's worktree, matching a self-driven beam. A missing worktree errors and is logged, and `drivenBeams` then drops the beam.
