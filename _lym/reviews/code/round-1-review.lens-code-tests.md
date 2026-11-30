```yaml
lens: code-tests
outcome: reported
```

code-tests lens: for each behaviour the diff adds or changes, the test that would fail if it broke.

**Per-behaviour list**

1. The per-task lookup ends at the prime, then the template, and never reads the board's file. The dobbyengine level is pinned by `TestLookupTaskSettings` "nothing set anywhere takes the template's values" (`LookupWithSource` source == `TemplateSource`). The real chain is pinned by `TestBeamModes` in `internal/hubgeom/beammodes_integration_test.go:51,186`: the root's `pull_request` is now the template's `review` while the board file holds one. Covered.
2. The `TaskSettingChain` lost its `Board` field, and the `hubgeom.TaskSettingChain` anchors are pinned by `TestTaskSettingChain`. The deleted `Board` assertion goes with the deleted field, so nothing was loosened. Covered.
3. The rows of `TestLookupTaskSettings` and `TestLookupTaskSettings_RefusesAValueTheKeyDoesNotTake` that tested the hub default were removed. They pinned the behaviour the entry retires, so this is no loosened check. The refusals for worktree and local files keep their rows. Covered.
4. The board Settings table now writes `default` instead of `hub-wide`. This is rendered output for a human reader, so it is exempt. None needed.
5. `--layer default --set` of a per-task key is refused, the refusal names the prime's worktree set, and the file is left unchanged. Pinned by `TestDispatchLayers` "default layer refuses a per-task beam key…" (`configcli_test.go` diff rows). Covered.
6. `--layer default` still writes `beam.max_runs`. Pinned by `TestDispatchLayers` "default layer still writes beam.max_runs". Covered.
7. An editor save that sets a per-task key is refused. Pinned by `TestDispatchLayers` "default layer editor save setting a per-task beam key is refused". Covered.
8. `refuseDefaultDenied` lets through a per-task key the file already holds at the same value, and a write of another key to a file that still holds one. **None.**
9. A seed of the beam default from the prime leaves out the per-task keys, or becomes the header-only base when the prime holds nothing else. Pinned by the two new rows of `TestReconcileHubWideAt_SeedsFromHubPrimeOrTemplate`. Covered.
10. `HubDefaultSettings`, `MoveHubDefaultsToPrime` and `DropHubDefaults` move a value the prime leaves unset, drop a value the prime sets, count the prime's local file as nothing, and drop a null value. Pinned by `TestMoveHubDefaultsToPrime` rows. The value encodings with no row are autonomy `full` (a string under a `!!bool` template leaf), an empty string and an envsource marker. Partial.
11. `HubDefaultSettings` returns an error when the board or prime file does not parse. **None.**
12. The walk moves the value, commits it in the prime, drops it from the board, mails the notice and finds nothing to move on a second walk. Pinned by `TestEnsure_MovesTheBoardsPerTaskBeamSettingsIntoThePrime` (`ensure_integration_test.go:843-909`). Covered.
13. With the prime mid-merge, `moveBeamDefaultsToPrime` leaves both files as they are. **None.**
14. The failure paths of `moveBeamDefaultsToPrime` have no test:
   - a failed prime commit restores the prime's file;
   - a failed board commit after the prime commit leaves the value in both files;
   - the next walk then only drops it.

   **None.**
15. The way-forward texts changed:
   - `finalize_pr.go` is pinned by `finalize_pr_test.go` and `prreview_test.go`;
   - `reinterpret.go` is pinned by the edited `TestReinterpretPerTaskSettings` row;
   - `fabricengine/pushclassified.go` `protectedParentWayForward` has **none**: no test asserts its way forward.

**Findings**

- **MEDIUM**, class `design`, `internal/hubreconcile/beamdefaults.go:31` — The walk step's failure and skip paths have no test. These are the prime mid-merge skip, a failed prime commit that restores the prime's file, and a board commit failing after the prime commit landed. The last of these leaves the value in both files, and the next walk only drops it. Evidence: `beamdefaults.go:40-79`, whose comment at lines 27-29 claims "never in neither". `ensure_integration_test.go:843-909` drives only the success path.
- **MEDIUM**, class `design`, `internal/configcli/hubwide.go:76` — Two branches of `refuseDefaultDenied` have no row. A per-task key the board file already holds at the same value passes. A write of another key to a file that still holds a per-task key passes. The summary claims both. If either branch broke, a hub whose old board file still holds a per-task key would have every `--layer default` write refused until the next walk. No test would catch that. Evidence: `hubwide.go:87-94`. The `TestDispatchLayers` rows seed only `max_runs: 3`.
- **LOW**, class `design`, `internal/dobbyengine/hubdefaults.go:134` — `TestMoveHubDefaultsToPrime` has no row for three re-encodings by `fmt.Sprint` plus `scalarSetTag`. These are autonomy `full`, which is a string under the template's `!!bool` leaf, an empty `window_placement: ""`, and an envsource marker. Each of these values must keep its meaning in the prime. Evidence: `hubdefaults.go:134`, `yamlengine/set.go:324-349`, and the rows of `hubdefaults_test.go:232-273`.
- **LOW**, class `design`, `internal/dobbyengine/hubdefaults.go:107` — No test reaches the error path of `HubDefaultSettings` when the board or prime `beam.yaml` does not parse. That error fails the whole hub-wide write on every walk. Evidence: `hubdefaults.go:108-115` and `layerValues` at lines 168-171. No row writes malformed YAML.
- **LOW**, class `design`, `internal/fabricengine/pushclassified.go:630` — The diff rewrites the way forward of the protected-parent refusal, and no test asserts it. A grep of the `fabricengine` tests for `protectedParentWayForward` and for the new wording found nothing. Evidence: the `pushclassified.go:628-631` diff hunk, and the empty grep result.

Tool calls:
- Grep of the `boardengine`, `hubreconcile` and `hubgeom` tests, and of the `configcli` test fixture fields: to learn whether the source text, the mid-merge path or the failure paths have a test. The context held only the diff hunks.
- Grep of the `fabricengine`, `configcli` and `configreg` tests for `protectedParentWayForward`, `DefaultDenied` and `--unset`: to check those branches have coverage outside the diff.
