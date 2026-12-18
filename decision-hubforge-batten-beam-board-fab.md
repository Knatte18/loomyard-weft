## Goal

battencli, beamcli, boardengine and fabriccli tests on shared hubforge templates

Takes: hubforge-onerepo-fabric-teardown landed: the one-repository mark on hubforge.Shape and its build branch, the shared-template moves of internal/fabricengine, internal/pairteardown and internal/landingshed, and the study's outcome naming them. This part builds the record's D6 parts 3 and 4 in that order, as one run: D6's 'part 3' and 'part 4' both mean this part, and the D6 and D7 criteria's 'each part's change description' means this part's one change description, naming both record parts' packages. D7's before and after runs name this part's packages together: lym gate test --tier 2 --host local --no-carry ./internal/battencli ./internal/beamcli ./internal/boardengine ./internal/fabriccli. D9 for this part is record part 4's final update: status: open, the template recommendation acted on in all seven packages by both part slugs with second clones still built per test, the battencli and fabriccli restructure named as left to batten-fabric-test-restructure, the item git-lookups-in-process wrote kept; the D9 criterion's 'after part 4' applies to this part. Code facts the record does not state: internal/battencli already declares registrations in hubtemplates_integration_test.go (taskHub) and beamguard_integration_test.go:27; its one-pair group of about 24 tests matches taskHub but for the slug. internal/beamcli declares none and builds every hub with CopyHub(Shape{Anchor: "."}) plus AddPair or AddPairWith; its beam pair 'b' with SkipPush and Beam (about 9 tests) and plain pair 'task1' (about 8 tests) match battencli's shapes, and each package declares its own registration under its own key. internal/boardengine adds pairs through addPublishedPair and newReconcileHub (originreconcile_integration_test.go) and addPushedPair (pushreplay_integration_test.go:68). internal/fabriccli adds pairs through addLandedPair (removelanding_integration_test.go:39) and direct AddPair or AddPairWith calls. None of the four packages has a builder cap.
Delivers: D1, D3, D4 and D5 for internal/battencli, internal/beamcli, internal/boardengine and internal/fabriccli: their tests on shared registrations kept in each package's own test files under D4's two-copy floor, every writing test on its own copy, the D3 second clones at anchor_integration_test.go:272, hubpull_integration_test.go:97 and boltreplay_integration_test.go:537 left per test. D7 for those four packages. D9 for record parts 3 and 4: the study's outcome and index entry in their final form as takes states.
Exports: No symbol: registrations and copy helpers stay in each package's own test files, called by that package's tests in this part.

## Scope

The part changes these packages:

- internal/battencli (about 100 changed lines)
- internal/beamcli (about 100 changed lines)
- internal/boardengine (about 60 changed lines)
- internal/fabriccli (about 80 changed lines)
- docs/research (about 10 changed lines)

## Decisions

### D1 — The existing registration mechanism carries the pairs

A template's pairs, anchors and pair options are declared with `hubforge.Registration` and copied with `hubforge.CopyRegistered`, as today.
A pair added with plain options is listed in the registration's base shape;
a pair that needs options, such as a beam pair, a parent or a skipped push, is added in the registration's build function through `hubforge.AddPairWith`.
`hubforge.Shape`'s pair list keeps its type, and no new pair-declaration type is added.
D2 only adds to `hubforge.Shape`; no existing field changes meaning, so every existing registration and caller keeps compiling and behaving as before.
Rationale: the mechanism already builds pairs under fixed slugs once per binary and relocates them per copy,
and `internal/battencli` and `internal/loomcli` already rely on it; what is missing is its use in the seven packages and the one-repository hub kind of D2.

### D3 — Second clones stay built per test

No template holds a second clone, and `hubforge.CloneSecond` stays the way a test gets one.
Under D4's two-copy floor no second-clone start hub in the seven packages has a second copier:
- `internal/fabricengine/broadsquash_test.go:59`, in `squashBoardFlow`, whose two callers (lines 36 and 39) start from different hub kinds.
- `internal/fabriccli/anchor_integration_test.go:272`, one row.
- `internal/fabriccli/hubpull_integration_test.go:97`, in `TestCommand_PullHub`.
- `internal/pairteardown/runread_integration_test.go:42`, whose second clone follows a per-test status write.
- `internal/boardengine/boltreplay_integration_test.go:537`, one row.

Rationale: a template one test copies costs its build plus a copy and saves nothing,
so a second clone in a template would add hubforge code, a two-board catch-up and a fold over two boards that no registration in scope uses.

### D4 — Tests are grouped by the hub they start from

Within one package, tests whose start hub holds the same pairs, options, anchor and hub kind share one registration.
A registration is declared only when at least two tests, or two rows of one table, copy it; a hub only one test needs stays built per test, since a template only one copy uses saves nothing.
A test whose pair slug is only a name takes the template's slug and updates the strings it asserts;
a test whose slug carries meaning, such as a row that tests slug parsing, keeps its own.
A test that needs one pair more than a template holds copies the template and adds that pair per test, when the template saves more than it costs.
Registrations stay in the package's own test files, beside its existing fixture helpers, and hubforge gains no package-specific template.
Rationale: the study shows the saving lives only where tests share a template, and `PATTERN-test-isolation` keeps a fixture used by one package in that package.

### D5 — A test that changes a pair gets its own copy

Every test that writes to its hub, a commit, a push, a branch move, a pair removal or any lym verb, takes its own `hubforge.CopyRegistered` copy, which no other test sees.
Only a test that reads alone may take `hubforge.SharedHub`, and the registered templates get no shared form.
Rationale: a copy costs about seven git processes against the hundreds a pair build costs, and nearly every pair-using test in the seven packages writes.

### D6 — The work splits into four parts, heaviest first

The record splits the work into four parts, each landed before the next starts:

1. hubforge's D2 with its tests and doc, then `internal/fabricengine`, then the study's outcome update of D9.
2. `internal/pairteardown` and `internal/landingshed`, then the study's outcome update of D9.
3. `internal/battencli` and `internal/beamcli`, which share the beam-pair shapes, then the study's outcome update of D9.
4. `internal/boardengine` and `internal/fabriccli`, then the study's final outcome update of D9.

Rationale: the first part proves the hubforge change on the package with the most pair builds; the rest follow by saving, grouped by shared hub shapes.
Part 4 merges into no other part: each part moves at most two git-heavy packages,
so each part's change stays small enough to review as one and a missed target points at two packages at most.

### D7 — Each package is judged by its tier 2 `package_costs` figures

Each part measures its packages' `git_calls`, `processes` and `sleep_seconds` at tier 2, never wall seconds,
in two runs of `lym gate test --tier 2 --host local --no-carry <the part's packages>`, as the study's method ran:
the before run ahead of the part's first change, and the after run on the part's final change, before the part's branch next catches up onto its parent,
so both runs stand on one base and differ only by the part's own change.
A catch-up after the after run leaves both figures standing.
A catch-up between the two runs moves the base under the after run alone;
the part then names, in its change description, the landings the catch-up brought in,
and a package whose fall one of those landings could account for is judged by the parent.
Each figure is the `latest` entry of the package's tier 2 row in `package_costs` of `lym gate report --slug <the part's slug>`, read right after that run;
the entry counts only when its `host` is this machine and its `measured` time falls between the call and the read,
which shows the gate ran the part's own call instead of carrying an earlier pass.
Each package's `git_calls` falls by at least its target below; `processes` falls by at least as much,
and `sleep_seconds` rises by no more than the gate's own sampling allowance, `gateslot.SleepSlack` of the before figure,
which is 3 times the square root of one more than the before figure.

| package | target fall in `git_calls` |
|---|---|
| `internal/fabricengine` | 2,000 |
| `internal/pairteardown` | 1,250 |
| `internal/battencli` | 1,200 |
| `internal/beamcli` | 1,150 |
| `internal/boardengine` | 1,100 |
| `internal/landingshed` | 650 |
| `internal/fabriccli` | 500 |

A package that misses its target names, in the part's change description, the tests whose hub D4 leaves built per test, with the git calls each still builds,
each taken from one census run on the after tree, `lym gate test --tier 2 --host local --no-carry ./internal/<package> -- -parallel 1 -costkit.git-census=<file> -costkit.git-census-env=LYM_FIXTURE_GIT`,
counting the fixture git processes whose place is that test and whose root process starts git by an absolute path or with `-c core.hooksPath=…`,
the study's per-test builds through production verbs, so a bare `git` direct exec and its children are left out;
its measured fall plus those named git calls reaches the target, and its measured fall alone reaches half the target.
A package that falls short of either fails.
No part raises a baseline with `lym gate baseline raise`.
Rationale: each target is about 40 percent of the study's per-test pair-build column for the package, below the study's ceiling of that column less seven processes a copy.
A before run of the part's own base in the part's own run measures the code the part changes, whatever another landing does to the stored baselines meanwhile.

### D9 — The docs follow the change

Part 1 updates `internal/hubforge/doc.go` and the Hub fixtures section of `pattern/PATTERN-test-isolation.md` for the one-repository base.
Part 1 also updates the study's yaml preamble `outcome` and its index entry in `docs/research/README.md`, keeping `status: open`,
to say this task's parts are acting on the template recommendation and which packages part 1 moved.
Parts 2 and 3 each extend that outcome, in the preamble and the index entry, with the packages they moved.
Part 4 keeps `status: open` and records that the template recommendation was acted on in all seven packages, with second clones still built per test.
Every part, part 1 included, edits only the outcome's items for this task's parts and names each with the landing part's slug.
It keeps every item another change wrote, rewording only a clause of one that states the template recommendation still open,
and drops the placeholder that nothing has yet acted on the study.
The outcome names the `internal/battencli` and `internal/fabriccli` restructure as open and left to `batten-fabric-test-restructure`.
It keeps the item `git-lookups-in-process` wrote for the git-lookup recommendation,
and names that recommendation as left to it only while no such item stands.
Rationale: `PATTERN-research-preamble` requires the update in each change that acts on a study; every part acts on it,
and the study's status turns `acted-on` only when its last open recommendation is acted on, which is no part of this task.

### Added after Discussion (parent, 2026-12-18): fabriccli's D7 target moves to batten-fabric-test-restructure

Decision: internal/fabriccli is measured in this run's after run and census but carries no D7 target here: its pair builds sit in single-test scenarios that only a reorder or split can share, which D9 leaves to batten-fabric-test-restructure. That task takes fabriccli's target. The change description names the per-test builds and the move. The other packages keep D7 as recorded.

Rationale: Under D4's two-copy floor fabriccli cannot reach half its target, and reordering its scenarios here would widen the run into the task that already waits on it; holding the run to an unreachable target or widening it both cost more than moving the target to the restructure that owns the work.

## Constraints

- `PATTERN-test-stand-ins`: a copy of a template the same test binary built is a real hub; no part adds a recording, snapshot or replay of git, a hub or a repository.
- `PATTERN-test-isolation`, Hub fixtures: every template is a `fabriccli.CloneAndWire` hub plus its build steps, never a copy of another template, and a build function makes no process-wide change.
- `PATTERN-test-isolation`: no test package wraps hubforge in its own fixture type; registrations and helpers return a `*hubforge.Hub`.
- `PATTERN-test-speed`: a moved test keeps its tier, and the template calls stay out of `tier0` files.
- Fact, from `internal/fabriccore/cloneflow.go` at this worktree's base: a one-repository clone writes the warp binding into its board, naming its one origin, so D2's copy has a binding to fold.
- Fact, from `pattern/PATTERN-single-repo-hub.md` and `internal/hubforge/template.go` at this worktree's base: a one-repository hub's board lives under origin's `refs/lym/`, while the template check reads `refs/heads/<branch>` of the records bare and the fold runs `git push --force origin HEAD`, whose command-line refspec overrides the remote's configured push refspec. On a one-repository copy that push would force the board commit onto origin's code branch, so D2's change is required, not optional.
  Observed under git 2.53.0: in a repository whose `remote.origin.push` is `refs/heads/*:refs/lym/heads/*`, `git push origin HEAD` and `git push --force origin HEAD` on branch `main` both updated origin's `refs/heads/main` and left `refs/lym/heads/main` absent.
- Fact, from the hub's `gate.yaml`: the tier 2 gate run selects tiers 0 to 2 together, so a package's tier 2 row covers its tier 0 and tier 1 tests too.

## Auto-mode assumptions

- The four-part split of D6 is this record's pick; the parent may merge or reorder parts when it files them.
- The targets of D7 are set from the study's columns without a trial run of any package.

## Open risks

## Acceptance criteria

- D1, D4, D5: each of the seven packages' tests passes on its new templates, every test that writes takes its own copy, and every registration this task adds is copied by at least two tests or table rows. Review: no moved test lost an assertion.
- D3 Review: no registration this task adds holds a second clone, and each site D3 lists still gets its second clone from `hubforge.CloneSecond` in its own test.
- D6: each part's change description names its part and the packages it moved.
- D7: each part's change description states, for each of its packages, the tier 2 `git_calls`, `processes` and `sleep_seconds` of the before run and the after run with each run's `host` beside its `measured` time, both runs made with `lym gate test --tier 2 --host local --no-carry <the part's packages>` on one base as D7 names, or the landings a catch-up between them brought in; each package meets its target, or names the tests D7 asks for with each test's production-verb fixture git count from that census run, its measured fall plus their git calls reaches the target and its measured fall alone reaches half the target.
- D7: no part runs `lym gate baseline raise` for one of the seven packages.
- D9 Review: after each of parts 1 to 3, the study's preamble reads `status: open` with an outcome naming the template work and the packages moved so far, and its index entry in `docs/research/README.md` agrees; after part 4, both still read `status: open`, name the part slugs for the template recommendation, name `batten-fabric-test-restructure` for the restructure, and keep any item `git-lookups-in-process` wrote, naming it for the git lookups either way; after every part, no item another change wrote is removed or reworded, but for a clause that states the template recommendation still open.
