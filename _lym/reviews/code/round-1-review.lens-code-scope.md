```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff `6f69a7e1f..HEAD` to the board entry's goal points (lens code-scope).

**Decisions** (the record has no `Added after Discussion` entries)
- G1: find first what gave the refusal.
- G2: a hub's config says whether its tier 3 is billed, and a silent hub keeps today's rules.
- G3: where tier 3 is not billed, a run's agent runs one fully named test with no leave.
- G4: there, a call that names no test or several is refused for a run's agent, and the refusal names the one-test form.
- G5: where tier 3 is billed, nothing changes.

**Per change**

| Change | Traces to |
|---|---|
| `billed` key: decoding and its two config refusals, `Tier.Billed`, `Config.BillsTier`, `keynames.go`, template and doc text, `config_test.go` rows | G2 |
| `tierDeclaration` reads the setting, so an unbilled tier 3 carries and may keep a test cache | Forced by G2: existing behaviour keyed on "billed" now follows the setting |
| `--copies` key check, and `harden-live` through `LiveKey.Billed`, with their tests | Forced by G2, same reason |
| `onetest.go`: `runAgentRefusal`, `oneTestRefusal`, `OneTestCall` and one matcher per counter kind | G3 and G4. The config key is not limited to .NET, so each declared runner needs its own form |
| `orch` field and exemption | G4, which refuses "a run's agent" only |
| `refusedInProcess` in the detached front, and the integration step and rig setting | Forced by G4: the runner does not know the calling strand |
| `RefusesRunAgentCall` judges args and strips quotes | Forced by G4: it must agree with the gate |
| `runsTmuxTier` becomes `runsTier` | Forced by G4: a second tier number needs it |
| Darn fragment, `Tier3TestCall` in `darnengine` and `darnwiring.go`, `stencils.go` comment, wiring test rows | G3, with G5 held by the `else` branches |
| `loom-fragment-run-limits.md` bullet | G3 and G4. Its last sentence restates G5 |
| `docs/dotnet-hub.md` section | G2, G3, G4 |
| `cli_test.go` rows | G3, G4, G5 |

**Per decision**
- G1: built by commit `1a1c7baaf`, whose message names the writer's Step 4 text as the source. The fragment's old text supports it, and so does the entry's own finding that no code on `main` refuses the call.
- G2: the config key, plus the carry, copies and harden edits it forces.
- G3: the matchers, the darn fragment and its wiring.
- G4: `oneTestRefusal`, the front check and the call judge.
- G5: `OneTestCall` returns "" on a billed or undeclared tier 3, so no refusal applies. The fragment keeps its old text there, and `cli_test.go` has the row `billed_tier3_no_test`.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

**Outside my lens, for the owners of the others**
- `pattern/PATTERN-gate-slot.md`, under "Gate carry", still says `gateslot.BilledTier` is never skipped on a green record. The diff leaves that text unchanged.
- `contracts/stencils/gatefix/gatefix-body-card.md:36` gives the fixer `FullyQualifiedName~<name>` for any `tier<N>`. The new rule refuses that form on an unbilled tier 3.

**Tool calls:** none. No throwaway repository was created.
