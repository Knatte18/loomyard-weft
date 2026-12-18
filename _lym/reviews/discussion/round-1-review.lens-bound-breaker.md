```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked every bound, guarantee and claim about existing code that the decision record states.

**Claims attacked**
- D1: "no existing field changes meaning; every existing registration keeps compiling and behaving." **Held.** D2 and D3 only add fields.
- D2: "the mark is part of the shape's name, which keys the template slot, so a one-repository base never shares a key with the two-origin base." **Broken** (F1).
- D2 bound: "a copy of a two-origin template runs the same git commands per copy as today." **Held**, as long as the upstream-following branch stays off the two-origin path.
- D2 bound: "a template carries no default-branch option." **Held.** It is a pure restriction.
- D2 and Constraint: the template check reads `refs/heads/&lt;branch&gt;` and the fold's `push --force origin HEAD` ignores the configured push refspec. **Held.** In my git 2.53.0 scratch run, `push origin HEAD` updated `refs/heads/main` and not `refs/lym/heads/main`, and only `push origin main` used the refspec.
- Constraint: every hubforge clone pushes its walk's board commit right after `CloneAndWire`. **Held**, per `internal/hubforge/hub.go:389`.
- D3 bound: `CloneSecond` called from a build function fails. **Held.** It calls `tb.TempDir` (`hub.go:346`) and `RegisterTeardown`, which calls `tb.Cleanup` (`hub.go:453`); `templateBuildTB` refuses both (`template.go:354`, `template.go:362`).
- D3: after the second clone, the build brings the first board to the tip and checks both. **Held.**
- D3: the copy "brings the second hub's board to that pushed tip, so both boards are clean against their upstream." **Broken as stated** (F2).
- D3: both hubs stand under the copy's root with remotes naming the copy's bares. **Held.** `relocateHub` rewrites text files and link targets, then verifies no file still names the template root (`template.go:546-619`).
- D4: tests whose start hub holds the same "pairs, options, anchor and hub kind" can share a registration. **Broken** (F3).
- D5: a copy costs about seven git processes. **Held** for one-hub templates. A second-clone copy costs more (fold plus the second board's move); the figure is only a rationale.
- D7: an uncached tier-2 run's `measured` time shows the run reached the tests instead of Go's test cache. **Held as a check, wrong in mechanism** (F4).
- D7 and Constraint: the tier 2 run covers tiers 0–2. **Held.** `_bolt/_lym/config/gate.yaml:33` sets `LYM_TEST_TIER: 0-2`.
- D7: the merge-base before run makes a part's fall its own, whatever another landing does. **Held.**
- D2 criterion: battencli's tier 2 `git_calls` after part 1 "is no higher" than before. **Broken** (F5).
- D8: moving pair adds into a build function removes more call sites than it adds. **Held.** With two copies: four sites before, two or three after.

**Findings**

- **F1 — MEDIUM, design.** Location: `decision-record.md`, D2, first paragraph.
  - The claim that the one-repository mark, as part of the shape's name, keys the template slot is false.
  - A registration's slot is keyed by `Registration.Key` alone (`internal/hubforge/template.go:139`).
  - `Shape.name()` keys only `shapeRegistrations` for the closed `Shapes` set (`template.go:85-103`), and D2 leaves that set unchanged.
  - Counterexample: a one-repository registration and a two-origin one with the same anchor and pairs collide only when the authors give them the same `Key`. `slotFor` then fails (`template.go:146-148`), whatever the shape name says.
  - The same holds for templates that differ only in the second clone (D3): nothing but `Key` separates them.
  - The D1/D2 acceptance criterion "each copy gets its own template" therefore holds trivially, by distinct Keys, and tests nothing D2 adds.

- **F2 — MEDIUM, design.** Location: `decision-record.md`, D3, the copy step.
  - "Brings the second hub's board to that pushed tip" cannot be a fast-forward.
  - The fold amends the board's tip commit (`template.go:478`). The amended commit is a sibling of the second board's HEAD, not a descendant.
  - After relocation, the second board's `.lym-warp` working-tree file differs from its HEAD blob, so it is dirty.
  - So `pull --ff-only` or a merge fails or diverges. Only a reset or a forced checkout to the fetched tip gives the "clean against upstream" end state, and D3 names neither.

- **F3 — MEDIUM, design.** Location: `decision-record.md`, D4, the grouping key.
  - The key "pairs, options, anchor and hub kind" leaves out state a template cannot carry.
  - `internal/battencli/catchup_integration_test.go:217-220` sets `t.Setenv("BOARD_SKIP_GIT", "1")` before `NewOneRepoHub` and `AddPairWith(... SkipPush)`.
  - fabriccli tests set `FABRIC_SKIP_PUSH` around pair work (`removelanding_integration_test.go:196-199`, `weftskippush_integration_test.go:37`).
  - `AddOptions` carries function fields, `BackoffSleep` and `Hold` (`internal/fabricengine/add.go:31`, `add.go:57`), which no build can share across tests.
  - A build function may not call `Setenv` (`template.go:358`), so two tests with equal pairs and options can still need different start hubs.
  - D4 has no rule that keeps such tests per test.

- **F4 — LOW, consistency.** Location: `decision-record.md`, D7, second paragraph.
  - The rationale says a cached run "would replay an old cost line". In fact lym drops a cached package's cost (`internal/gatecli/counters.go:313`, `counters.go:346`), and `measured` is the run record's start time (`internal/gatecli/report.go:313-314`).
  - So the measured-time check works, by absence, not by detecting a replayed line.
  - "Uncached" names no mechanism. `--no-carry` (from `lym gate test --help`) is what keeps lym from carrying the tier. Per `internal/gateslot/doc.go:59-65`, `-count=1` holds only under specific carry settings.
  - Counterexample: a carried or cached run leaves the previous `latest`. A reader who checks only that a `measured` value exists, and not that it equals this run's start, takes a stale figure.

- **F5 — MEDIUM, design.** Location: `decision-record.md`, Acceptance criteria, the D2 battencli bullet (also D7's "processes falls by at least as much" and "sleep_seconds does not rise").
  - Strict "no higher" comparisons between two single runs break on run-to-run noise.
  - lym's own cost ratchet treats these counts as noisy: a count is over only when it exceeds the baseline by more than both a margin share and a floor (`internal/gatecli/ratchet.go:114`, `ratchet.go:128-131`).
  - Counterexample: battencli's parallel tier-2 tests with push retries or pollers produce a few more git calls on the after run with no code change, and the criterion fails part 1 for nothing D2 did.
  - The criterion needs the ratchet's tolerance, or several runs.

**Tool calls**
1. `internal/gatecli/ratchet.go:100-140` and the `LYM_TEST_TIER` lines of `_bolt/_lym/config/gate.yaml`: my context lacked the cost ratchet's noise tolerance and the tier 2 env that the record's tier fact rests on.

I created no throwaway repository.
