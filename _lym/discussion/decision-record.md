# Decision record — hubforge-pair-templates

## Goal

Cut the fixture git of seven git-heavy test packages by building their pairs, one-repository hubs and second clones into `internal/hubforge` templates once per test binary,
so a test copies a hub that already holds them instead of building them per test.
The packages are `internal/fabricengine`, `internal/pairteardown`, `internal/landingshed`, `internal/battencli`, `internal/beamcli`, `internal/boardengine` and `internal/fabriccli`.
The source is `docs/research/test-git-call-sources.md`, whose first recommendation this task acts on.

## Scope

In:

- `internal/hubforge`: a one-repository base for a registration and a second clone held in a template (D2, D3).
- The seven packages' tests, moved onto shared templates by the grouping rule of D4 and D5.
- Each package's cost figures and builder cap (D7, D8).
- `internal/hubforge/doc.go`, the background `pattern/PATTERN-test-isolation.md` and the study's preamble and index entry (D9).

Out:

- The production git layer's lookups (`remote get-url`, `config --list`): the board task `git-lookups-in-process` owns them.
- The per-package code-side restructure of `internal/battencli` and `internal/fabriccli` the study puts after this one.
- `internal/loomcli`: the tasks `loomcli-core-landing-wiring` and `loomcli-core-records-await` own its templates.
- Every other package that calls `hubforge.AddPair` or `hubforge.NewOneRepoHub`.
- Any recording, snapshot or replay in place of git, a hub or a repository.

## Decisions

### D1 — The existing registration mechanism carries the pairs

A template's pairs, anchors and pair options are declared with `hubforge.Registration` and copied with `hubforge.CopyRegistered`, as today.
A pair added with plain options is listed in the registration's base shape;
a pair that needs options, such as a beam pair, a parent or a skipped push, is added in the registration's build function through `hubforge.AddPairWith`.
`hubforge.Shape`'s pair list keeps its type, and no new pair-declaration type is added.
D2 and D3 only add to `hubforge.Shape` and `hubforge.Registration`; no existing field changes meaning, so every existing registration and caller keeps compiling and behaving as before.
Rationale: the mechanism already builds pairs under fixed slugs once per binary and relocates them per copy,
and `internal/battencli` and `internal/loomcli` already rely on it; what is missing is its use in the seven packages and the two hub kinds of D2 and D3.

### D2 — A registration can be built on a one-repository hub

A shape gains a one-repository mark, and the mark is part of the shape's name, which keys the template slot and names the fixture in failures,
so a one-repository base never shares a key with the two-origin base of the same anchor and pairs.
A registration whose base carries it builds its template through the clone `hubforge.NewOneRepoHub` drives today, over one origin copied from the code bare into the template root.
The template build's check that the board's HEAD is its branch's tip, and the copy's fold of the relocated warp binding, follow the board's own upstream in that origin,
since a one-repository hub keeps its board under origin's `refs/lym/` (`PATTERN-single-repo-hub`), never under `refs/heads/`.
The closed shape set of `hubforge.Shapes` does not change.
`hubforge.NewOneRepoHub` stays for a one-off hub and for a test that needs a non-default branch.
Bound: a template carries no default-branch option.
Bound: a copy of a two-origin template runs the same git commands per copy as today, so no package that copies today pays for this change.
Rationale: one-repository hubs are built per test today, and `internal/fabricengine` builds several through one helper.

### D3 — A template can hold a second clone

A registration can declare a second clone.
Its template build clones the second hub from the template's own bares, after the build function has run and before the packing, into a container under the template root,
the one-URL clone `hubforge.CloneSecond` makes for a one-repository base and the two-origin clone otherwise.
A clone's walk may push a board commit, so after the second clone the build brings the first hub's board up to the board's upstream tip,
then checks that both boards' HEADs are that tip.
A copy hands the test both hubs; both stand under the copy's root, and their remotes name the copy's bares.
The copy folds the relocated binding into the first hub's board and pushes it as today, keeping every commit both clones made, since the first board's HEAD is the tip;
it then brings the second hub's board to that pushed tip, so both boards are clean against their upstream.
On a one-repository base every one of these steps follows the board's own upstream, as D2's do.
The copy registers the junction teardown for both hubs.
Bound: state a test needs on the second hub alone is made per test.
Bound: `hubforge.CloneSecond` called from a build function fails, because it takes its container from `TempDir` and registers a `Cleanup`, both of which a build's TB refuses; a package declares the second clone on the registration instead.
Rationale: `hubforge.CloneSecond` clones per test today, and the second clone's board shares the first's records bare, so two independent folds would undo one another on one branch.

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

The motif run files four parts, each landed before the next starts:

1. hubforge's D2 and D3 with their tests and doc, then `internal/fabricengine`.
2. `internal/pairteardown` and `internal/landingshed`.
3. `internal/battencli` and `internal/beamcli`, which share the beam-pair shapes.
4. `internal/boardengine` and `internal/fabriccli`, then the study's preamble and index entry (D9).

Rationale: the first part proves the hubforge changes on the package with the most pair builds; the rest follow by saving, grouped by shared hub shapes.

### D7 — Each package is judged by its tier 2 `package_costs` figures

Each part measures its packages' `git_calls`, `processes` and `sleep_seconds` at tier 2, never wall seconds,
in two uncached `lym gate test` runs of the packages at tier 2:
the before run on the part's merge base, ahead of its first change, and the after run on the part's final tree.
Each figure is the `latest` entry of the package's tier 2 row in `lym gate report`'s `package_costs` right after that run;
a `measured` time from that run shows the run reached the tests instead of Go's test cache, which would replay an old cost line.
Each package's `git_calls` falls by at least its target below; `processes` falls by at least as much, and `sleep_seconds` does not rise.

| package | target fall in `git_calls` |
|---|---|
| `internal/fabricengine` | 2,000 |
| `internal/pairteardown` | 1,250 |
| `internal/battencli` | 1,200 |
| `internal/beamcli` | 1,150 |
| `internal/boardengine` | 1,100 |
| `internal/landingshed` | 650 |
| `internal/fabriccli` | 500 |

A package that misses its target names, in the part's change description, the tests whose hub D4 leaves built per test, with the git calls each still builds.
No part raises a baseline with `lym gate baseline raise`.
Rationale: each target is about 40 percent of the study's per-test pair-build column for the package, below the study's ceiling of that column less seven processes a copy.
A before run of the merge base in the part's own run measures the code the part changes, whatever another landing does to the stored baselines meanwhile.

### D8 — A builder cap never rises

A package with a fixture builder cap, such as `internal/fabricengine`'s `builderCallCap`, keeps its count of call sites at or under the cap.
A part whose registrations' build functions and copy calls would push the count over the cap folds those calls into the package's existing helpers instead of raising it.
Once the count falls below the cap, the part lowers the cap to the count.
Rationale: `scankit.RequireFixtureBuilderCap` counts call sites in source; moving a per-test pair add into one build function removes more sites than it adds when tests share the template.

### D9 — The docs follow the change

Part 1 updates `internal/hubforge/doc.go` and the Hub fixtures section of `pattern/PATTERN-test-isolation.md` for the one-repository base and the second clone.
Part 4 updates the study's yaml preamble and its index entry in `docs/research/README.md` to `acted-on`, naming this task for the template recommendation and leaving the other recommendations to their own entries.
Rationale: `PATTERN-research-preamble` requires the update in the change that acts on a study; the last part is when the recommendation is fully acted on.

## Constraints

- `PATTERN-test-stand-ins`: a copy of a template the same test binary built is a real hub; no part adds a recording, snapshot or replay of git, a hub or a repository.
- `PATTERN-test-isolation`, Hub fixtures: every template is a `fabriccli.CloneAndWire` hub plus its build steps, never a copy of another template, and a build function makes no process-wide change. The second clone of D3 is a second `CloneAndWire` against the template's own bares, which keeps that rule.
- `PATTERN-test-isolation`: no test package wraps hubforge in its own fixture type; registrations and helpers return a `*hubforge.Hub`.
- `PATTERN-test-speed`: a moved test keeps its tier, and the template calls stay out of `tier0` files.
- Fact, from `internal/fabriccore/cloneflow.go` at this worktree's base: a one-repository clone writes the warp binding into its board, naming its one origin, so D2's copy has a binding to fold.
- Fact, from `pattern/PATTERN-single-repo-hub.md` and `internal/hubforge/template.go` at this worktree's base: a one-repository hub's board lives under origin's `refs/lym/`, while the template check reads `refs/heads/<branch>` of the records bare and the fold runs `git push --force origin HEAD`, whose command-line refspec overrides the remote's configured push refspec. On a one-repository copy that push would force the board commit onto origin's code branch, so D2's change is required, not optional.
- Fact, from `internal/hubforge/hub.go` at this worktree's base: every clone hubforge makes pushes its walk's board commit right after `fabriccli.CloneAndWire`, which is why D3 brings the first board up to the tip after the second clone.
- Fact, from the hub's `gate.yaml`: the tier 2 gate run selects tiers 0 to 2 together, so a package's tier 2 row covers its tier 0 and tier 1 tests too.

## Auto-mode assumptions

- The four-part split of D6 is this record's pick; the parent may merge or reorder parts when it files them.
- The targets of D7 are set from the study's columns without a trial run of any package.

## Open risks

- `git-lookups-in-process` changes the production git layer and lowers every package's git count; D7's before run of each part's merge base keeps a part's fall its own.

## Acceptance criteria

- D1, D4, D5: each of the seven packages' tests passes on its new templates, every test that writes takes its own copy, and every registration this task adds is copied by at least two tests or table rows. Review: no moved test lost an assertion.
- D1, D2: a new `tier1` row in `internal/hubforge/template_test.go` copies a registration on a one-repository base holding a pair, beside a two-origin registration of the same anchor and pairs in the same binary: each copy gets its own template, the one-repository copy's code and records share one origin under the copy's root, its board is clean against its upstream, and nothing in it names the template root.
- D3: a new `tier1` row copies a registration with a second clone: both hubs stand under the copy's root, both boards are clean against their upstream and hold the same tip, and a commit the first hub pushes is fetched by the second.
- D6: each part's change description names its part and the packages it moved.
- D7: each part's change description states, for each of its packages, the tier 2 `git_calls`, `processes` and `sleep_seconds` of the before run and the after run with each run's `measured` time, and each package meets its target or names the tests D7 asks for.
- D7: no part runs `lym gate baseline raise` for one of the seven packages.
- D2: part 1's change description states the tier 2 `git_calls` of one package it does not move that already copies registrations, `internal/battencli`, before and after, and the after figure is no higher.
- D8: `internal/fabricengine`'s `builderCallCap` and any other touched cap are no higher after the change than before, and the package's builder-cap test passes.
- D9 Review: `internal/hubforge/doc.go` and `pattern/PATTERN-test-isolation.md` describe the one-repository base and the second clone.
- D9 Review: the study's preamble reads `status: acted-on`, and its index entry in `docs/research/README.md` agrees and names this task.

## Notes for the plan writer

- `internal/battencli` already declares registrations in `internal/battencli/hubtemplates_integration_test.go`, and `internal/loomcli`'s `runshub_helper_test.go` shows a package-wide start-state set; follow their shape.
- `internal/fabricengine`'s helpers in `internal/fabricengine/broadrig_test.go` already wrap every copy and pair add, so its move is mostly inside them.
- Read each test before grouping it under D4: whether it writes, and whether its slug carries meaning, decides its template.
