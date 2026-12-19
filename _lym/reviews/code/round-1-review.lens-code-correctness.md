```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed functions and branches in the two `internal/machinecli` integration tests.

## Cases run

| Function / branch | Case run | Verdict |
|---|---|---|
| `TestStart_HandsEachPlacedWindowToThePlacementChild`: hub and pair built once, ahead of the rows (start_integration_test.go:116-118) | Both rows get the same `hubPath` and `primeName`. Each row still builds its own `newStartDeps` root, state dir and `kdekit` session inside the row (130, 142). | correct |
| Row order: `missingLym` first (125-126) | Row 1: `lymPath` does not exist. `kwinplace.Arm` cannot exec it, so it returns "" and writes nothing (child.go:67-74). `kwinplace.Spawn` fails at `cmd.Start` and starts no child (child.go:110-112). Pull, owners and beam start are fakes (start_test.go:166-191), so no lym process touches the hub and its places file stays empty. Row 2 then starts from a hub in the same state as a fresh one. | correct |
| Row 1's `return` inside the closure (189) | It returns from the subtest function only, so `t.Run` reports pass and the loop goes on to row 2. | correct |
| `if !t.Run(...) { return }` (129, 201-203) | Row 1 fails on the places `Errorf` (186) or on the hand-off `Fatalf` (177): `t.Run` returns false, and row 2 is skipped instead of running on a hub with an unknown places file. | correct |
| Row 2 `Fatalf` before `awaitNoProcessIn` (177) | Placement children may still be logging into the hub while the parent's cleanup removes it. The base code ran the same `Fatalf` before the same wait, so the diff does not bring this in. | not a diff defect |
| `TestName_SweepsHubs`: fixture hoisted, `t.Parallel` dropped from the subtests (115) | The parent stays parallel and the subtests run in order on one fixture. `boardkit.InstallReplay` now runs once. | correct |
| Collision step: file check changed from `Errorf` to `Fatalf` (124-125) | The refusal fails (exit 0, file written): the first `Errorf` fires, the `Fatalf` ends the subtest, `t.Run` returns false and the flow returns. The refusal holds: file absent, and the flow goes on. The check is stricter than before, not looser. | correct |
| Collision step's side effect on hub a, which the rename step inherits (117-131) | `setName` → `hubsToSweep` gives [a from the record, b from cwd] (hubs.go:85-99). `checkHub(a)` runs the real `pullBoard` before it reads the owners (set.go:177, cli.go:203-207), so hub a's local board takes in `o-old` and `o-neve` from origin, and then it refuses. So when the rename runs, `o-old` is already on hub a's local board, not held only by origin. | **defect, see F1** |
| Rename step's gate (131, 172-174) | Rename fails (`Fatalf` at 135 or any `Errorf`): the flow ends before the forget step. In the base, the forget step guarded its own rename with a `Fatalf`; this gate stands in for it. | correct |
| Forget step (176-203) | It seeds `late` under osl-1046 on hub a after the flow's rename, as the base seeded it after its own rename. The forget step's own assertions are unchanged. Its `t.Run` result is unused because it is the last step. | correct |
| New doc comments (start 94-95, sweep 109-111, `newSweepFixture` 64) | The order and the rule that a failed step ends the flow match the code. | correct |

## Findings

F1
- severity: MEDIUM
- class: design
- location: internal/machinecli/sweep_integration_test.go:117-158 (`TestName_SweepsHubs`, step `RenameSweepsEveryHub`)
- summary: Hub a's local board now holds `o-old` before the rename runs, because the collision step's real pull brought it in. The rename's `o-old` → `osl46` assertion therefore no longer checks that a rename sweeps a beam held only by origin before the verb ran. The base pinned that rule with a fresh fixture, and the assertion would now pass even if the rename itself never took the beam in from origin.
- evidence:
  - set.go:177 (`checkHub` pulls before it refuses);
  - cli.go:203-207 (`pullBoard` is the real `Bolt.Pull`);
  - hubs.go:85-99 (hub a comes first);
  - sweep_integration_test.go:86-89 (`o-old` and `o-neve` are pushed to origin only);
  - sweep_integration_test.go:144 (the `o-old` assertion).
- fix: Just before the rename, push a fresh beam under osl-1046 from the fixture's second clone and assert that the rename sweeps it. To do so, keep `second` in `sweepFixture`, or move the `o-old` seed out of `newSweepFixture` into the rename step's setup.
- note: The change description says the refusal "writes nothing, so the rename starts from the same state it started from before". Because of the same pull, that claim is false. The change description is outside this lens, so this is for the handler.

Tool calls: none. Every definition I needed was already in the inherited context. No throwaway repositories were created.
