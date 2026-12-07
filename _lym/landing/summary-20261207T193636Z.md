# Run TypeScript red-first in a checkout of the base, shared with Python

The `typescript` language row gets a red-first kind, `typescript-checkout`, so `lym gate red-first` judges a TypeScript bug fix's tests on the base instead of passing unjudged.
Its checkout run is shared with `python-checkout` through one helper in `internal/gatecli`.
The red-first texts in the stencils, the darn recipe and the package docs now speak of the hub's language row in place of a fixed list of scopers,
and the TypeScript hub gets its own doc.

## What changes

- **One checkout run for both kinds** (`internal/gatecli/redfirstcheckout.go`).
  It exports the base, keeps the working-tree text of the changed test-side files that the language's import reader names,
  links the worktree's installed packages (`.venv` or `node_modules`) from the worktree root and each tier's `dir`,
  runs each fitting tier once with its own JUnit file outside the checkout, and aggregates the verdicts.
  Each kind supplies its selection, which tiers fit, its targets and its per-run judgement.
  `python-checkout` keeps its selection by node id and its judgement unchanged.
- **A build in the worktree when nothing is installed.**
  When neither the worktree root nor a tier's `dir` holds the package directory, as in a fresh worktree whose tiers ran only on the farm,
  the check runs `gate.build` once in the worktree on this machine, then links.
  A build that fails, or that makes no package directory, fails the check with exit 1 and a cause naming the missing directory and the hub doc's build as the way forward.
- **No shared build in the checkout unless the row asks for it.**
  A gate call with a checkout root now clears a tier's `shared_build` unless the row sets `red_first_shared_build`.
  Python red-first therefore stops running `gate.build` in the checkout, and `tsc` never judges the base;
  the `dotnet` row, whose field is true, keeps its build.
- **`typescript-checkout`** (`internal/gatecli/redfirsttypescript.go`).
  It runs the changed test files the working tree still holds, once per tier whose command takes `{targets}` and whose counter is `vitest`,
  each tier taking the files under its `dir`, relative to it.
  JUnit classnames and suite names are joined to the tier's `dir` before they are matched.
  The judgement, in order: no readable JUnit file judges none of the tests (exit 1);
  a failed or errored test case of a changed file, or a test suite of it recording a failure or error, is red;
  a changed file that no test case ran is unjudged; otherwise green.
  An unjudged run whose test cases name no changed file names vitest's root as the cause, and one with no test case at all names a file that failed to load.
- **JUnit reader** keeps every test case and the names of the suites that record a failure or error.
- **Language table**: the `typescript` row names `red_first: typescript-checkout`, and the kind joins the registry.
- **Texts**: `darn-template-write.md`, the darn recipe's red-first comment, the `loomshed` and `shedrecipe` package docs, `loomshed.NewRedFirstGate`'s comment and `docs/overview.md`
  say the check judges the tests by the row's red-first kind and passes unjudged on a row whose kind is `none`.
  `gate.yaml`'s scoper comment names every row.
  The plan overview block no longer lists `go`, `csharp` and `none`: it takes the plan language from a `- language:` line that the rendered tiers and gate lists now open with whenever `gate.scoper` is set.
- **Docs**: `docs/typescript-hub.md` (new), and the TypeScript row, kinds and adding steps in `docs/languages.md`,
  the worktree build in `docs/python-hub.md`'s Red-first section, and the Node toolchain and npm dependencies in `docs/gate-farm.md`.

## Design decisions

- The worktree build triggers when neither the worktree root nor any fitting tier's `dir` holds the package directory, not on the root alone.
  A Python hub whose `.venv` lives in its tier's `dir`, as `docs/python-hub.md` sets one up, would otherwise rebuild on every red-first call and then fail, since the build makes no root `.venv`.
- The shared-build rule sits where the tier list is planned: a checkout call clears the tier's `shared_build`, which `buildsFirst`, the build plan and the build-only run all read, so the three cannot disagree.
- The plan language reaches the overview block through the existing tiers-and-gates value, which every stencil that includes the block already receives, rather than through a new marker plumbed through every plan table.
  Webster's prompts, which read the same value, see the line too.
- A vitest tier whose `dir` holds none of the changed test files runs nothing, since a run with no targets would run the tier's whole suite.
- A `typescript-checkout` run whose JUnit file names a changed file reads green whatever its exit code, as the judgement's fourth step says; vitest's exit already shows in a failing test case or suite.

## Bounds

- A test file that fails to load and that vitest records neither as a test case nor as a failing suite reads unjudged, so a fix whose new test imports a module only the fix adds can read unjudged.
- A tier whose vitest root differs from its `dir`, through a config `root`, `test.projects` or a workspace file, gets no judged red-first and reads unjudged.
- A test file that only edits old tests which still pass on the base reads green.
- The worktree build and the run it serves meet the install guard's lock-change bound like any other gate call of the worktree.

## Merge danger

**Door:** two-way
**Blast radius:** gate
