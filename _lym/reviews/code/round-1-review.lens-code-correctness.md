```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff, every changed function or branch run with concrete inputs.

## Functions and branches run

**`internal/gateslot/baseline.go`**

| Branch | Case | Result |
|---|---|---|
| `foldPackage`, no baseline | first landing c1 | Correct: sources and `Landed` set |
| `foldPackage`, costlier landing | git 50 against baseline 30 | Correct: only `Landed` moves |
| `foldPackage`, one count lowered | baseline git 30 / processes 40 from c1; c4 measures git 20 / processes 60 | **Wrong**: F2 |
| `foldPackage`, CPU lowered or first on a host | c5, c3 | Correct |
| `foldPackage`, raise that ends | c6 | Correct: tiers reset, all fields fresh |
| `foldPackage`, another task's raise is live | early return | Correct: untouched |
| `foldPackage`, baseline from before the fields | nil maps, nil source | Correct: maps made, a figure left alone keeps no source |
| `foldPackage`, empty commit | commit `""` | Correct: rendered as unnamed |
| `LandedCost` JSON | embedded `FigureSource` and `Cost` | Correct: no key clash, no custom marshaller |

**`internal/gatecli/ratchet.go`**

| Branch | Case | Result |
|---|---|---|
| `baselineOf` | own tier, covering tier, none | Correct |
| `riseOrigins`, no baseline | nil origins | Correct |
| `riseOrigins`, CPU rise, no landing on the run's machine | `Landed` nil | Correct |
| `riseOrigins`, count rise, own machine's landing older than another's | neve c1, later septim c5 | **Wrong**: F3 |
| `riseOrigins`, record without sources | falls back to `CountsLoweredBy` / `CPULoweredBy` | Correct |

**`internal/gateslot/budgetrecord.go`**

| Branch | Case | Result |
|---|---|---|
| `originsText`, empty | nil origins | Correct: `""` |
| `originsText`, baseline from a covering tier, no landing | run tier0, baseline tier2 | **Wrong**: F4 |
| `originsText`, mixed | count has a landing figure, CPU has none | **Wrong**: F6 |
| `originsText`, CPU value | user 0.1 + system 0.2 | **Wrong**: F7 |
| `sourceText` | empty host, commit, zero time | Correct |

**`internal/gatecli/tiers.go`, `counterkinds.go`**

| Branch | Case | Result |
|---|---|---|
| `filterInPlaceOfTargets` | no `{args}`; go-json only; vstest; two vstest tiers | Correct |
| `counterKindOf` | undeclared kind | Correct: empty words |

**`internal/planglyph`**

| Branch | Case | Result |
|---|---|---|
| `load`, nil `slotWait` | one minute | Correct |
| `load`, `slotWait` returns 0 | Codex caller | **Wrong**: F1 |
| `load`, slot timeout, limits error, go list error | error returned | Correct |
| `loadTypedReferences`, load returns nil error with no usable types | empty or errored packages | **Wrong**: F5 |
| `loadTypedReferences`, nil loader | dispatch | Correct |
| `memberReferences`, scan fails after a failed load | scan error returned | Correct |
| `callerCoverageFindings`, load failed and no reference found | finding still added | Correct |
| `NewSlottedIndex`, `NewQueuedIndex`, nil slots | loads without a slot | Correct |

**`internal/loomcli`**

| Branch | Case | Result |
|---|---|---|
| `callerWaitCap`, no strand | 250s fallback | Correct |
| `callerWaitCap`, Codex strand | returns 0 with no fallback | **Wrong**: F1 |

## Findings

**F1. BLOCKING, design. `internal/loomcli/wiring.go:399` (also `internal/planglyph/typesload.go:92-98`)**
- Summary: on Codex, `validate-plan` never takes a slot, even a free one, so every plan is judged by the weaker scan.
- Codex's `KeepWarmCaps` returns 0 with a nil error, so `callerWaitCap` returns 0. `load` passes that to `context.WithTimeout(ctx, 0)`.
- `Pool.Acquire` checks `ctx.Err()` before its first try for a slot, so it fails at once with "no gate slot held within 0s". The one-minute wait before this change worked, so this is a regression.
- The engine contract says a zero cap means the caller blocks to its end.
- Evidence: `codexengine.go:432-436`, `shuttleengine/engine.go:173-179`, `keepwarm.go:67-71`, `gateslot/pool.go:167-170`, `typesload.go:175`.

**F2. MEDIUM, design. `internal/gateslot/baseline.go:243-247`**
- Summary: one `CountsSource` serves all four counts, so a finding can name a landing that did not measure the baseline it reports.
- In the diff's own test rows, c4 lowers git calls 30 to 20 but measures 60 processes, and the process baseline stays 40 from c1. A process finding then says its baseline was measured at c4.
- This is the fact goal item 1 asks for. The test asserts only the shared source, so it does not catch it.
- Evidence: `ratchet.go:380-383`, `baseline_test.go:214-220`.

**F3. MEDIUM, design. `internal/gatecli/ratchet.go:356-364`**
- Summary: for a count, an older landing from the run's own machine is printed as "the newest landing's run".
- With neve's last landing at c1 and a later septim landing at c5, a finding on neve quotes c1. Counts do not depend on the machine, so c5 is the better stand-in for the parent tip. An existing rise that c5 carries is then blamed on the change.
- Evidence: `budgetrecord.go:308`, `PATTERN-test-speed.md:359` ("counts … which do not depend on the machine").

**F4. MEDIUM, design. `internal/gateslot/budgetrecord.go:304,311-314`**
- Summary: the way to measure the parent's cost names the baseline's tier, not the tier the finding's run used.
- A tier0 run judged against a tier2 baseline tells the parent to run `--tier 2`. That runs more tests than the tier0 run, so the two costs do not compare. It may also need tmux.
- Evidence: `ratchet.go:99-103,367`, where `Tier` is the holding tier; `report.go` keys the newest cost by the tier that ran.

**F5. MEDIUM, design. `internal/planglyph/typesload.go:219-224` (also `:196-197,214-215`)**
- Summary: a load that returns a nil error but no usable type information falls back to the scan with no `reference-scan-only` finding.
- `typedReferences` skips every package with nil `TypesInfo` and every file with a parse error, and never reads the packages' other errors. The scan then judges those files silently.
- The new `emptyTypesLoader` shows it: it returns `nil, nil`, every file goes to the scan, and the test expects no finding. A root with no `go.mod`, or subjects only in nested modules, is silent too.
- I read this from the code; I did not drive a real `go list` into it.
- Evidence: `typesload.go:240-248`, `testmain_test.go:14-20`, `glyphchain_test.go:1124-1130`.

**F6. LOW, design. `internal/gateslot/budgetrecord.go:311-312`**
- Summary: a mixed finding contradicts itself.
- With a count that has a landing figure and a CPU rise that has none, the line prints the count's newest landing and then says "no landing's figure to compare with is recorded". It should name the measure that lacks one.

**F7. LOW, design. `internal/gateslot/budgetrecord.go:308-309`**
- Summary: the landing's CPU time prints at full float precision.
- `CPUSeconds()` sums two floats, so 0.1 + 0.2 prints `0.30000000000000004`, beside rises that `RisesText` rounds. The test uses 6.5, which hides it.
- Evidence: `testcost` `Cost.CPUSeconds` (line 107), `budgetrecord.go:374-379`.

**F8. MEDIUM, design. `internal/loomcli/wiring.go:399`**
- Summary: the default 250-second wait outlasts the Bash tool's default timeout, so an agent that runs the verb as its stencil says can lose the answer.
- lym leaves `BASH_DEFAULT_TIMEOUT_MS` at Claude Code's default, which this session's tool text gives as 120 seconds. The self-check stencil shows a bare `lym loom validate-plan`, and none of the `validate-plan` stencil lines I saw name a timeout.
- On a full pool, the old call fell back after 60 seconds, inside that limit. The new one is still waiting when the limit passes. The load can add up to 3 minutes.
- I did not test what the tool does at that limit.
- Evidence: `claudeengine/command.go:133-137`, `loom-fragment-self-check-plan.md:8`, `typesload.go:34`.

## Tool calls

1. Read `Pool.Acquire`, `Pool.Limits`, `GateSlots` and `testcost.Cost`: the context lacked how an expired context behaves and whether the embedded JSON keys clash.
2. Searched the Bash timeout constants, the stencil lines that run `validate-plan`, the readers of `request.targets`, the `baseline_test.go` helpers and `go.mod`'s `lymnet` line: none was in the context. It exited 2 only because `go.work` does not exist.

I created no throwaway repository.
