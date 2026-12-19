# Support log — test-cut-loom-plan

## Interview

### Turn 1 — board and peers

The session ran autonomously, with no advisors.
Read the entry, the `test-cut` project, `git-reads-in-process`, `test-growth-guard` and `test-cut-shed`, and `lym loom peers`.
No `Decision for test-cut-loom-plan:` note exists.
The peer `test-cut-shuttle` record served as the shape for this one, so the sibling runs read alike.

### Turn 2 — exploration

Four explore subagents mapped `loomcli`; `planglyph` and `planparser`; `loomrecipe`; and `loomengine` and `burlerengine`.
Findings that shaped the design:

- `loomcli` already moved its rules into `internal/loomcore` and cut its hub flows in five earlier commits; most of its 323 tests are `tier0`, many already tables, with narrow verb, arm and predicate tests and overlaps with `loomcore` rows.
- `planglyph`'s eight `tier1` tests make its 1211 git calls; its decisions are already pure, bar the git failure mapping.
- `planparser`, `loomrecipe` and `loomengine` run no git; their cut is a fold.
- `burlerengine` carries about 1300 lines of prompt wording tests and narrow record-move tests; its `tier1` and `tier3` tests guard what no `tier0` test can.
- `docs/benchmarks/test-redundancy.md`'s sections for these packages are stale.
- `pattern/PATTERN-sole-parsers.md` names `TestValidate_GoldenFixture_ZeroFindings`; other docs naming tests are dated research reports.

### Turn 3 — decisions

Settled D1 to D8 by auto-pick; see the question ledger.

### Turn 4 — lens review

Six forks reviewed the record; each returned a report.
Duplicates across lenses are merged into one line.

- interactions, walkthrough, bound-breaker — D2 and D5 both named burlerengine's "outcome mapping": fixed; D5 now deletes only the shuttle's own session classification, and D2 keeps burler's mapping over it.
- interactions, walkthrough — the `loomrecipe` shed flows against D5's deletion of shedengine routing: fixed; D4 says the flows assert routes the recipe's rows and settings decide, and D5 deletes only generic routing mechanics.
- interactions — `testdata/glyphchain` legs could lose their fixture: fixed; D4 lists the legs the real-git flow keeps, D5 deletes a subdirectory only once no leg reads it, and a criterion checks each leg.
- interactions — planglyph's git-call criterion could pass on `git-reads-in-process`'s landing alone: rejected; the two-test count criterion proves the fold, and D6 names any such landing.
- walkthrough — packages with no `tier1` test have no `tier1` figure: fixed in D6 and its criterion.
- bound-breaker — `package_costs` could hold another run's newest cost: fixed; D6 reads the report with `--slug` and takes the entry whose `measured` time and host match the run's own call.
- walkthrough — `lintfamily` had no family to fold into: fixed; it stays as its own flow.
- bound-breaker — the lowered `builderCallCap` meets a parent landing that adds a site: fixed; the cap is counted after the run's last parent merge.
- bound-breaker, leanness — the export-for-test open risk described an impossible case and held a rule: fixed; D5 keeps every export another package's tests or a kit call, the risk is dropped, and Scope Out no longer speaks of forced kit changes.
- existing-paths — `cmd/lym/tiersleep_test.go` keys an allowlist entry on a `loomcli` test file: fixed; D8 covers guard allowlist entries, with a criterion.
- existing-paths — `//testtiming:keep` reasons in other packages cite a `loomcli` test file: fixed; D8 reaches keep reasons in any package.
- existing-paths — `planglyph`'s failure precedence and `ErrQuarryUnavailable` wrapping: fixed; D2 names the precedence and the facts, with a criterion row each.
- leanness — D7 restated `PATTERN-test-speed`: fixed; folded into a Constraints line, its one own rule moved into D2's bound, D7 removed.
- leanness — D1's commit list: fixed; dropped from the record, kept in Turn 2.
- leanness — Auto-mode assumptions pointed at the ledger and repeated Scope: fixed.
- leanness — the `PATTERN-sole-parsers` constraint governed packages out of scope: fixed; dropped, D5 keeps the named test.
- leanness — the `git-reads-in-process` risk repeated D6: fixed; trimmed to one line.
- leanness — D4's bound repeats the criteria: rejected; the bound is the rule the criteria check.
- board-scope — the entry's subagent-per-package line was lost: fixed in Notes for the plan writer.

## Rejected alternatives

- Moving `loomengine`'s seat-table builders and `burlerengine`'s prompt composers into structured pure models: a production refactor larger than the cut needs; a table over Go-filled values and chosen fragments covers their rules.
- Cutting `internal/loomcore`'s tests too: they are already rows over facts, the shape the method aims at.
- Folding `loomcli`'s `tier2` flows: each proves a tmux or real-driver path no lower tier holds.
- Deleting by `docs/benchmarks/test-redundancy.md`'s removable lists: the sections are stale and the coverage tool sees no assertions.
- Editing dated research reports that name deleted tests: they measure their day, as a benchmark does.

## Review rounds

### Round 1

- F1 — D2 left the `loomcli` candidates to the plan: fixed; each candidate now carries a verdict from the code, and none moves into `loomcore`.
- F2 — burler's pure function lacked the run-error branches and read order: fixed; D2 names the precedence, D5 keeps the run-error rows, a criterion checks them.
- F3 — D6's cost call could be carried: fixed; D6 prescribes `--no-carry`, a non-zero processes figure, and pins the tool facts.
- F4 — rows asked per case, finding and marker: fixed in D2's criterion and D4's `planparser` and `burlerengine` bullets.
- F5 — the `stencilpins` flow had no home: fixed; it becomes a step of the flow holding the `smoke_prebootstrap` steps.
- F6 — `EncloseAt` kept an inline precedence: fixed; it calls the same function, with the length check as a fact.
- F7 — the git failure was not stated matchable: fixed in the criterion.
- F8 — fixture deletion ignored tier0 readers: fixed in D5.
- F9 — snapshot zeroes: fixed in the Constraints table.

### Round 2

- F10 — three single-case `loomcli` flows and the origin-record heal case had no home: fixed; D4 names one home per flow.
  `brokerrun` and `resumerefusal` each stay as their own flow over the providerless hub, since their pair states differ and the broker rows cannot run in parallel.
  The `stencilpins` and origin-record heal cases become `lym loom step` steps of `TestLoomVerbsOverABadReedPair`.
- F12 — the notice-stamp verdict misread the per-seam wiring: fixed; D2 keeps the per-seam assertion, and D5 deletes only the stamp-format check.
- F13 — burler's function could not keep today's order: fixed; D2 places the assist copy, computes the fork audit inside the function and returns the ordered reads,
  and D4's engine flow reaches the caller's `errors.Is` classification.
- F14 — D6's `--slug` statement was false: fixed; D6 reads the report with `--slug` and cites `internal/gatecli/report.go`.
- F15 — the D2 criteria asked a row per branch: fixed; the every-branch clauses are gone.
- F16 — the `stencilpins` step's seed and the file that goes: fixed; the step has a place in the flow, reseeds a tapestry run, seeds the stencils, drops the status file and enters through `lym loom step`, and D4 names the file that goes.

## Question ledger

- Q1 (auto-pick): cut each package on its own, `loomcli` mainly by fold since its rules already moved. Picked as D1, from the earlier `loomcli` commits.
- Q2 (auto-pick): which rules move. Picked D2: `loomcli` leftovers into `loomcore`, `planglyph`'s git failure mapping, `burlerengine`'s outcome mapping; no move elsewhere.
  Round 1 found every `loomcli` candidate already decided elsewhere, so no `loomcli` rule moves.
- Q3 (auto-pick): one rig per package, folding standing fakes with no new stand-in kind. Picked as D3.
- Q4 (auto-pick): the flows per package, `planglyph` `tier1` eight to two, `loomcli` single-case flows into families with the builder cap lowered. Picked as D4.
  Round 2 found three single-case flows over hubs no family uses, so D4 names one home per flow, and three stay as their own flows.
- Q5 (auto-pick): `internal/loomcore` in scope as the home of moved rules though the touch list omits it, since `PATTERN-loom-core` names it.
  Round 1 moved it to Scope Out, since no rule moves into it.
- Q6 (auto-pick): no PATTERN entry changes; the cut follows `PATTERN-loom-core` and `PATTERN-test-speed` as they stand.
