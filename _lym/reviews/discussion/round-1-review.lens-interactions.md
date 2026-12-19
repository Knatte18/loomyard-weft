```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens of the fork review over the decision record pair.

**Pairs checked**
- D2 (fallback rows go to `tier0`) × D4 (`TestFallbacksOverAScriptedFarm` keeps one flow) × D5 (delete by outcome on the same branch): broken. See F1.
- D2 (peer stay-here subtests go under D5; a missing `farmcore` case becomes a board note) × Goal, done-when and D5 ("the `gatecli` decision over that answer stays tested"): broken. See F2.
- D4 (peer-link and own-user flows merge) × D7 (before and after `tier1` figures): broken. See F3.
- D7 (after figures, processes after not above before) × Open risks (`farm-keep-runs-on-septim` adds a `tier1` farm-kit test to `gatecli`): broken. See F4.
- D2 (new `tier0` farm table in a new `gatecli` file) × Constraint (no test-count raise for a cut package) × D6 (deletions in one card per package): broken under card gates. See F5.
- D2 (the `gatecli` function keeps reads and effects and builds a fact struct) × Constraint `PATTERN-file-length` ("no production file of either package grows"): at risk. See F6.
- D2 (rule moves into `gatecore`) × D6 (the redundancy report decides deletions): at risk. See F7.
- D2 (`gatecore` baseline raise) × Constraint `PATTERN-test-speed` (cut packages not raised): held, since the raise touches `gatecore` only.
- D2 × Constraint `PATTERN-leaf-packages` and `PATTERN-test-only-code`: held.
- D3 (rig files; farm helpers move into a Linux test file) × D4 marker rule: held. Support files carry no marker, and the live rig file keeps its tests.
- D3 `tier0`-purity bound × D4 `tier0` folds: held as review-checked.
- D4 marker rule × D4 merge of peer-link and own-user flows: held. Both tests are `//lym:only finalize`.
- D4 marker rule × D5 "every `//lym:only` marker on a kept test" (.NET `upkeep`, Python `finalize`): held.
- D4 `tier0` CLI-refusal table × D5 wording-pin deletion: held, provided the rows assert Go-filled values.
- D5 `TestFarmPair` kept × D5 wording rule: held. Static parts of its assertions go, the Go-filled users stay.
- D1 (`reportengine` folds only) × D3 history builder × D4 one `Compute` per report × D5 seam test kept × Constraint `PATTERN-test-stand-ins`: held.
- D6 (`-tags tier0,tier1`, a hand run without `--gate`) × D4 marked and Linux-only tests: held. A call without `--gate` runs the marked tests.
- D7 before call × Notes "rig card first": held. The before call precedes the first card.
- D8 × D5: held.

**Findings**

F1 — MEDIUM, design. Location: D2 "Farm fallback outcome" with D4 and D5.
- The scripted-farm harness checks ordering on every case, not only outcomes. `runFallbackCase` has the executor's `observe` require one held local slot and the farm lease already released during each local attempt.
- Each branch reaches its local attempt by its own path: crash or shortage rerun via `rerunAfterFarm`, budget rerun via `rerunOnFarm` then `rerunOnLocalSlots`, a moved tool-skip via `runSkippedHere`, kept-off via `rerunOnPeer`.
- A `tier0` row holds the decision, not the release-before-local or slot-held ordering. D5 deletes a case once a row "asserts the same outcome", and D4 keeps one flow, so the ordering stays checked on one branch only.
- That breaks the Goal's "keeps every rule tested".
- Evidence: `internal/gatecli/farmroute_integration_linux_test.go:383-389` (`executor.observe`, `requireHeldSlot`); `internal/gatecli/farmroute.go:476-520`, `591-614`.
- Fix: D4 states that the kept scripted flow keeps one case per local-attempt path, or D5 counts these ordering assertions as part of a case's outcome.

F2 — MEDIUM, design. Location: D2 bound ("a peer-choice or route case `farmcore`'s tables lack is filed as a board note").
- That rule deletes the `gatecli` subtest and leaves the case untested while a note waits. This contradicts the Goal and the done-when "No rule is left untested".
- Separately, the four deleted `stayWithNoFarm` subtests are the only named check that `gatecli` turns a `farmcore.PeerChoice` bar into its stay line (`lym peer approve`, `gate.farm.peers`). D5 says that decision "stays tested", but no row or flow is named to hold it.
- Evidence: `internal/gatecli/farmpeerlink_integration_linux_test.go:155-187`; `lymnet/farmcore/peers_test.go` rows (`NoApprovedEntryIsNoneApproved`, `NoMatchWithTheListUnsetIsUnmatched`, `TwoMatchesWithTheListUnsetAreUnmatched`).
- Fix: a subtest whose `farmcore` case is missing stays until that row exists, and D2 names the table that holds the bar-to-stay-line rendering.

F3 — MEDIUM, design. Location: D4 merge "when they share a rig" × D7.
- `TestAnOwnUserRunnerTakesRunsOverThePeerLink` skips whole at its top on a host with no subordinate ids, no uidmap or `no_new_privs`, and inside a farm run. The peer-link test has no such skip.
- Merged as written, the peer-link steps skip with it on such hosts.
- On such a host D7's after figures then drop because tests no longer run, not because they cost less. So "processes after not above before" passes on lost coverage.
- The same holds for D4's "a narrow `tier1` test becomes a step of a kept flow" when the kept flow is skip-gated: the memory-cap, Python and .NET tests skip without systemd, uv or dotnet. D4 constrains marker keys only, never skip prerequisites.
- Evidence: `internal/gatecli/farmlink_integration_linux_test.go:46-62`, `74-78`; `farmpython_integration_linux_test.go:203,216`; `tierrun_memorycap_linux_test.go:33`.
- Fix: D4 adds a step move only into a test whose skip prerequisites are the same as or narrower than the step's own. D7 states that the before and after calls run on a host where no `gatecli` test skips, or names the skipped tests beside the figures.

F4 — MEDIUM, design. Location: D7 × Open risks.
- `farm-keep-runs-on-septim`'s done-when adds a `tier1` farm-kit test to `internal/gatecli`.
- If this run merges its parent after that landing, between D7's before call and its after call, the after figures include the other task's new test. The criterion "processes after are not above its before figure" then fails, or compares different test sets.
- D7 does not say whether the before call is re-run after a parent merge or how such a test is accounted for. `PATTERN-test-speed`'s cost-finding way forward is itself a parent merge.
- Evidence: decision record D7, Open risks, the D7 acceptance criterion; `farm-keep-runs-on-septim` board entry done-when.
- Fix: D7 re-reads the before figures after any parent merge that changes `internal/gatecli`'s tests, or names the merged-in tests beside the figures.

F5 — LOW, design. Location: D2 "rows in a `tier0` table there" (new file) × Constraint "neither cut package's test count … is raised" × D6.
- A new farm table is a new top-level test in `gatecli`. D6 puts the narrow-test deletions in one per-package card.
- A D2 card that lands before that deletion card raises `gatecli`'s count above the merge base, and the count gate fails that card's call. The constraint forbids a raise for the cut package.
- `TestFarmRerunCause` already exists as a `tier0` table over the farm helpers, so the new table may not be needed.
- Evidence: `internal/gatecli/farmroute_test.go:228`; `pattern/PATTERN-test-speed.md:424-429`.
- Fix: D2 puts the farm rows in the existing `TestFarmRerunCause` table, or a table of the same file, or makes each card net non-positive in test count.

F6 — LOW, consistency. Location: Constraint `PATTERN-file-length` "no production file of either package grows" × D2.
- D2 keeps the reads and effects in the `gatecli` function and adds a fact-struct build plus a call.
- The call sites sit in files at 994 and 995 lines, so an extraction can grow its caller's file. The constraint then refuses a change D2 asks for.
- Evidence: `wc -l` gives `internal/gatecli/tierrun.go` 994 and `internal/gatecli/run.go` 995.
- Fix: narrow the constraint to `PATTERN-file-length`'s cap, or state that the extraction must net-shrink its caller.

F7 — LOW, design. Location: D6 × D2 and D5.
- The `-pkg ./internal/gatecli` run judges a candidate over blocks of `gatecli`'s own files only. A decision D2 moves into `gatecore` leaves those blocks, and rows in `gatecore` are not `gatecli` tests.
- So a `gatecli` test deleted because a `gatecore` row holds its rule is neither a candidate nor necessarily on the "no coverage" list. D6's hand-judgment clause covers only those two groups.
- Evidence: `pattern/PATTERN-test-speed.md:456-457`; record D6.
- Fix: D6's hand judgment against D5 also covers tests the report does not list.

Tool calls:
1. Rest of `lymnet/farmcore/peers_test.go` rows and the skip scope of `farmlink_integration_linux_test.go`: the manifest held only the first half of the rows and none of the own-user skip.
2. Grep for the test-count check in `gatecli` production files: to see which calls judge the count. It found only `baselineraise.go`, which was inconclusive.

No throwaway repository was created.
