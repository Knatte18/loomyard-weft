```yaml
lens: code-scope
outcome: reported
```

My task was the code-scope lens: trace every change in the diff to a goal point of the board entry, and every goal point to the changes that build it.

**Decisions**: the record has no `Added after Discussion` entries, so the decisions are the five goal points under `## Goal` / `## Seen`, carried out by `## Idea`.
- G1: the driver's board sync through `boardengine.Sync`.
- G2: the hand-back records push in `battenCommitStatusDeps`'s `Push`, through `pairteardown.PushRun`.
- G3: the owner pre-flight's pull in `preflightRunOwner`.
- G4: the catch-up's machine registration, `registerThisMachine` through `boardengine.RegisterMachine`.
- G5: the board pull and owner claim `armAt`'s `claimStart` makes before the pass is wired, with the gate set before `claimStart` for an in-process pass.

**Changes and what each traces to:**
- C1 — `boardengine.Sync(ctx, …)`, `syncBoard` passing `push.Context` to `bolt.Sync`, and `drive.go` BoardSync using `c.networkContext()`. Traces to G1.
- C2 — `battenCommitStatusDeps(…, network)` with `Push` passing `RunPush.Context`, and `runRecordsDeps` passing `c.networkContext()`. Traces to G2.
- C2b — `hubReadoptSeams(…, network)`: the failed-stop `CommitFailed` push goes through `pushRecordsOrOwe` → `deps.Push`. Traces to G2, since it is the same `Push` closure on a pass path.
- C2c — `battenCommitStatusSeam` and `cancelcmd` passing `context.Background()`. Forced by C2's new signature.
- C3 — `hubOwnerSeams(location, network)`: `Pull` uses `network()` and `Set` sets `req.Context`. Traces to G3 (the pre-flight's pull goes through `ownerPreflight` → `refuseStartOwnedElsewhere` → `owner.Pull`) and to G5's pull and claim. The Worktree-Create entry claim (`claimBoardEntry`) is covered as a side effect, since it uses the same seams.
- C4 — `Registration.Context`, `registerThisMachine(ctx, …)`, `HubCatchUp`'s `Register`, and `commitBoardWriteAndPush(ctx, …)`. Traces to G4.
- C5 — `armAt` calls `gateNetworkCalls` before `claimStart`, the call is removed from `wire`, and `armAt` passes `c.networkContext` to the seams. Traces to G5.
- C6 — fabricengine: `PullThenCommitWritten(ctx, …)` and `Bolt.Sync(ctx, …)` with `coalescePush(ctx, …)`. Forced by C1, C3, C4 and C5, which need a context at these admissions.
- C6b — `Bolt.PushRecorded` now takes an admission on entry through `opts.Context`. Forced: without it, the owner write's and registration's pushes (through `pushOwnerAttempt` → `PushRecorded`) would not wait at the pass's gate. It also changes behaviour for every other caller of `PushRecorded`; that is a side effect of a forced change, the change description names it, and correctness belongs to other lenses.
- C6c — `SetOwners` and `pushOwnerAttempt` carrying `req.Context` / `opts.Context`, and the `boardengine.networkContext` nil→background helper. Forced by C3, C4 and C5.
- C7 — callers passing `context.Background()`: `cmd/lym/stencilseed.go`, adoptcli `deps.go` and `holdcheck.go`, `fabriccli/fabric.go`, `hardencli`, `hubreconcile`, `loomcli/landingdeps.go`, `pairteardown/runread.go`, `runpusher`, `tendercli`, and boardengine `board.go` and `holdwrite.go`. Forced by the signature changes.
- C8 — the `docs/overview.md` paragraph. Forced: the doc the change makes stale.
- C9 — tests: the `passgate_integration_test.go` rows, the rename of the `wire_seams_test.go` gate test, and signature updates in commitstatus, createflow, readoptflow and the boardengine tests. Forced by C1–C5.
- C10 — comment merges in `arm.go` and `landingdeps.go`, and the `wire.go` ratchet entry lowered from 1691 to 1689. Forced: `fileLengthFailures` fails a listed file that grew past its entry, and fails one that shrank below it until the entry is lowered (`cmd/lym/filelength_test.go:83,85`).

**Each decision and the changes that build it:**
- G1: C1, C6.
- G2: C2, C2b.
- G3: C3, C6, C6b.
- G4: C4, C6, C6b.
- G5: C5, C3, C6, C6b.

Every decision is built by at least one change, and no change traces to none.

**Findings:**

1. **LOW, class `scope`** — `internal/battencli/arm.go:316-317`.
   - Moving `gateNetworkCalls` ahead of `refuseAtStart` and `claimStart` also changes passes that run in a process of their own. `SetGateSlug(slug)` now runs before the start's owner check, and before refusals that used to leave the process gate unmoved. The entry licenses that only "for an in-process pass".
   - Who it affects: a hand `lym batten run`/`step`, and `StartFirstPass` from beam creation in the beam process. A hand pass's start pull and claim are now held by a pause. A refused `StartFirstPass` still moves the host process's gate to the slug.
   - Evidence: `internal/battencli/inprocess.go:150-154` (the nil-`inProcess` branch calls `SetGateSlug`), `internal/beamcli/deps.go:89`, and the summary's design decision that a pass in a process of its own now moves its gate at the same earlier point.
   - The change description owns this choice, but the decision record carries no entry for it.

Tool calls:
1. grep of `cmd/lym/filelength_test.go` for the ratchet rules, to check whether lowering the `wire.go` entry is forced; my context held only the diff hunk.
