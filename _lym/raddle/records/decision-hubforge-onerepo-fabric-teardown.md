## Goal

One-repository hubforge templates; fabricengine, pairteardown and landingshed tests on shared templates

Takes: The record at this worktree's base. This part builds the record's D6 parts 1 and 2 in that order, as one run: D6's 'part 1' and 'part 2' both mean this part, and the D6 and D7 criteria's 'each part's change description' means this part's one change description, naming both record parts' packages. D7's before and after runs name this part's packages together: lym gate test --tier 2 --host local --no-carry ./internal/fabricengine ./internal/pairteardown ./internal/landingshed. D9 for this part: the study's outcome and index entry name the template work as acted on by this part's slug for internal/fabricengine, internal/pairteardown and internal/landingshed, keep status: open, keep the item git-lookups-in-process wrote, drop the clause that the template restructure is still open only as far as these packages go, and name the battencli and fabriccli restructure as left to batten-fabric-test-restructure; the D9 criterion's 'after each of parts 1 to 3' applies to this part. Code facts the record does not state: Shape is at internal/hubforge/template.go:42-61, Registration at 66-102, buildTemplateIn at 196-239 copies two bares and calls cloneHub(..., false), requireBoardAtUpstreamTip at 241-257 reads refs/heads/<branch> of h.RecordsBare, commitRelocatedBinding at 467-480 runs the fold push; NewOneRepoHub is at internal/hubforge/hub.go:316 over cloneHub's singleRepo flag. Every outside hubforge.Shape literal is keyed, so a new field breaks none. internal/fabricengine's builderCallCap is 66 (builderbudget_test.go) and a grep counts about 66 call sites, so the cap stands at its count; scankit.RequireFixtureBuilderCap counts each hubforge.X or gitkit.X call expression once at its site. internal/fabricengine's one-pair group of about 33 tests matches the closed shape {".", ["pair"]} that CopyHub already serves, and its two one-repository tests (broadarchiveexpiry_test.go:55, broadsquash_test.go:39) share the D2 base. internal/landingshed builds hubs only in finalize_integration_test.go, whose rows commit tracked files before adding pairs and whose subtests add pairs on earlier state, so D4 may leave every landingshed hub built per test.
Delivers: D2 whole: the one-repository mark on hubforge.Shape, its own registration key, the build over one origin, the tip check and fold over the board's upstream, two-origin paths unchanged, the new tier1 row in internal/hubforge/template_test.go. D1, D3, D4 and D5 for internal/fabricengine, internal/pairteardown and internal/landingshed: their tests on shared registrations under D4's two-copy floor, every writing test on its own copy, the D3 second clones at broadsquash_test.go:59 and runread_integration_test.go:42 left per test. D7 for those three packages. D8 whole: fabricengine's count read with the cap lowered to 1 before any registration is added, copies routed through one package helper, build functions calling the widened add helper, the cap lowered to the count once below it. D9 for record parts 1 and 2: internal/hubforge/doc.go, the Hub fixtures section of pattern/PATTERN-test-isolation.md, and the study's outcome and index entry as takes states.
Exports: hubforge.Shape's one-repository mark and the one-repository build branch of buildTemplateIn: production caller is the registrations this part adds in internal/fabricengine's test files and the new internal/hubforge/template_test.go row; the next part's packages use them too. No production symbol is added outside internal/hubforge.

## Scope

The part changes these packages:

- internal/hubforge (about 150 changed lines)
- internal/fabricengine (about 200 changed lines)
- internal/pairteardown (about 200 changed lines)
- internal/landingshed (about 40 changed lines)
- pattern (about 20 changed lines)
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

### D2 — A registration can be built on a one-repository hub

A shape gains a one-repository mark.
The mark is part of the shape's name, so `hubforge.CopyHub` and `hubforge.SharedHub` refuse a one-repository shape as outside the closed set,
never hand back the two-origin template of the same anchor and pairs.
A registration's `Key` keys its template slot, so a one-repository registration takes a key of its own.
A registration whose base carries it builds its template through the clone `hubforge.NewOneRepoHub` drives today, over one origin copied from the code bare into the template root.
The template build's check that the board's HEAD is its branch's tip, and the copy's fold of the relocated warp binding, follow the board's own upstream in that origin,
since a one-repository hub keeps its board under origin's `refs/lym/` (`PATTERN-single-repo-hub`), never under `refs/heads/`.
The closed shape set of `hubforge.Shapes` does not change.
`hubforge.NewOneRepoHub` stays for a one-off hub and for a test that needs a non-default branch.
Bound: a template carries no default-branch option.
Bound: a build or a copy of a two-origin template runs the same git commands as today, so no package that copies today pays for this change.
Rationale: one-repository hubs are built per test today, and `internal/fabricengine` builds several through one helper.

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

### D8 — A builder cap never rises

A package with a fixture builder cap, such as `internal/fabricengine`'s `builderCallCap`, keeps its count of call sites at or under the cap.
A part whose registrations' build functions and copy calls would push the count over the cap folds those calls into the package's existing helpers instead of raising it.
Once the count falls below the cap, the part lowers the cap to the count.
Rationale: in `internal/fabricengine` the pair adds already sit in one helper, and the copies in `newBroadHub` and one direct `hubforge.CopyHub` call in `broadreconcile_test.go`,
so registrations add call sites;
the part routes every copy through one package helper and has each build function call the package's existing add helper, widened to take a `testing.TB`, so the count does not rise.
The package's current count against `builderCallCap` is unverified: this record took no count of its call sites.
The builder-cap test prints the count only when it is over the cap,
so part 1 reads it from a run of that test with the cap lowered to 1, then restores the cap, before it adds a registration.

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
- D1, D2: a new `tier1` row in `internal/hubforge/template_test.go` copies a registration on a one-repository base holding a pair: the copy's code and records share one origin under the copy's root, its board is clean against its upstream, origin's `refs/heads/main` stays at the code commit, and nothing in it names the template root.
- D3 Review: no registration this task adds holds a second clone, and each site D3 lists still gets its second clone from `hubforge.CloneSecond` in its own test.
- D6: each part's change description names its part and the packages it moved.
- D7: each part's change description states, for each of its packages, the tier 2 `git_calls`, `processes` and `sleep_seconds` of the before run and the after run with each run's `host` beside its `measured` time, both runs made with `lym gate test --tier 2 --host local --no-carry <the part's packages>` on one base as D7 names, or the landings a catch-up between them brought in; each package meets its target, or names the tests D7 asks for with each test's production-verb fixture git count from that census run, its measured fall plus their git calls reaches the target and its measured fall alone reaches half the target.
- D7: no part runs `lym gate baseline raise` for one of the seven packages.
- D2 Review: the build and copy paths of a two-origin template in `internal/hubforge/template.go` start the same git commands as before the change; any command the one-repository base needs sits on a branch only a one-repository template takes.
- D8: `internal/fabricengine`'s `builderCallCap` and any other touched cap are no higher after the change than before, and the package's builder-cap test passes.
- D9 Review: `internal/hubforge/doc.go` and `pattern/PATTERN-test-isolation.md` describe the one-repository base.
- D9 Review: after each of parts 1 to 3, the study's preamble reads `status: open` with an outcome naming the template work and the packages moved so far, and its index entry in `docs/research/README.md` agrees; after part 4, both still read `status: open`, name the part slugs for the template recommendation, name `batten-fabric-test-restructure` for the restructure, and keep any item `git-lookups-in-process` wrote, naming it for the git lookups either way; after every part, no item another change wrote is removed or reworded, but for a clause that states the template recommendation still open.
