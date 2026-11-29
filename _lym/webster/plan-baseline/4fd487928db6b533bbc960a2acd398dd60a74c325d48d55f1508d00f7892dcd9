# Card 1 — takeover-status-bytes-test

**Create:**
- `plan:internal/shedengine_test#TestTakeOverRun_KeepsTheStatusFileBytes` -> `func TestTakeOverRun_KeepsTheStatusFileBytes(t *testing.T)`
- `plan:internal/shedengine_test#takeoverHub` -> `type takeoverHub struct`
- `plan:internal/shedengine_test#newTakeoverHub` -> `func newTakeoverHub(t *testing.T, slug string) *takeoverHub`
- `plan:internal/shedengine_test#writeShedStatus` -> `func writeShedStatus(t *testing.T, path, lockPath string, status shedengine.Status)`

**Edit:**
- `internal/shedengine#TestMain`

**Uses:**
- `internal/fabricengine#TakeOverRequest`
- `internal/shedengine#Status`
- `internal/shedrun#TreeRunFileRels`
- `internal/shedrun#StatusLock`
- `internal/state#UpdateJSON`
- `internal/hubforge#CopyHub`
- `internal/hubforge#AddPair`
- `internal/gitkit#HermeticGitEnv`
- `internal/testkit/tmuxkit#Main`

**Intent:** Pin the bytes the takeover write leaves in a run's status file, written against today's code before card 4 cuts fabric's shed import (D5, D13, the acceptance criterion on the shed-module test).

The test is tier1 and lives in a new external test package `shedengine_test` in `internal/shedengine`, the shed module's package.
The package now spawns git through `internal/hubforge`, so its `TestMain` calls `gitkit.HermeticGitEnv()` before `tmuxkit.Main` (PATTERN-test-isolation), and its file header says so.
Its file is `internal/shedengine/takeoverrun_integration_test.go`, which holds tier1 tests only; card 4's moved tests join it.
It builds a hub and a pair through `internal/hubforge`, which installs the required seams.
`newTakeoverHub` builds that hub and pair and returns them in a `takeoverHub` with the pair's and the prime's records worktrees; card 4's moved tests build on it.
`writeShedStatus` writes a status record with shed's own type through `state.UpdateJSON`, the writer shed's own persist uses (`internal/shedengine/run.go`, `persistMarked`).
It writes the run's status record on the pair's records branch and on the prime's records branch through `writeShedStatus`, at the path `shedrun.TreeRunFileRels` names under the branch's anchor, under `shedrun.StatusLock`.
It then adds one top-level key the status type does not declare, through a second `state.UpdateJSON` over a `map[string]json.RawMessage`, commits both files and pushes both branches.
It runs `fabricengine.TakeOverRun` for the run, and asserts that each records worktree's status file and origin's tip of each branch hold exactly the expected bytes: today's output, captured once from today's code and written into the test as a literal, the undeclared key and the takeover entry included.
No expected value is derived by calling the code under test.
The test passes unchanged after card 4, which is what shows the cut keeps the bytes.
It adds no tier0 time.

**ImpactSummary:** One test binary's entry point also makes git hermetic.
