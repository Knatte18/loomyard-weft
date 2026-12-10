---
verdict: APPROVED
findings:
  - id: F1
    carries: F7
    severity: MEDIUM
    class: scope
    location: internal/dobbyengine/describe.go#describes
    summary: "No dobby rewrites a root-driven beam's change description after member landings, since describes() holds only for the dobby's own beam; and a self-driven beam B that drives a root-driven beam R now counts R's member landings into B's own LandedSinceDescribe (tidy.go:219 over DobbyLandings, which dobbyParentRuns now widens to driven runs), so B's describer rewrites B's description over landings that went into R"
    fix: "Two choices; the deferred fixer report shows no fix at the site alone. Choice A, accept the gap as a follow-up: keep the describer on the dobby's own beam, and stop the misattribution by counting into LandedSinceDescribe only landings whose run's parent is the dobby's own worktree. In internal/dobbyengine/tidy.go countLandings, append a slug to s.LandedSinceDescribe only when it is among the own-parent landings; add a Deps seam or a field on the landing list that names, per slug, the beam the run landed into, filled in internal/beamcli/dobbydeps.go from battencli.DobbyParents.Of (the plain parent, not DriverOf). Choice B, build it: run the describer per beam the way landBeams runs the landing step, with a per-beam map for Describe and LandedSinceDescribe in State, slug-taking PullRequestRecorded, BeamDescribe.Facts and BeamDescribe.Record seams, per-beam draft directories, and each landing attributed to the beam it landed into. Under either choice, in _lym/landing/summary.md drop the second gap sentence of the `Two gaps` bullet, which names the Beam-Await dobby-down notice that the previous round's F6 fix closed, and keep or drop the describer sentence to match the choice. How the landing list would carry each slug's own parent is unverified: the Landings seam's construction at internal/beamcli/dobbydeps.go:603 was not read past its first line."
prior:
  - id: F1
    status: resolved
    answer: ensureParentDobby resolves driver through driverWorktree over hubgeom.DriverOf for geometry, liveness, start and the named start and adopt commands, and keeps parent for the owner read and the landing-hold read. The adopt line naming the driver is right, since adopting a root-driven parent would turn it self-driven.
  - id: F2
    status: resolved
    answer: dobbyReading reads hubgeom.DriverOf and maps the prime to its worktree name.
  - id: F3
    status: resolved
    answer: releasedRunSettingsAt builds driverOf over hubgeom.DriverOf, and releasedRunSettings uses boardengine.DrivingBeam for a task with no status.
  - id: F4
    status: resolved
    answer: Owners.AdoptSubject passes an open root-driven beam for the subject above it, and owners_test.go holds rows for the beam and for a task under it. The callers that pass a parent (beamcli land.go and create.go, orchcli watch.go) now name root or the self-driven beam above.
  - id: F5
    status: resolved
    answer: StartDobby brings up landingDobbyWorktree when its dobby is down, DobbyLive reads the same worktree, and StopDobby stays a no-op for a root-driven beam with the comment naming the ready flag's fork refusal.
  - id: F6
    status: resolved
    answer: The three notices name StartCommand, which loomcli fills from landingDobbyWorktree and words as `lym beam start root` for the prime; both forms are accepted by bringUpLocation. One wording slip remains below the incremental bar. In enter()'s interrupted path, a root-driven beam whose driving dobby is live gets a notice saying its dobby restarted, when StartDobby brought nothing up.
  - id: F7
    status: open
    answer: Deferred to the parent, and no added entry settles it; carried as F1.
  - id: F8
    status: resolved
    answer: runForeground clones owners.Entries and clears RootDriven on each named slug before the first movedRuns call.
  - id: F9
    status: resolved
    answer: settleOwnerWrite judges a claim or a root-driven entry through OwnedElsewhere over the registry, falling back to the request's machine name.
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
---

### [MEDIUM] A root-driven beam's change description is never rewritten, and a nested driver misattributes its landings

**Location:** `internal/dobbyengine/describe.go#describes`

**Issue:** The amended entry has the dobby above a root-driven beam drive its tasks, and a beam's dobby rewrites the beam's recorded change description after each member landing.
`describes()` holds only for `d.geom.Slug != ""` with the dobby's own seams set, so no dobby rewrites a root-driven beam's description.
The previous round's fixer deferred this to the parent, and the record carries no added entry settling it.

Widening the driven runs also has a side effect.
`DobbyLandings` lists runs through `dobbyParentRuns`, which now keeps every run whose driver is the dobby's worktree.
When self-driven beam B drives root-driven beam R, `countLandings` at `internal/dobbyengine/tidy.go:219` appends R's member landings to B's `LandedSinceDescribe`.
B's describer then rewrites B's description after landings that merged into R.
The prime's dobby takes no describer step, so the misattribution needs a nested self-driven driver.

The change description's `Two gaps` bullet also still lists the Beam-Await dobby-down notice, which the previous round's F6 fix closed.

## Rejected

- Focus 1 (`ensureParentDobby`, `dobbyReading`): not a defect; liveness, start, geometry and the named commands use the driver, while the owner and landing-hold reads use the parent.
- Focus 2 (`releasedRunSettings`): not a defect; both the status path and the board path resolve the driver.
- Focus 3 (`AdoptSubject` and its callers): not a defect for tasks under an open root-driven beam. Refusals about the beam itself, such as `machinecli/start.go:314`, still name `lym adopt <beam>`, which the entry licenses as the verb that makes it self-driven.
- Focus 4 (Beam-Await seams): a down driver is brought back and every named start command is one `lym beam start` accepts. The interrupted-entry notice can claim a restart that did not happen, at LOW, below this incremental round's bar; it is recorded in the F6 answer.
- Focus 5 (describer against `landBeams`): the rewrite does not happen for a root-driven beam; carried as F1.
