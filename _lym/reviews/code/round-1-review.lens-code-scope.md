```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the record's decisions and Added entries, and each decision back to the changes that build it (code-scope lens).

**Changes → decision**

| Change | Traces to |
|---|---|
| New `internal/webstercore` with leaf test, way-forward renderer and testmain (card 1) | D1 |
| Reset, merge, audit and verify-gate rule moves (cards 2–5) | D2, D1 |
| Record-batch, run-level, classify and rebaseline moves (cards 6–8) | D2, plus the run-level entries (arbiter "D5 drops the run-level flow", parent "Round-2 calls") |
| CLI reset, sync, recover, validate and pause moves (cards 9–10) | D2 |
| Engine rig and bracket, verify and reset flows (cards 11–14) | D4, D5 |
| Engine test, fake and helper deletions (card 15) | D3, D7, "Deletion goes by the redundancy report" (one exception, finding 3) |
| CLI rig (card 16) | D4 |
| Bracket, reset (with tented step), wiring and verify flows (cards 17–20) | D6, "configengine.Set", the answerer entry on the tented step |
| CLI narrow-test cut and table folds (card 21) | D6, D7 |
| `TestBracketVerbs_FabricSyncFailureKeepsSavedState` (new, card 21) | none clean (finding 1) |
| Builder caps (card 22) | D8 |
| `pattern/PATTERN-leaf-packages.md` section | D10 |
| `doc.go` updates | D1, and the acceptance criterion on docs |
| `docs/overview.md`, `docs/research/*` | forced (new package, inventory and preamble) |
| `PATTERN-run-fsm`, `PATTERN-tent-exits`, `PATTERN-tent-git-writes` holders | forced (tests renamed or deleted) |
| `cmd/lym` ratchet, cwd-mutation list, path-rule comment | forced |

**Decision → changes**

| Decision | Built by |
|---|---|
| D1 | `webstercore` |
| D2 | cards 2–10 (one gap, finding 4) |
| D3 | fake deletions and the inventory (one breach, finding 1) |
| D4 | the two rigs (partial, finding 2) |
| D5, D6 | the flows |
| D7 | cards 15 and 21 |
| D8 | the two `builderbudget_test.go` files |
| D9 | before-figures are in the plan and after-figures belong to the change description, which is not written yet; no diff change is due |
| D10 | the leaf section |
| D11 | replaced by the per-task-report entries; `docs/benchmarks/test-redundancy.md` is correctly untouched |
| Added entries: no PATTERN entry; testtiming tags; scratch report; plan-review focus gaps | process only or honoured by absence |
| Added entries: D3 exemptions; D5 run level; recover-batch path; `configengine.Set`; tented step | built as above |

**Findings**

1. **MEDIUM, scope.** `internal/webstercli/verbs_test.go:1370` (`TestBracketVerbs_FabricSyncFailureKeepsSavedState`).
   - Card 21 adds a new top-level tier1 test on `newVerbsFixture`, which builds its own scratch repository over `shuttlefake.Reed` and `shuttlefake.Engine` (`verbs_test.go:96-135`).
   - Its record-batch row also scripts `fx.Engine.Audit` with a `shuttleengine.ForkAudit`.
   - D3 and the acceptance criterion say no new test uses these stand-ins, D4 gives the package one rig, and D6 names no such test.
   - Commit `ba950b705` says the old assertions "moved to" it, so it is a new function, not a kept standing fake.

2. **LOW, scope.** `internal/webstercli/verbs_test.go:1221` (`TestPersistentPreRunE_BatcherSelection`).
   - The kept tier1 table still builds its own hub with `hubforge.CopyHub`, not the rig.
   - It is not one of D3's, D5's or D6's standing fakes: it seeds webster and shuttle config, not the gate or fabric text D3 names.
   - D4 and its criterion allow no other hub builder.

3. **LOW, scope.** `internal/websterengine/planbaseline_test.go` (deleted `TestStorePlanBaseline_EmptyWebsterDirIsAnError`).
   - D3 says the tier0 tests of `planbaseline_test.go` stay.
   - D7 bars deleting a test whose rule no row or flow holds.
   - I found no named holder for the empty-`WebsterDir` wiring error, and the commit body names none.
   - `TestNeverMatches_AlwaysFalse` (`audit_test.go`) is likewise deleted with no holder; the commit calls it "a matcher that never matches, trivial".

4. **LOW, scope.** `internal/websterengine/auditledger.go:290` (`batchFabricReferenceEvidence`).
   - The `accept-audit --batch` acceptance choices are still decided in the engine with no `webstercore` row: failed batch with uncheckable findings, pathless fabric reference only, start commit recorded, HEAD at or above it, clean tree, read-only commands.
   - They are now proven through real git by the steps at `bracketflow_test.go:585-625`.
   - D2 moves audit-acceptance rules that tests prove through git (it lists "reset head"). Card 4 omitted this one.

I checked `fabricSync`'s committed answer, which stays in `sync.go`, and the octopus refusal, which stays in `reset.go`. Cards 10 and 2 map both that way, so I raise neither.

**Tool calls (5):**
1. grep and sed over `reset.go`, `auditledger.go`, the CLI tests and the engine's tier1 files: the unmoved D2 rules and remaining tier1 tests were not in context.
2. `cat` of plan card 4 and a grep of card 2 and `batchFabricReference`: the card texts were not in context.
3. grep for fixture builders and card 10's sync rule: neither was in context.
4. sed and grep of the `verbs_test.go` builders: the post-change file was not in context.
5. sed of the new sync test and `newVerbsFixture`, with a grep of cards 17, 19 and 21: the diff pieces holding them were not read.

No throwaway repositories were created.
