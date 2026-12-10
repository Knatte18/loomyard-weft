```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Goal points.** The record has no `Added after Discussion` entries and no `## Rulings`, so the goal points below are the whole answer key.
- **G1** — every lym commit in `_bolt` reaches origin: hub-event append, config reconcile and stencil seed.
- **G2** — find out whether the 09:50 `lym board sync` pushed a stale tip, and fix it if so.
- **G3** — the board's no-pusher owed line names `lym board sync` as its way forward.
- **G4** — the dobby that drives a root-driven beam runs that beam's describer.
- **G5** — every Beam-Await notice that names a start names the start of the driving worktree.

**Change → goal point**
- **C1** — the stencil seed starts the board pusher (`cmd/lym/stencilseed.go`, plus the test in `stencilseed_integration_test.go`) → G1.
- **C2** — a pusher exits once its binary is replaced (`internal/runpusher/run.go`, plus the `run_test.go` row) → G1. Its doc edits in `runpusher/doc.go`, the `loomcli/pusher.go` help and `pattern/PATTERN-pair-remote.md` are forced by C2.
- **C3** — the board's owed line names the board sync (`internal/dobbyengine/pushsummary.go`, plus the `pushsummary_test.go` expectation) → G3. The `seam_enforcement_test.go` allowlist entries for `fabriccore` and `fabriclayout` are forced by C3's imports.
- **C4** — the driven-beam describer → G4. It spans:
  - `dobbyengine`: `describe.go`, `tidy.go`, `state.go`, `loop.go`, `doc.go` and `describe_test.go`.
  - `beamcli`: `dobbyagents.go` and `dobbydeps.go`.
  - The `describe_test.go` row renamed from `IntoDrivenBeam` to `IntoAnotherBeam` is forced by C4.
- **C5** — the doc comment of `refuse` in `internal/pawlengine/beamawait.go` → G5.

**Goal point → changes**
- **G1** → C1 and C2. The hub-event append (`boardengine/events.go:173`) and the reconcile (`hubreconcile/walk.go:229`, `:334`) already started the pusher, so neither needed a change.
- **G2** → no code. The change description records the investigation (09:54:43 push of `b7de66b`; `359acaf` made at 09:56:31) and concludes there was no stale tip. The goal asks for a fix only if a stale tip is found, so no code is owed.
- **G3** → C3.
- **G4** → C4.
- **G5** → C5 only. The code is already in place: `beamawait.go` contains no literal `lym beam start`, and lines 226, 267 and 488 name `r.deps.StartCommand()`, which is wired to `landingDobbyStartCommand` (`loomcli/pawlwiring.go:165-171`, `:264`). The change description cites `8c8c73e47` for this.

No change traces to no goal point. No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **LOW · decision · `internal/runpusher/run.go:1022` (the C2 pass-start check)**
   G1 asks that the orch "is no longer woken every 30 minutes to run `lym board sync`". The diff reaches that only after a manual step. Board pushers of an older build never read their binary, so they keep `.lym/pusher/board.lock` past the deploy of this fix. Every later start (event append, reconcile, seed, prime dobby tick) then exits at the held lock until someone ends those processes by hand. The change description lists this under "To check by hand" (summary.md lines 1227-1230) and decides "No pusher is ended from outside" (summary.md lines 1198-1199). That is the writer's own call, and no ruling records it.
   - Evidence: summary.md lines 1161-1165, 1198-1199 and 1227-1230; `runpusher/run.go` `Run`, where a lock not acquired leads to `leaveToLockHolder`.
   - Fix: leave the code as it is and defer to the parent. The parent either accepts the one-time manual kill or files a board note for an outside end of stale-build pushers.

The forced follow-on edits are listed under the changes above and raise no scope finding: the docs, the pattern background, the allowlist and the test renames.

Tool calls:
1. Grepped `internal/pawlengine/beamawait.go` for a literal `lym beam start` and listed the production callers of `fabricengine.NewBolt(`. My context held only the `StartCommand` call sites, not a full scan for the literal, and did not list the other Bolt committers G1's "wherever lym commits in `_bolt`" reaches.

I created no throwaway repository.
