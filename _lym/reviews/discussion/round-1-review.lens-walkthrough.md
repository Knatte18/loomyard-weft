```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: run each decision's mechanism end to end on one concrete case and check the end state against its stated purpose.

**Decisions walked**

- D1: case `bashlookup`, left as it is. The purpose is met, but the premise is off. Both of its tests, `TestIsReadOnlyLookup` and `TestLineRangeFile`, are already table tests, while D1 says one is.
- D2, wait outcome classification: case `checkLivenessTick`. A pure function returns a liveness value, and the 4 `return OutcomeDied` sites stay and pick from that value. The audited counts hold, so the purpose is met.
- D2, attach disposition: case `dispositionCandidate`. It is already a pure function in `attach.go` with a direct table test, and its returns are counted markers. D2's own exception sends it to "keeps code, folds tests", so the end state is fine. The premise that it is "entangled" is false.
- D2, `codexengine` sandbox exit mapping: case `runSandboxProbe`'s signalled-probe branch. Purpose partly met: the tool fact the current exec row pins is lost (finding 4).
- D3: case a new pure function in a new, unscanned file, with `checkLivenessTick` keeping its counted returns. The counts hold, so the purpose is met.
- D4: case `crashresume`'s `engine.(SessionResumer)` "absent" branch, with `resumeFakeEngine` folded into `fakeEngine` by option. Purpose not met (finding 2).
- D5, `claudeengine` `tier1` table: case the creel mail hook kind, one rendered command run once. Purpose not met: rule arms lose their only test (finding 3).
- D5, root session flow: case Start, then Send, Wait, `SessionState` and Stop. All of these are exported on `Runner` and `Run`, so the purpose is met.
- D6: case the creel mail hook tests. The deletion condition "a row or flow covers its rule" is applied to a table that runs one command per kind. Purpose not met; same defect as finding 3.
- D7: case the before call followed by reading `lym gate report --slug test-cut-shuttle` `package_costs`. Purpose not met (finding 1).
- D8: case a background that names a deleted fake type gets that name updated. The purpose is met.

**Findings**

1. **BLOCKING, design.** `decision-record.md` D7, and the D5 process-count criterion.
   - D7's step reads "the tier1 git calls and processes from `lym gate report --slug test-cut-shuttle`'s `package_costs`", but the report holds no tier1 row and no per-run figure for these packages.
   - For the shuttle packages, `package_costs` holds only tier 2 hub baselines (`claudeengine` 82, `codexengine` 26), with the keys `baseline`, `package` and `tier` and no newest-cost field.
   - The run's own before and after calls therefore never show up where D7 reads. Both figures come out as the same baseline, so "after not above before" passes without measuring anything.
   - The Constraints snapshot's "latest tier1 row" is in fact that tier 2 baseline.
   - Evidence: the `lym gate report --slug test-cut-shuttle` jq output for the shuttle packages (tier 2, no newest field); the `lym gate report --help` line "package_costs gives each Go test package's baseline per tier inside a hub, its stated rises and its newest cost"; PATTERN-test-speed "A passing `finalize` call keeps what its runs measured".
2. **MEDIUM, design.** `decision-record.md` D4, and its Review acceptance bullet.
   - D4 folds the specialised engines into `fakeEngine` "set by options for … capabilities".
   - Production code detects each capability with a Go type assertion, for example `crashresume.go:31` and `:111` `engine.(SessionResumer)`, and `accountrelaunch.go:58` `engine.(AccountSwitcher)`.
   - A single type with the methods present cannot take the absent branch by option. The fake's own doc says the wrapper exists "so the plain fake keeps satisfying Engine alone" (`fakes_test.go:540-546`).
   - Either the branches go untested, or wrapper types must remain, which the "no fake engine type" bullet appears to forbid.
3. **MEDIUM, design.** `decision-record.md` D5 (`claudeengine` and `codexengine` `tier1` tables), together with D6's first deletion condition.
   - "One rendered command of each hook kind" runs each kind once, but these tests assert rules that live in the rendered shell text and branch on the environment.
   - Example: `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands` has rows FlagStands, AnotherStrandsFlag, EmptyName and UnsetName (`hookcmd_integration_test.go:614-672`).
   - No `tier0` row can reach a shell-side branch. After the replacement, the "another strand's flag delivers nothing" arm (a wrong-strand mail guard) has no test, against the Goal's "every rule stays tested".
4. **LOW, design.** `decision-record.md` D5 (`codexengine`: "its exit mapping becomes a `tier0` row (D2)").
   - The mapping turns on `exec`'s observable behaviour: `errors.As(err, &amp;exitErr)` and `exitErr.ExitCode() &lt; 0` for a signal or timeout (`codexengine/sandbox.go:47-50`).
   - Today the `tier1` rows ProbeSignalled and ExecutableMissing pin that behaviour (`sandbox_test.go:43-44`).
   - Keeping "one exec case" and moving the rest to fact-struct rows leaves unpinned the fact that a killed probe reports a negative exit code.
5. **LOW, consistency.** `decision-record.md` D2 (root list, "the attach disposition of a candidate run") and D1 ("one already a table").
   - `dispositionCandidate` is already pure and table-tested (`attach.go:509`, `attach_asking_test.go:48`), and its returns are audited markers (`completionsignal_enforcement_test.go:166`). It is not an entangled family.
   - Both `bashlookup` tests are tables (`bashlookup_test.go:13`, `:108`).

**Tool calls**

1. Exported `Runner` and `Run` methods, plus `codexengine/sandbox_test.go` rows: the manifest held no exported surface for the D5 flows and no sandbox test body.
2. `codexengine/sandbox.go` `runSandboxProbe` body and the `bashlookup` test bodies: needed to walk the exit mapping and D1's table claim.
3. `hookcmd_integration_test.go` `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands`: needed to walk a hook kind through D5's one-command table.

No throwaway repository created.
