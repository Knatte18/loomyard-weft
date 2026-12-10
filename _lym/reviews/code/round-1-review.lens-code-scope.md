```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to a Goal point of the decision record, and each Goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the Goal points:
- **G1:** a beam is either root-driven or self-driven. A root-driven beam has no orch or dobby of its own; the prime's orch and dobby drive its tasks, which fork from the beam's branch and land back into it.
- **G2:** `lym beam create` makes a root-driven beam by default, and existing beams stay self-driven.
- **G3:** a root-driven beam is owned by root's machine and moves with root.
- **G4:** `lym adopt <beam>` from another machine makes the beam self-driven, with its own orch and dobby there.
- **G5:** the prime dobby drives a task only when the nearest self-driven beam above it is root, and skips a self-driven beam and everything under it.
- **G6:** the board shows root-driven or self-driven in `lym board list --text`, `lym board get` and the README.
- **G7:** the prime's VS Code workspace shows a root-driven beam's worktree.
- **G8:** both terms go into the glossary under **beam**.

**Per change:**
- **C1, the board mark:** `task.go` `RootDriven` and `rootDrivenKey`, `normalizeTask`, `replay.go` field, `beamend.go`, `store.go` doc, `owners.go` `OwnerEntry.RootDriven`. Traces to G1 and G2.
- **C2, the owner setter:** `ownerplan.go` and its `RootDriven`/`Takeover` branch, `ownerset.go` `OwnerRequest.RootDriven`, `settleOwnerWrite`, `ownerplan_test`. Traces to G2, G3 and G4.
- **C3, create:** `beamcli/create.go`, `create_test.go`, `beamcli/doc.go`. Traces to G2.
- **C4, driver resolution on the board:** `DrivingBeam`, `RootDrivenBeams`, `parentbeam_test`. Traces to G5 and G1.
- **C5, the driving dobby's reads:** `DobbyParents.DriverOf`, `dobbyreads.go`, `catchup.go`, autonomyengine `planOffers`, `dobbytriage.go`, dobbyengine `starts.go` and `triage.go` docs. Traces to G1 and G5.
- **C6, landing of driven beams:** dobbyengine `land.go`, `loop.go`, `state.go` `DrivenLands`, `doc.go`, `land_test`, `handover_test`; beamcli `dobbybeamland.go`, `dobbydeps.go`, `dobbydeps_integration_test`. Forced by G1: the beam has no dobby, so the driving dobby must ask its landing.
- **C7, orch routing:** `hubgeom.DriverOf`, `ParentOrchName`, `hubgeom/doc.go`, `orchroute/runpost.go`. Traces to G1 (the prime's orch drives).
- **C8, no own dobby or orch:** `OwnedWorktrees` with `BeamPair.RootDriven`, `hubgeom.beamPair`, `beamcli/status.go`, orchcli `refusal.go`, `ownerpause.go`, `start.go` and `cli_test`, loomcli `pawlwiring.go` (Beam-Up, `StopDobby`, `StartDobby`, `DobbyLive`). Traces to G1.
- **C9, adopt:** adoptcli `adopt.go` (`namedEntries --all`, `movedRuns`, `projectOf`, `movingParent`), `foreground.go`, `adopt_test`. Traces to G3 and G4.
- **C10, views:** `boardcli/getoutput.go` `driven`, `text.go` column, `BriefTask.Driven`, `ListTasksBrief`, `render.go` `beamSuffix`. Traces to G6.
- **C11, file-length work:** the move of `outputGetTask`, `projectMember` and `splitMembers` from `cli.go` to `getoutput.go`, and the lowered ratchet entries in `cmd/lym/filelength_test.go` (1599→1550, 1341→1336). Forced by C10 and C6 under the file-length cap. Both entries are lowered, not loosened.
- **C12, docs:** the glossary traces to G8. `README.md` and `docs/overview.md` are docs forced by G1, G2, G4 and G6.

**Per decision:**
- **G1:** C1, C4, C5, C6, C7 and C8. It is only partly built; findings 1 and 2 below name the gaps.
- **G2:** C1, C2 and C3.
- **G3:** C2 (a root-driven beam records no owner, so `Effective` reads root's) and C9 (`movingParent` under `lym adopt root`).
- **G4:** C2 (`Takeover` records the owner and clears the mark) and C9 (adopt brings the beam up after the write).
- **G5:** C4 and C5.
- **G6:** C10.
- **G7:** no change. None is needed: `LayOutHubWorkspace` puts every pair in the hub file (`internal/fabriccore/hubworkspace.go:57` and `:90-96`), and the beam's pair is made by its pawl run's Worktree-Create, a fabric verb that regenerates the workspace. Not a finding.
- **G8:** C12, the glossary.

**Findings**

1. **MEDIUM · scope** · `internal/pawlengine/beamawait.go:266` (also `:225` and `:486`). G1 is not fully built: Beam-Await's dobby-down notice for a root-driven beam names `lym beam start <beam>`. The diff makes that command refuse a root-driven beam (`internal/orchcli/refusal.go`, the new `rootDriven` branch). The notice's way forward is therefore a step that refuses, where it should name the driving worktree's start. `DobbyLive` now reads the driving dobby (`internal/loomcli/pawlwiring.go`, `landingDobbyWorktree`), but the notice text is unchanged. The change description states this gap and the record holds no ruling that accepts it. Evidence: `beamawait.go:266`; diff 014 `refusal.go`.

2. **MEDIUM · scope** · `internal/dobbyengine/describe.go:295`. G1 is not fully built: the describer agent that rewrites a beam's change description after member landings runs only in the beam's own dobby (`d.geom.Slug`). A root-driven beam has no dobby, so its change description is never rewritten, and the driving dobby does not take this beam work over as G1 requires. The change description states this gap and no ruling accepts it. Evidence: `describe.go:295`; the summary's "Two gaps are left for a follow-up change".

Outside my lens, noted only: `battencli` `ensureParentDobby` (`internal/battencli/cli.go:706-768`) still resolves the run parent through `hubgeom.ParentOf`. For a task under a root-driven beam it therefore brings up the beam's worktree, which `beamUpRefusal` now refuses, and never checks that the driving dobby is live. The handler already holds this.

Throwaway repositories: none created.

Tool calls:
1. Grepped `dobbyengine` for where the describer is gated on the beam slug, and `pawlengine`/`pawlwiring` for Beam-Await notices naming `lym beam start`. My context held neither the describer gate nor the Beam-Await notice text.
