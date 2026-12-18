---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D9
    summary: D9 has part 4 set the study to acted-on while two of its three recommendations, the git-lookup cut and the battencli and fabriccli restructure, are still open, so after part 4 the preamble and index entry no longer read true
    fix: "In D9 replace the sentence 'Part 4 sets the preamble and the index entry to `acted-on`, naming this task for the template recommendation and leaving the other recommendations to their own entries.' with: 'Part 4 keeps `status: open` and rewrites the outcome, in the preamble and the index entry, to say this task acted on the template recommendation in all seven packages, that the production git-lookup recommendation is left to `git-lookups-in-process` and the `internal/battencli` and `internal/fabriccli` restructure to `batten-fabric-test-restructure`.' In D9's rationale replace 'the last part is when the recommendation is fully acted on' with 'the study's status turns `acted-on` only when its last open recommendation is acted on, which is no part of this task'. In D6 item 4 replace 'the study's `acted-on` update of D9' with 'the study's final outcome update of D9'. In the second D9 Review criterion replace 'after part 4, both read `acted-on` and name this task' with 'after part 4, both still read `status: open`, name this task for the template recommendation and name `git-lookups-in-process` and `batten-fabric-test-restructure` for the other two'. In support-log.md's Q7 replace 'When is the study marked acted-on? In the last part;' with 'When is the study marked acted-on? Not by this task; part 4 states the template recommendation done and keeps the study open;'. Evidence: the study's Recommendation section, `docs/research/test-git-call-sources.md:201-233`; both entries exist on the board (`lym board list`); partly acted studies keep `open` at `docs/research/README.md:575` and `:582`."
  - id: F2
    carries: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D7
    summary: D7's command names no --host, so the before and after runs can run on different machines, and its figures are read from package_costs' latest entry, which any slug's later run of the package replaces, so the measured time does not prove the figure is the part's own run
    fix: "In D7 replace the command `lym gate test --tier 2 --no-carry <the part's packages>` with `lym gate test --tier 2 --host local --no-carry <the part's packages>`, which is the study's method (`docs/research/test-git-call-sources.md`, Method). Replace 'Each figure is the `latest` entry of the package's tier 2 row in `lym gate report`'s `package_costs` right after that run; a `measured` time from that run shows the gate ran it instead of carrying an earlier green pass.' with 'Each figure is the `latest` entry of the package's tier 2 row in `package_costs` of `lym gate report --slug <the part's slug>`, read right after that run; the entry counts only when its `host` is this machine and its `measured` time falls between the call and the read, which shows the gate ran the part's own call instead of carrying an earlier pass.' In the D7 criterion and the D2 `internal/battencli` criterion add `--host local` to the named command and have each run's `host` stated beside its `measured` time. Evidence: `internal/gatecli/report.go:311-314` keeps the newest record per package and tier whatever its slug or host, and `measured` is that record's start; `lym gate test --help` lets `--host` override `beam.gate_host`; `lym gate report --help` says `--slug` keeps one slug's records."
  - id: F3
    carries: F6
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D7
    summary: D7's allowance for a missed target counts 'the git calls each still builds' for the tests D4 leaves built per test, but no step D7 names produces a per-test figure, so half of the bar rests on a self-reported number a reviewer cannot check
    fix: "In D7's paragraph on a package that misses its target, after 'with the git calls each still builds', add: 'each taken from one census run on the after tree, `lym gate test --tier 2 --host local --no-carry ./internal/<package> -- -parallel 1 -costkit.git-census=<file> -costkit.git-census-env=LYM_FIXTURE_GIT`, counting the fixture git processes whose place is that test as the study's Method counts them'. In the D7 criterion replace 'or names the tests D7 asks for' with 'or names the tests D7 asks for with each test's fixture git count from that census run'. Evidence: `internal/testkit/costkit/costkit.go:25-28,79-81` defines the census flags; the study's Method (`docs/research/test-git-call-sources.md`) attributes each process to the test whose temp directory holds its worktree. Unverified: that the census still runs under `lym gate test`'s current flag passing, which the study ran at `e5fc0e183`."
prior:
  - id: F1
    status: open
    answer: Parts 1 to 3 now each update the outcome at status open, as asked. The part 4 step the fix prescribed sets acted-on while two of the study's three recommendations are open, so the preamble still does not read true after the last part; carried as F1.
  - id: F2
    status: resolved
    answer: D3 keeps second clones per test, lists the five sites, and Scope, D9 and the criteria hold no second-clone work.
  - id: F3
    status: outdated
    answer: D3's copy paragraph is gone with the second-clone template, so no second board is brought to a tip.
  - id: F4
    status: open
    answer: D7 now names --no-carry, which runs every test live, but its figure source still admits another slug's run and another host; carried as F2.
  - id: F5
    status: resolved
    answer: Both runs stand on one base, the after run precedes the next catch-up, and a catch-up between them goes to the parent with its landings named.
  - id: F6
    status: open
    answer: The half-target floor bounds the miss and a package with no fall fails, but the per-test summand has no named measurement; carried as F3 at LOW.
  - id: F7
    status: resolved
    answer: The Constraint states the observed git 2.53.0 result, and the D1, D2 criterion pins origin's refs/heads/main.
  - id: F8
    status: resolved
    answer: D2 says the Key keys the slot and states what the mark in the name does.
  - id: F9
    status: resolved
    answer: D8's rationale names both copy sites and has registrations add call sites, with a named step to read the count.
  - id: F10
    status: resolved
    answer: D6 names the record as the splitter and gives part 4's reason.
---

### [MEDIUM] Part 4 marks the study acted-on while two of its recommendations stay open

**Location:** `_lym/discussion/decision-record.md#D9`, with D6 item 4, the second D9 Review criterion and support-log Q7.

**Issue:** The study makes three recommendations (`docs/research/test-git-call-sources.md:201-233`), and this task acts on the first only.
The board holds `git-lookups-in-process` and `batten-fabric-test-restructure` for the other two, neither landed.
Studies acted on in part keep `status: open` and name what is still open (`docs/research/README.md:575`, `:582`).
An `acted-on` status after part 4 tells a reader the study's problem is settled, against the purpose of `PATTERN-research-preamble`.
The test passes either way: `researchStatusWords` leaves out `acted-on` (`cmd/lym/researchpreamble_test.go:37`), so this is review discipline, as the pattern's bound says.

### [MEDIUM] D7's runs can differ by host, and its figure source admits another slug's run

**Location:** `_lym/discussion/decision-record.md#D7`, with the D7 criterion and the D2 `internal/battencli` criterion.

**Issue:** The command takes its host from `beam.gate_host`, so the before run may go to a farm peer and the after run stay local, and the two differ by more than the part's change.
D7 claims to run "as the study's method ran", whose command pinned `--host local`.
`package_costs.latest` is the newest record of a package and tier from any slug (`internal/gatecli/report.go:311-314`), and `measured` is that record's start.
Another task's run of the same package between the part's call and its read replaces the figure, and a `measured` time still appears.
`--no-carry` itself holds: it makes every test run live (`internal/gatecore/run.go:60-61`).

### [LOW] The missed-target allowance rests on an unmeasured per-test figure

**Location:** `_lym/discussion/decision-record.md#D7`, the paragraph on a package that misses its target, and the D7 criterion.

**Issue:** The bar is the measured fall plus the git calls of the tests left built per test, with the fall alone at least half the target.
The floor bounds the miss: a package with no fall fails.
The summand has no source, though: `package_costs` gives one figure per package and tier, and only the study's census run gives figures per test.

## Focus verdicts

- D6 and D9 with `PATTERN-research-preamble`: D6's part list and the second D9 Review criterion name the update each part makes. After parts 1 to 3 the preamble and index entry read true; after part 4 they do not (F1).
- D3 and D4: no test or row in the seven packages copies a second-clone start hub twice; the five `CloneSecond` sites match D3's list. Scope, D9 and the criteria ask for no second-clone work. D2's one-repository base has two copiers, `internal/fabricengine/broadsquash_test.go:39` and `internal/fabricengine/broadarchiveexpiry_test.go:55`, both through `newBroadOneRepoHub`, so D4's floor admits it.
- D3's copy paragraph: gone; nothing to walk. Prior F3 is outdated.
- D7's runs: `--no-carry` makes both runs execute. They can still differ by host, and the figure read can be another slug's (F2). A catch-up between the runs goes to the parent with its landings named, which holds.
- D7's allowance: half the target bounds the miss, and a package with no fall cannot meet the criterion. The per-test summand is unmeasured (F3).

## Rejected

- Bound-breaker's LOW finding on `latest` replaced by a concurrent run: the same defect as existing-paths' finding 1, merged into F2.
- Bound-breaker's and existing-paths' host findings: one defect, merged into F2 as the carry of prior F4, whose fix asked for the study's method.
- Constraint that a tier 2 run selects tiers 0 to 2 together, left unverified by bound-breaker: an unverified claim is no counterexample, and no finding was raised.
- An index outcome opening `acted-on` failing the preamble test: it passes, since `researchStatusWords` leaves out `acted-on`.
