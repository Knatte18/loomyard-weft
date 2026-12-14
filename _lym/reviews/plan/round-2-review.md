---
verdict: BLOCKING
findings:
  - id: F24
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/07-hubview-action-runner.md:133"
    summary: "Card 7's `sessionEnvNames` in `internal/hubview` holds `farmwire.RunEnv`, `farmwire.JUnitFileEnv` and `farmwire.ResultsConfigEnv`, so hubview imports `internal/farmwire`, which PATTERN-gate-farm forbids and the guard test `TestFarmRunRoute` fails on (`internal/farmwire/route_enforcement_test.go:22-48`)"
    fix: "Keep hubview off `internal/farmwire` and hand it the three names through `internal/gateslot`, which the guard admits and which already imports farmwire. In card 7: add under **Create:** a list item for `plan:internal/gateslot#FarmRunEnvNames` -> `func FarmRunEnvNames() []string`; add `internal/gateslot/doc.go` as a list item under **Uses:**; in the `childEnv` bullet replace `farmwire.RunEnv`, `farmwire.JUnitFileEnv`, `farmwire.ResultsConfigEnv` with the names `gateslot.FarmRunEnvNames()` returns, and say that hubview imports no `internal/farmwire` (PATTERN-gate-farm); name the new gateslot export in the ImpactSummary. Checked with `lym loom validate-plan --overlay` (the Create target, the Uses line and the replaced names): no new blocking finding."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "The search and the missing names are in card 7. The three farmwire names it added break an import guard, raised as the new finding F24."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
---

### [BLOCKING] hubview imports the farm protocol package

**Location:** `_lym/plan/07-hubview-action-runner.md:133`

**Issue:** The round-1 fix for F9 added three `farmwire` constants to `sessionEnvNames`, a variable of `internal/hubview`.
`TestFarmRunRoute` fails for any package outside `farmRoutePackages` whose production files import `internal/farmwire`, and `internal/hubview` is not in that list.
Card 7 built as written breaks PATTERN-gate-farm and a tier0 guard.

## Focus verdicts

- Action table and inbox (card 7): no defect.
  A review or budget escalation offers both circling verbs, `goto` and `resume`;
  `goto` takes `--why` through `addGotoWhy`, and each offered verb admits the operator's unnamed shell.
- One action child's lifecycle (cards 7 and 8): no defect.
  `lifecycle.begin` refuses the second post under the lock, the outcome is written before the lifecycle entry ends, and `NewServer` seeds it back after a re-exec.
- Closing and stop paths of `watchServer`: no defect.
  No tier0 `Run` test holds an action in flight, and a stop with none returns without a clock wake.
- Dev mode ports (card 11): no defect.
  `ServingPort` is what open and the launcher read, and only a serve without `--dev` drops the dev-marked paths.
- Tier1 tests of cards 8 and 9: the seeded state comes from the real modules, the unreadable file refuses the write under the board lock, and card 9's cleanup ends the listener pairing starts.

## Rejected

Seen and not raised, since this incremental round takes a new finding only at BLOCKING on a changed hunk.

- Card 7's tier1 bullet says the `decision` action refuses because the task's scope is closed.
  `seedHaltedRun` names its row `Code-Review`, which is a segment name and no row of the recipe, so `InClosedScope` answers false (`internal/loomrecipe/scopeline.go:32-42`).
  The verb refuses later for another cause, such as the seeded pair holding no decision record, and the test asserts only the 422.
- Card 11 passes `--dev <dir>` to a server `spawnServer` starts with the state directory as its working directory (`internal/viewcli/open.go:287-288`), and no card says `open` makes the path absolute.
- Card 8 says nothing about what `serveAutonomy` answers or shows when `SetAutonomy` refuses, such as on a local override.
- Card 7 reads a child's refusal from its envelope alone and says nothing of a child that ends by a signal with no envelope, where D9 asks the item to show the end.
- Card 7's new `TestRun` subtest states no seconds toward the tier0 budget.
