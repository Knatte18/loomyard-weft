```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G1:** remove `merge-in` from the values any layer may set, and refuse it with a message naming the kept values.
- **G2:** keep the true merge internal, for the merge task of `lym beam merge-parent` only.
- **G3:** `lym config reconcile` reports a config that holds `merge-in` today.
- **G4** (proposal 1): under review, `lym beam ready` opens or updates the beam PR and waits until the operator approves or merges it, or ends the review on their word. `trail` and `off` still merge at once.
- **G5** (proposal 2): rename `ready` or add a verb whose name says it merges, such as `lym beam land`.
- **G6** (proposal 3): `ready`'s help and its way-forward line state that it merges the beam's PR into the parent.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| C1: `beamsetting.PullRequestValues` drops `merge-in`; `dobbyengine/config.go` comment and `LoadConfig` doc; `TestLoadConfig` refusal rows; the new `TestLookupTaskSettings` refusal row | G1 |
| C2: `TaskSettingPlace.MergeTask`, `isBeamMergeTask` and the `LookupPullRequest` override; the `hubgeom` chain marks the place through `darnengine.IsMergeTaskSlug`; `mergeParent` stops writing `beam.pull_request`; edits to `mergeparent_test`, the merge-parent help in `cli.go`, `beamcli/doc.go` and the merge-task test rows | G2 |
| C3: `ReinterpretPullRequestMergeIn` registered in `configreg`, plus `TestReinterpretPullRequestMergeIn` and the `configreg_test` IDs | G3 |
| C4: `CarryBeamTaskSettings` drops `merge-in`, plus `carry_test` and the `TestCarryBeamTaskSettings` rows | Forced by G1: a carried `merge-in` would write a file that no longer loads |
| C5: `openForReview` and `reviewWait`; the blocked pull request passing under review in `judgeRecordedPullRequest`; `beamLandReading`; dobby `landBeam`/`LandState.ReviewWait`; `loop.go` and `dobbyengine/doc.go` text; `TestMarkReady` review rows, `TestReviewWait`, the `TestLandBeam` review row | G4. The blocked pull request passing is forced by G4, since otherwise `ready` refuses a pull request that is waiting for its approval. |
| C6: `landCmd` Short and Long, and the `beamcli/doc.go` land paragraph | G5, by reusing the existing `lym beam land` |
| C7: `readyCmd` Short, Long and the refusal list; `markReady` way-forward line; `role-beams.md`, `role-autonomy.md` and `docs/overview.md` | G6, with G4 |
| C8: `landingshed` `doc.go`, the `finalize_pr.go` reason string, the `pullrequestmode.go` comment | Forced by G1 |
| C9: the `finalize_queue_integration_test` mode seam | Forced by G1: no layer can set `merge-in` any more |
| C10: `runsettings_test`, and the `reinterpret_test` rows switched from `merge-in` to `trail` | Forced by G1 |

**Decisions and the changes that build them:** G1 ← C1, C4, C8, C9, C10. G2 ← C2. G3 ← C3. G4 ← C5, C7. G5 ← C6. G6 ← C7.

Every change traces to a decision or is forced by one, so there is no unrequested scope. Every decision has at least one change building it.

**Findings**

1. **LOW · scope · `internal/beamcli/land.go:184-187`** (`markReady` `way_forward`). G6 asks that the way-forward line state that `ready` merges the beam's pull request into the parent. The line says only "the beam's dobby lands %s once nothing works under it; under … review it first waits …". It never says the landing merges the beam, or its pull request, into the parent. The help's Long text does say it ("the landing merges the beam into its parent", and per mode "merges the beam's pull request on GitHub"), so only the way-forward line falls short. Evidence: `land.go`, `markReady`'s result map, in diff piece 003, lines 246-253.

G5 is not a finding. The entry names `lym beam land` itself as an acceptable verb, and the diff gives that existing verb help saying it merges at once.

No tool calls made. No throwaway repositories created.
