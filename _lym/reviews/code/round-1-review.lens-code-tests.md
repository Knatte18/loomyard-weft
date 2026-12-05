```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag narrow tests.

**Per critical behaviour, the test that pins it**
- At full with `TakesHandBack` set, the tackler's own hand-back goes to the arbiter with its verdict file, and the arbiter's resume steps with its attempt. Pinned by `TestGoDriver_Settle`, row "at full a tackler's own hand-back goes to the arbiter…" (`internal/sheddriver/drive_test.go:460-466`).
- At halts, a hand-back goes to the parent with no arbiter call. Pinned by `TestGoDriver_Settle`, row "at halts…" (`drive_test.go:502-508`).
- A hand-back the tackler call made itself (one that has a `Cause`) still goes to the parent. Pinned by `TestGoDriver_Settle`, row "a hand-back the tackler call made itself…" (`drive_test.go:487-499`).
- After a hand-on or a refusal, the parent's question ends with the tackler's question, so the parent keeps the tackler's options. Pinned by `TestGoDriver_Settle`, the hand-on and refusal rows (`drive_test.go:468-486`).
- When `TakesHandBack` is unset at full, the hand-back goes to the parent. This is the batten route. Pinned by none: every new row sets `takesHandBack: true`. The loom wiring's `seam.TakesHandBack = true` (`internal/loomcli/drivewiring.go:159`) is not asserted in `drivewiring_test.go` either. See F1.
- `arbiterstop` refuses a hand-back unless the table answers lym. Pinned by `TestCheckStop_TacklerHandBack` (`internal/arbiterstop/arbiterstop_test.go:170-206`).
- `shedarbiter` passes `HandBackPath != ""` to `CheckStop`. Pinned by none. The driver's own check, which is tested, guards this too, so it is no critical gap and no finding.
- The `tackler-hand-back` settlement row answers none, none, lym, and off when the level is unread. Pinned by `TestDecide_ActionRows` (`internal/stopclass/stopclass_test.go:170`).
- The overview rendering matches the table. Pinned by `TestOverviewAutonomyTable_MatchesTheRenderer` (`internal/orchengine/autonomytable_test.go:37`).
- The prompt carries the `tackler_hand_back` marker, and `none` when the marker is absent. Pinned by `TestPrompt` (`internal/shedarbiter/prompt_test.go:49,83,101`).
- The settle outcome "arbiter resume of the tackler's hand-back" has no test. It is not critical: the event's class and actor come from `Settler` and `Action`, which are unchanged (`internal/loomengine/arbiter.go:68-71`).
- Loosened checks: none. The `call_test.go` and `stopidentity_test.go` edits only change the `Judge` signature, and keep every assertion.

**Findings**

F1. MEDIUM, design. `internal/sheddriver/drive_test.go:1235`. No test pins that a seam without `TakesHandBack` keeps a tackler's hand-back with the parent at full. No test pins that the loom seam sets the flag either.
- For a batten run this flag is the only guard. `Eligibility` returns `battenEligibility` before the `TacklerHandBack` check (`internal/arbiterstop/arbiterstop.go:94-105`), and `battenEligibility` admits any stop whose budget is not spent.
- A broken `arbiterTakesHandBack` gate would let the batten arbiter resume a run on a scope choice that is the parent's to make. A dropped loom wiring line would silently undo D6.
- Fix: add a row to `TestGoDriver_Settle` at full with `takesHandBack: false` expecting no arbiter call, and an assertion `seam.TakesHandBack == true` in the existing `loomArbiterSeam` test in `internal/loomcli/drivewiring_test.go:104`.

F2. LOW, consistency. `internal/arbiterstop/arbiterstop_test.go:172`. `TestCheckStop_TacklerHandBack` is a new top-level test. It has the same shape as `TestCheckStop_CarriesAutonomy` (`arbiterstop_test.go:131`): the same readers, an `Autonomy` reader per row, one `CheckStop` call, and a check on the returned `Stop`.
- Fix: fold its rows into `TestCheckStop_CarriesAutonomy` as rows with a hand-back flag and an expected error.

**Tool calls**
1. A grep of `arbiterstop_test.go` test functions, of the `Autonomy` and `TakesHandBack` use in `drive_test.go` and the `loomcli` tests, and of tests asserting the new settle outcome text. My context had the diff hunks but not the surrounding test files' structure.

I created no throwaway repositories.
