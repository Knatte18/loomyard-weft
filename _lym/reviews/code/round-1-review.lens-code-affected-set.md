```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

## List: per change, the set found

1. **`runAgentRefusal` / `oneTestRefusal` (a run agent's `--tier`/`--upto` call of an unbilled `tier3`)**
   - Covered:
     - `runTest`, `cappedCall` and `RefusesRunAgentCall`.
     - The tests in `cli_test.go`, the detach integration step, and `gatecli/doc.go`.
     - Verify sites and `cardverify`: both strip the strand name (`internal/verifytree/verify.go:562`, `internal/cardverify/runner.go:70`), so `FailedTestsCall`'s grouped `-run` is not refused.
     - `loom-fragment-external-tools.md` and `burler-step-fix.md`: both already ask for one test.
   - Not covered:
     - `gatefix-body-card.md` (F1).
     - The ways forward printed by `tierTestsCall` and `unrunProjectLines` (F2).
     - The run-call rule in `loom-run-calls-spec.md` and the `lym loom decision add` help (F6).
2. **`RefusesRunAgentCall` now reads the words after `--`**
   - Covered: `RunAgentCallJudge`, its wiring in `raddlewiring.go` and `layoutseams.go`, and the doc comment.
   - Not covered: `gateCallWords` in `boardengine`, which supplies the words (F3).
3. **`gate.tiers.tier3.billed`, `Tier.Billed`, `Config.BillsTier`**
   - Covered: decode, key name, `template.yaml`, `gateslot/doc.go`, `tierDeclaration` (which feeds both carry and test cache), the copies check, `hardenLiveKey`, `CheckCampaign`, `docs/dotnet-hub.md`.
   - Not covered:
     - `pattern/PATTERN-gate-slot.md` (F4).
     - The "below tier3" wording in `run.go` and `reinterpret.go` (F5).
     - `loom-plan-spec.md:361` (F7).
4. **`counterKind.oneTest`, `junitCounterKind` signature:** all five kinds and both call sites are covered.
5. **`runsTmuxTier` renamed to `runsTier`:** every reference is updated.
6. **`LiveKey.Billed`:** the producer, the consumer and both tests are covered.
7. **`tier3_test_call` marker, `DarnInputs.Tier3TestCall`:** `makeChangeList`, `darnwiring.go`, the fragment header, the `stencils.go` comment and the wiring test are covered. The non-gated fragment has no leave rule, so it needs none.
8. **PATTERN declarations, commits:** no PATTERN change is declared, and no commit carries a departure trailer. The entry is labelled `enhancement`, so I raise no missing `Root-Cause:` trailer.

## Findings

**F1. MEDIUM, design. `contracts/stencils/gatefix/gatefix-body-card.md:36`, also lines 44 and 47**
- The card gate's cold fixer is told to re-run a failed C# test with `--filter 'FullyQualifiedName~<name without arguments>'`. For a failure outside any test, or a build failure, it is told to run `lym gate test --tier <N> <package>` with no filter.
- The fixer is a non-orch strand, so on a hub with `billed: false` and `tier3` on its card key the new rule refuses all three forms. The prompt orders calls the gate rejects.
- For the C# case the fixer can follow the refusal's one-test form. For the other two it has no permitted check.
- Evidence: `gatefix-body-card.md:36,44,47`; `internal/gatecli/onetest.go:35-48`; `vstestFullName` in the same file, which rejects `~`.

**F2. MEDIUM, design. `internal/gatecli/cardtiers.go:248-266` (`tierTestsCall`) and `internal/gatecli/dotnetscope.go:193`**
- Both print a "way forward" call that the new rule refuses.
- `tierTestsCall` renders `-- -run '^(A|B)$'`. `anchoredLiteral` admits no parentheses, so even a single name is refused. A command without targets gets a bare `--tier 3`.
- `unrunProjectLines` prints `lym gate test --tier 3 [project]` with no filter when `tier3` is the lowest tier that reaches the project.
- These lines follow a passing or failing card or `own` call, whose reader is a run agent. The gate therefore steers the agent into its own refusal.
- Evidence: `cardtiers.go:248-266`; form documented at `stepsdoc.go:68-71`; `dotnetscope.go:193`; `onetest.go`, `anchoredLiteral` and `goOneTest`.

**F3. MEDIUM, design. `internal/boardengine/outsidesteps.go:146-172` (`gateCallWords`)**
- The word splitter feeding `RefusesRunAgentCall` was written for a judge that ignored the words after `--`. That judge now reads them, so permitted one-test calls raise the "the hub's gate refuses a run's agents" warning.
- Outside a code span, `lym gate test --tier 3 -- --filter FullyQualifiedName=A.B.C` is cut before the filter value. That value is no flag, no path and not the value of a listed gate flag. The judge sees `--filter` with no value and refuses.
- Inside a code span, `strings.Fields` breaks a quoted value at its spaces, so the recommended nextest form `-E 'package(=x) & test(=y)'` and a vitest name with spaces are judged refused.
- The warning tells the author to move the call to the orch, which is the round trip the entry sets out to remove.
- Evidence: `outsidesteps.go:146-172`; `internal/gatecli/cli.go:215-235`; `onetest.go`, `nextestOneTest`. The new `words` rows in `cli_test.go` cover only a value without spaces.

**F4. MEDIUM, consistency. `pattern/PATTERN-gate-slot.md:34`**
- The background still says "`gateslot.BilledTier`, a manual tier and every tier of a gate key whose `gate.gates.<key>.reuse` is false are never skipped so".
- With `billed: false`, `BilledTier` is carried on a green record (`internal/gatecli/tierrun.go:323`, `internal/gatecore/green.go:21-23`). The rule document now contradicts the code.
- The diff corrected the same sentence in `gatecli/doc.go` but not here.

**F5. LOW, consistency. `internal/gatecli/run.go:476`, `internal/gateslot/reinterpret.go:22,52-55`**
- The copies refusal still says "--copies runs one tier below tier3" and "set the key to one tier below tier3".
- `RetireHardenLiveCopies` says `harden-live` "must name one tier below tier3". It also flags an entry equal to a `harden-live` of `[3]`, because it compares with the constant and never reads `billed`.
- An unbilled `tier3` is now valid in both places, as `template.yaml:44` says.

**F6. LOW, consistency. `contracts/specs/loom-run-calls-spec.md:41-43`, `internal/loomcli/decisioncmd.go:64-69`**
- Both tell the parent to record no call asking a run's agents for a run the gate refuses, but name only the whole tmux tier.
- A `tier3` run of several tests on an unbilled hub is now refused the same way, and `loom-fragment-run-limits.md` lists it beside the tmux tier. A parent can still record a call for it that the run cannot carry out.

**F7. LOW, consistency. `contracts/specs/loom-plan-spec.md:361`**
- The spec shipped to every hub says "Tier 3 tests drive a real LLM or a real desktop session; no gate runs them."
- On a hub with `billed: false` that is false: its `tier3` holds slow tests, and `template.yaml:44` allows it on `harden-live`.

## Tool calls

1. Read the card fixer body, the external-tools and red-check fragments, the harden texts, and passages of `loom-plan-spec.md` and `loom-run-calls-spec.md`. My context held only their grep lines.
2. Searched for `StrandNameEnv` and `FailedTestsCall` uses and Go-rendered `--tier` calls, to see which child processes count as run agents. The manifest lacked them.
3. Searched `pattern/`, docs, specs and packages for "billed" and "below tier3" statements. My earlier search did not cover `pattern/` or Go comments.
4. Read `tierTestsCall`, `unrunProjectLines`, `stepsdoc.go` and the decision help. Call 2 showed them as printers of `--tier` calls.
5. Read the way forward in `budgetrecord.go`, and searched the hub docs, the overview and leftover names. This confirmed there are no further stale members.

I created no throwaway repository.
