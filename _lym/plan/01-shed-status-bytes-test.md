# Card 1 — shed-status-bytes-test

**Create:**
- `plan:internal/shedengine_test#TestReturnToPreviousTransition` -> `func TestReturnToPreviousTransition(t *testing.T)`
- `plan:internal/shedengine_test#plantTransitions` -> `func plantTransitions(t *testing.T, recordsDir, slug string, codeTips []string) []string`

**Uses:**
- `internal/shedengine_test#newTakeoverHub`
- `internal/shedengine_test#writeShedStatus`
- `internal/shedengine_test#TestTakeOverRun_KeepsTheStatusFileBytes`

**Intent:** Pin, against today's code and before card 4 cuts `internal/fabricengine/codetipsettle.go` off `internal/shedengine` and `internal/shedrun`, the status file bytes a code-tip settle leaves (D5, D13, the acceptance criterion on the shed module's test).

`plantTransitions` is the shared setup of this test's rows: in the records worktree at `recordsDir` it commits one transition of `slug` per entry of `codeTips`, oldest first, and pushes them.
Each is a status written by shed's own writer (`writeShedStatus`), committed with a `Warp-SHA` trailer naming that code tip and a `Run-Transition` trailer naming the slug, as `fabriclayout.WarpSHATrailerKey` and `fabriclayout.TransitionTrailerKey` spell them; transition `i` holds `i+1` history entries and state `running`.
It returns the commits' SHAs, oldest first.
It stands in for `internal/fabricengine`'s internal `plantTwoTransitions`, which this external package cannot reach.

`TestReturnToPreviousTransition` is a tier1 test (`tiergate.Require(t, 1)`, `t.Parallel()`) in `internal/shedengine`'s external test package, beside `TestTakeOverRun_KeepsTheStatusFileBytes`, whose shape it follows.
It builds its hub through `newTakeoverHub`, so the seams `internal/hubforge` installs are the real ones.
Its one row this card adds, `KeepsTheStatusFileBytes`:

- It plants two transitions on the pair's records branch through `plantTransitions`.
- It then adds `undeclared_key: {"kept": true}` to the local status file through `state.UpdateJSON`, the way `TestTakeOverRun_KeepsTheStatusFileBytes` does, so the file holds a key shed's status type does not declare.
- It calls `fabricengine.ReturnToPreviousTransition(pair, slug)` and requires `true, nil`.
- It compares the local status file with a literal holding the first transition's fields followed by `"undeclared_key": {"kept": true}`, byte for byte, and the blob of the status at the records worktree's new HEAD with the local file's `git hash-object --no-filters`.

The expected literal is written out in the test, never derived from the code under test.
The row passes on today's code and must keep passing after card 4, which is its purpose; from card 4 on it is also the test of the status codec's rewind write, which card 3 adds and card 4 wires.
It adds nothing to a tier0 run.

**Commit:** 1: shedengine: pin the status bytes a code-tip settle leaves
