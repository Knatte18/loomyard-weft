```yaml
lens: code-scope
outcome: reported
```

Task: lens code-scope, tracing every change in `50dcbeaf6..HEAD` to the decision record's goals (no plan exists) and its Added after Discussion entries.

**Per change: the decision it traces to**

| Change | Trace |
|---|---|
| `internal/webstercli`, `webstercore`, `websterengine` and the `lym webster` command deleted | G3 |
| `cmd/lym/*_test.go` lint tables | forced by G3 |
| `weaverengine` `git.go`, `gitreads.go`, `renametooling.go`, `keynames.go` and their tests | G1 |
| `active.go` replaced by `runstate.go` | G1, G5 |
| Consumers and tests of `ParseVerifyFailures` now on `runplan` | G1 |
| Secret file check in `weaverengine` `record.go`/`resume.go`, `RunDeps.SecretPaths`, `loomcli` wiring, `shedrecipe` seam check | A1(1) |
| Removals in `runplan`, `batcher`, `gatefixer`, `verifytree` | G2 |
| Adapter, wiring, geometry, `cliwire`, `cardverify.RunCards`, `fabricengine` command classifier and RefScanner, `gateslot` helper, `loomcore.RunCommitWebster` | G4, or forced by G3 |
| `AuditForksIncremental`, write events, fork deny hook, their fixture and golden file | A1(3), or forced by G3 |
| `fabriccli` merge-in warning reads Weaver only | G4 (run-in-flight check), G5 |
| `reportengine` phase `webster` to `weave`, Webster state file and legacy row dropped | G4 (reports), G6 |
| `tools/tokencount` calibration, profile report and fork tallies | G4 (token counting) |
| `tools/forkaudit` deleted | G4/G6; not named by the record, but it reads only Webster forks |
| `arras.implementer` and `webster.yaml` retired, `configreg`/`configsync` support for an ownerless module | G5 |
| Gate key `webster` to `weave`, `webster-fix` dropped, old `verify_gate` value refused | G7 |
| Agent role and segment colour to `weaver` | G6 |
| Halt-reason finding and `origin: webster` removed from `burlerengine`, stencils, `shedadapters` | forced; only Webster wrote it |
| Stencils, specs, recipes, docs, PATTERN pages, glossary, sandbox suites | G6, or forced |
| Test literals in `boardengine`, `hubview`, `creelengine`, `claudeengine`, `testkit` | G6/G9, or forced |

No change traces to none.

**Per decision: the changes that build it**

- **G0:** all of the above together.
- **G1, G3, G4, G7:** built, rows above.
- **G2:** built, except finding 3.
- **G5:** built in code; one spec still describes the choice (finding 1).
- **G6:** built, except findings 1, 2 and 4.
- **G8:** kept. The diff touches nothing under `docs/research` or `docs/benchmarks`. The deleted testdata belongs to deleted tests.
- **G9:** the hit accounting is incomplete (findings 2, 4 and 5).
- **A1(1), A1(2), A1(3):** built. (2) and (3) are removals with nothing added.

**Findings**

1. **MEDIUM, scope.** `contracts/specs/shed-recipe-spec.md:45-48`: the shipped spec still says the `Implementer` engine builds its row "with the implementer its `implementer_setting` key's `module.key` setting names from a closed table", and "Every choice builds the same row". G5 removes that choice and G6 asks for shipped texts to follow.
   - Evidence: `contracts/specs/shed-recipe-spec.md:45-48`; the `arras.implementer` retirement in `internal/loomengine/arras.go`.
   - Fix: delete those sentences.

2. **LOW, scope.** `contracts/stencils/shed/shed-template-driver-guide.md:36`: the shipped driver guide says a resolved conflicted merge-in "is refused by record-batch". That was a `lym webster` verb, and A1(2) drops the check of a fixer's merge without replacement.
   - Evidence: that line; the `websterInFlightWarning` text removed from `internal/fabriccli/merge_verbs.go`, which named `lym webster record-batch`.
   - Fix: remove the claim, or state what Weaver does.

3. **LOW, scope.** `internal/batcher/estimate.go:85-96` and the `base` parameter at `internal/batcher/batcher.go:34`: `StartBase` describes "the orchestrating session's start context", which Weaver's cold strands do not have. Every production caller under `internal/` now passes a zero value, so the type and parameter carry nothing. G2 asks to remove what only Webster called.
   - Evidence: `internal/runplan/pending.go:27` and `:71`, `internal/weaverengine/resume.go:477`; the deleted `tools/tokencount/calibrate.go` was one user of real values.
   - Not verified: which callers outside that tool filled it at the base commit.
   - Fix: drop the type and parameter, or report it as left alone.

4. **LOW, scope.** Comments still describe two implementers or Webster's Master, which G6 and G9 cover:
   - `internal/loomshed/interruptpolicy.go:22-23`: "leftover Master", "kills the in-flight Master"
   - `internal/lymdirs/dirs.go:328`: "what both implementers share"
   - `internal/preflightshed/doc.go:21`: "both implementers' batch profiles"
   - `internal/fabriccli/doc.go:179`: "the active implementer's run"
   - `internal/runplan/conflict.go:152`: "begin-batch"
   - Fix: reword each for Weaver alone.

5. **NIT, scope.** `docs/logging-inventory.md:25,73,91,104` still names `webster` and the deleted `internal/websterengine/recordbatch.go`. It is a dated measurement, but it lies outside the two directories G8 exempts.
   - Fix: account for it by name in the change description, or update it.

**Coverage limits**

- The output of call 6 was cut to a preview, so its checks of `tools/tokencount/count_test.go:261` ("webster forks"), `RunInFlight`, remaining `AuditForks` callers and commit trailers were not seen.
- The diffs of `loomcli`, `loomshed`, `shedrecipe` part 2, `sheddriver`, `shedengine`, `shedtransient` and `shuttleparity` were read only in part or not at all.
- "No change traces to none" holds for what was read.

**Tool calls (6 of 6)**

1. Changes under testdata, research, benchmarks and `testkit`: needed for G8.
2. Declarations changed in `tools/` and `sandbox/`: those pieces were unread.
3. Diffs of `boardengine`, `reportengine`, `hubview`, `creelengine`, `fabriccli`: unread; output capped.
4. Diffs of `burlerengine`, `loomcore`, `claudeengine`, `standalonegeom`: unread; output capped.
5. `shed-recipe-spec.md` lines 38-56, `runplan/geometry.go` and `StartBase` callers: needed for leftovers under G2 and G5.
6. A combined check of the leftover candidates: only the `StartBase` part was visible.

No throwaway repository was created, and nothing was written or changed.
