# One-repository hub templates; shared templates in three test packages

`hubforge` can now build a registered hub template as a one-repository hub.
`internal/fabricengine`, `internal/pairteardown` and `internal/landingshed` copy their start hubs from shared templates
instead of building a hub and its pairs in each test.
The aim is fewer git processes in these packages' tests, since a template is built once per test binary and each test copies it.
This description states no measured saving.

The change covers two stages in one landing:
the `internal/hubforge` change with `internal/fabricengine`,
and then `internal/pairteardown` with `internal/landingshed`.

## What changes

`internal/hubforge`:

- `Shape` gains a `OneRepository` mark.
  A registration whose base carries it builds its template over one origin, copied from the code bare,
  which holds the code, the records and the board.
- The mark is part of the shape's name.
  `CopyHub` and `SharedHub` refuse a one-repository shape, so neither hands back a two-origin template for it.
  A one-repository template takes a registration key of its own.
  `Shapes()` and its closed set are unchanged.
- `requireBoardAtUpstreamTip` checks the board's HEAD against the ref its branch merges from in that origin.
  A one-repository board lives under `refs/lym/`, never under `refs/heads/<branch>`.
- A copy folds its relocated warp binding and force-pushes it with `HEAD:<upstream ref>` for a one-repository template.
  A plain `HEAD` would force the board commit onto origin's code branch,
  because the command-line refspec overrides the remote's configured push refspec.
- A two-origin template builds and copies with the same git commands as before.
  The one-repository commands sit on a branch only a one-repository template takes.
- `NewOneRepoHub` stays for a one-off hub and for a test that needs a code branch other than `main`.
- `doc.go` and the Hub fixtures section of `pattern/PATTERN-test-isolation.md` describe the one-repository base.
- A new row in `template_test.go` runs the existing copy test on a one-repository registration.
  It asserts that the copy's code and records share one origin under the copy's root,
  that the board is clean against its upstream, that origin's code branch keeps the code commit,
  and that nothing in the copy names the template root.

`internal/fabricengine`, `internal/pairteardown`, `internal/landingshed`:

- Tests that start from the same hub share one registration.
  A registration exists only where at least two tests or table rows copy it.
- Every test that writes takes its own copy.
  A test whose pair slug was only a name now uses `hubforge.TemplatePairSlug` and asserts the new strings.
- Second clones stay built per test through `hubforge.CloneSecond`, as in `squashBoardFlow` and the status read in `runread_integration_test.go`.
  No template holds a second clone.
- `internal/landingshed` builds its hubs in `finalize_integration_test.go`, in `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory`.
  The rows that use the plain tracked files copy a `plainTrackedHub` registration:
  the first five `lands` rows and the subtests `AFileNoRuleIgnoredASymlinkAndANestedRepositoryStay` and `ATrackedChangeStillHalts`.
  The row `ANegationUnderAnIgnoredDirectoryKeepsNothing` commits its own tracked files,
  so it still builds its hub per test through `CopyHub` and the new `commitTrackedFilesAndAddPairs`.
  Hubs elsewhere in the package are unchanged.
- `internal/fabricengine` routes every copy through two helpers in `broadrig_test.go`,
  and its build functions call the widened `addBroadPairWith`.
  The fixture builder cap `builderCallCap` goes from 66 to 65 and does not rise.
  This description does not state that 65 is the package's counted call sites; the builder-cap test is the check.

`docs/research/test-git-call-sources.md` and its index entry in `docs/research/README.md` keep `status: open`.
They name this work as acting on the template recommendation for the three packages,
and name the `internal/battencli` and `internal/fabriccli` restructure as left to `batten-fabric-test-restructure`.
The item `git-lookups-in-process` wrote stays.

## Design decisions

- The existing `Registration` and `CopyRegistered` mechanism carries the pairs, and `Shape`'s pair list keeps its type.
  A pair that needs options is added in the registration's build function through `AddPairWith`.
- Registrations stay in each package's own test files.
  `hubforge` gains no package-specific template, and no test package wraps `*hubforge.Hub` in its own type.
- A test that only reads may take `SharedHub`.
  A registered template has no shared form.

## To check by hand

- No before or after figures for git calls, processes or sleep seconds were taken for the three packages.
  Whether each package's git calls fell is unverified, and no fall is claimed.
  The tests whose hubs stay built per test, with their git counts, are not listed either.
- No moved test should have lost an assertion.
  Read the diffs of the three packages' tests for dropped checks, especially the tests whose pair slug changed.
- Confirm that each registration in the three packages has at least two copiers.

## Merge danger

**Door:** two-way
**Blast radius:** hubforge
