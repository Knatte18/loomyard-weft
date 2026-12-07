# Run TypeScript red-first in a checkout of the base, shared with Python

The `typescript` language row gets a red-first kind, `typescript-checkout`,
so the red-first check judges a TypeScript bug fix's tests on the base instead of passing unjudged.
It shares its checkout run with `python-checkout` through one helper in `internal/gatecli`.
The red-first texts now speak of the hub's language row in place of a fixed list of scopers,
and `docs/typescript-hub.md` is new.

## What changes

- **One checkout run for both kinds** (`internal/gatecli/redfirstcheckout.go`).
  It exports the base and keeps the working-tree text of the changed test-side files that the language's import reader names.
  It links the worktree's installed packages (`.venv` or `node_modules`) from the worktree root and each tier's `dir`,
  runs each fitting tier with its own JUnit file outside the checkout, and combines the verdicts.
  `python-checkout` keeps its selection by node id and its judgement.
- **A build in the worktree when nothing is installed.**
  When neither the worktree root nor a fitting tier's `dir` holds the package directory,
  the check runs `gate.build` once in the worktree on this machine, then links.
  The build holds one gate slot (or runs inside an inherited one), gets the hub env module's variables,
  and is bounded by its `timeout_min`.
  An undeclared build, a failed one, or one that makes no package directory fails the check with exit 1.
  This includes a Python hub with no `.venv` and no `gate.build`.
- **No shared build in the checkout unless the row sets `red_first_shared_build`.**
  Python red-first stops running `gate.build` in the checkout, and a TypeScript type check never judges the base.
  The `dotnet` row, whose field is true, keeps its build.
- **`typescript-checkout`** (`internal/gatecli/redfirsttypescript.go`).
  It runs the changed test files the working tree still holds,
  once per tier whose command takes `{targets}` and whose counter is `vitest`.
  Each tier takes the files under its `dir`.
  JUnit classnames and suite names are joined to that `dir` before they are matched.
  A run with no readable JUnit file fails.
  Otherwise a failing test case or suite of a changed file is red, a changed file that no test case ran is unjudged,
  and the rest is green.
- **Language line in prompts.**
  The plan overview block no longer lists `go`, `csharp` and `none`.
  It takes the plan language from a `- language:` line that now opens the rendered tiers and gate lists
  whenever `gate.scoper` is set, even on a hub with no tiers (a `none` scoper with no tiers still renders `none`).
- **Docs and texts.**
  `docs/typescript-hub.md` (new), `docs/languages.md`, `docs/python-hub.md`, `docs/gate-farm.md`, `docs/overview.md`,
  the darn write template and recipe comment, `gate.yaml`'s scoper comment and the package docs follow.

## Design decisions

- The worktree build triggers on the root *and* the tier directories being empty of packages, not on the root alone,
  because the link reads from both.
- The shared-build rule sits in `planTierRuns`, which clears the tier's `shared_build` for a checkout call,
  so every later reader of the flag agrees.
- The language line travels in the existing tiers-and-gates value rather than through a new marker.
  Every prompt that reads that value sees it, and a hub with tiers and `scoper: none` renders `- language: none`.
- A vitest tier whose `dir` holds none of the changed files runs nothing,
  since a run with no targets would run the whole suite.
- A TypeScript run is judged from its JUnit file, not its exit code.

## Bounds

- A test file that fails to load, and that vitest records neither as a test case nor as a failing suite,
  reads unjudged.
  A fix whose new test imports a module only the fix adds can therefore read unjudged.
- A tier whose vitest root differs from its `dir` gets no judged red-first.
- A changed test file whose old tests still pass on the base reads green.
- A lock change while another gate call of the worktree runs reinstalls `node_modules` under it,
  and can make a red-first check pass falsely.

## To check by hand

- The worktree build's slot hold (`internal/gatecli/redfirstcheckout.go`, `buildInWorktree` and `holdBuildSlot`):
  a gate build must not run outside the gate's slots.
  The code takes one, but no test asserts the hold, and none drives the timeout refusal.
- The worktree build's environment (`buildInWorktree`):
  it must be the gate's child environment, including the hub env module's entries.
  The code builds it that way, but no test asserts the build's environment.
- The build trigger (`ensurePackages`) reads the root and each tier's `dir`, wider than a root-only rule.
  The behaviour is intended; confirm it suits a hub whose packages sit only in a tier's `dir`.
- The TypeScript checkout test replaces the tier runs with JUnit files,
  so run the red-first check once on a real vitest project.

## Merge danger

**Door:** two-way
**Blast radius:** loom
