```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed signature, output, key, message or behaviour, I traced what calls, reads or asserts it and checked whether the diff left any of it wrong.

**Per change: the set found, covered or not**

1. **Run parent resolved to its driver** (`hubgeom.DriverOf`, `DobbyParents.DriverOf`, `boardengine.DrivingBeam`). These feed `ParentOrchName`, `orchroute` run posts, the battencli dobby reads, `DobbyTasks`, triage, autonomy offers and `laneBeam`, and all of those are covered.
   - Not covered: `battencli/cli.go` `parentWorktree` and `ensureParentDobby`, used by `lym batten run` and the hand pass in `drive.go`.
   - Not covered: `battencli/wire.go` `dobbyReading`.
   - Not covered: `orchcli/rolerequests.go` `releasedRunSettings`.
   - Notice routing (`battencli/notices.go`, `orchcli` `NotifyParentHalt`) walks up to the nearest live orch through `orchroute`, so it reaches the driving orch. Covered.
2. **`lym adopt --all` skips root-driven beams** (`namedEntries`). The code comment is updated and the test row is added.
   - Not covered: the flag help at `adoptcli/cli.go:86` and the package doc at `adoptcli/doc.go:14`.
3. **`lym beam start --all` and `OwnedWorktrees` leave root-driven beams out.** `beamcli/doc.go` is updated.
   - Not covered: `docs/overview.md:959`, which still says "the prime and every beam this machine owns".
4. **`AdoptSubject` used as a way forward.** It now names a root-driven beam for a task under it, but that beam moves with root. Not covered, at these callers:
   - `adoptcli/adopt.go` task refusal
   - `fabriccli/anchordeps.go:165`
   - `beamcli/dobbydeps.go:557` and `:1164`
   - `beamcli/land.go:611`
   - `loomcli/pawlwiring.go:363`
   - `loomcli/ownercheck.go:97`
   - `orchcli/watch.go:148` and `:161`
   - `machinecli/forget.go:261`
   - `pairteardown/endsubject.go:58` and `originseams.go:109`
5. **The `root_driven` board key** is handled in `normalizeTask`, the replay table, `EndBeam`, the upsert refusal doc and `ownersOf`. Covered.
6. **The `CanLand`/`Land` signature change.** `dobbydeps`, `handover_test`, `land_test` and `dobbydeps_integration_test` are all updated. Covered.
7. **The `beamUpRefusal` signature change.** `start.go` and `cli_test` are updated. Covered.
8. **View outputs** (`driven` key, list column, README heading suffix). The overview and `getoutput.go` docs are updated. Covered.
9. **A root-driven beam has no orch of its own.**
   - `decisionParent` walks to the nearest live orch, so it is covered.
   - Not covered: the refusal text at `boardengine/runlock.go:144`, "from the beam's own orch".
10. **`filelength_test` ratchet.** Both entries are lowered, not raised. Covered.
11. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.
12. **Commit messages.** They match the diff. No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers are present or needed.

**Findings**

- **BLOCKING** · design · `internal/battencli/cli.go:706-769` (`parentWorktree`, `ensureParentDobby`)
  `lym batten run` and the hand pass make the run's *parent* dobby live, and for a member of a root-driven beam that parent is the beam. The beam runs no dobby, so `live` reads false. `start` then calls `orchcli.BeamUpWorktree(beam)`, which `beamUpRefusal` refuses as root-driven.
  The result is a warning on every first pass of such a task, the driving prime dobby is never brought up when it is down, and the way forward it names is `lym beam start <beam>`, which refuses. Liveness and start need the driver from `DriverOf`; the landing-hold check stays on the beam.
  Evidence: `cli.go:707`, `cli.go:756-767`, `cli.go:791`, `drive.go:121`, `orchcli/refusal.go` (diff).
- **MEDIUM** · design · `internal/battencli/wire.go:828-846` (`dobbyReading`)
  It reads the dobby state of the run's `ParentOf` worktree. For a run under a root-driven beam, the beam's worktree exists but has no live dobby. The pass therefore reads as undriven, marks its own pid, and ignores the driving dobby's recorded machine sleeps. It should resolve through `DriverOf`.
  Evidence: `wire.go:829-845`, with callers at `wire.go:987` and `:1218`.
- **MEDIUM** · design · `internal/orchcli/rolerequests.go:93-117` (`releasedRunSettings`)
  The request mails an orch's role render points to are gathered from released tasks whose `ParentBeam`/`ParentOf` is the orch's worktree. Runs under a root-driven beam now post to the driving orch, through `ParentOrchName` and `DriverOf`, but this set leaves them out. A request mail that only such a task's run settings turn on gets no pointer in the driving orch's prompt.
  Evidence: `rolerequests.go:2`, `:49`, `:93`, `:113-117`.
- **MEDIUM** · consistency · the `owners.AdoptSubject` callers listed in item 4
  For an entry under a root-driven beam, `AdoptSubject` returns that beam, since it is a beam project. Each owned-elsewhere refusal therefore names `lym adopt <beam>`. That command turns the beam self-driven instead of moving it with root, which the decision says should happen through `lym adopt root`. Fix the method once, so it walks past open root-driven beams, the way `movingParent` does.
  Evidence: `boardengine/owners.go:204-217`, `adoptcli/adopt.go` `namedEntries` task case, and the grep list above.
- **LOW** · consistency · `internal/adoptcli/cli.go:86`, `internal/adoptcli/doc.go:14`
  The `--all` help still reads "adopt root and every open beam project", and the doc reads "every beam not done". `--all` now skips root-driven beams.
- **LOW** · consistency · `docs/overview.md:959`
  `lym beam start --all` is still described as starting "the prime and every beam this machine owns". Root-driven beams are now left out.
- **LOW** · consistency · `internal/boardengine/runlock.go:144`
  The refusal names `lym loom decision add` "from the beam's own orch", but a root-driven beam has no orch of its own. It should name the orch that drives it.

**Tool calls**
1. Grep of the remaining `ParentBeam`/`ParentOf`/`parents.Of` callers: the context did not list the callers outside the diff.
2. Read of the call sites in `rolerequests.go`, `dobbyautonomy.go`, `beamcli/deps.go`, `startguard.go`, `wire.go`, `notices.go` and `raddlewiring.go`: needed to judge whether each routes to a dobby or orch.
3. Read of `notices.go` `runParentRecorded` and the `rolerequests.go` doc: needed to see each one's purpose and routing.
4. Read of the `orchcli/notify.go` notice resolvers: needed to see whether notices walk up to a live orch.
5. Grep of docs and stencils for stale "every beam has its own dobby or orch" wording: none of these files were in context.
6. Read of `loomcli/decision.go` `decisionParent`, `boardengine/runlock.go` and the overview's `--all` lines: needed to confirm the wording finds.

I created no throwaway repositories.
