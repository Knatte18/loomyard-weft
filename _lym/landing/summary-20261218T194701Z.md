# Run the tests that name a changed embedded file under scope own

A gate key of scope `own` (`darn-write`, `code-burler-fix`) runs the packages a change touches and leaves out the packages that depend on them.
When the change touched only an embedded file, such as a burler prompt template under `contracts/stencils`, that meant `contracts/stencils` alone.
A test in another package that pins the template's content did not run.
`internal/burlerengine`'s template tests list the includes each template needs, so a template that gained two includes broke them unseen.
The break showed up only once a later fix edited a Go file in `internal/burlerengine` and brought the package into the run.

`impactset.DeriveChangedTargets` now also takes in each package whose `_test.go` files name a variable that a `//go:embed` directive fills from a changed file.
`gate.risk.low_paths` narrowing uses the same derivation, so it gets this too.
For a burler fix-step template, that adds `internal/burlerengine` and no other package.

Closes #498.

## Design decisions

- The match goes from the changed file to its embed variable, such as `stencils.BurlerStepFix`, and then to the test files that name it.
  A package whose tests import `contracts/stencils` without naming that variable stays out.
  So a template change adds a package or two, not the many packages that import the stencils package.
- The scan runs only for a scope-`own` or low-risk derivation.
  The full impacted set already holds every package whose tests import the embedding package.
- A test file names the variable through its import of the embedding package, by alias or by the import path's last element.
  A blank or dot import names none.
- The other case in #498 was a function that lost its only production caller, which broke the dead-code guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym`.
  #490 already fixed it: the guard is marked `//lym:only darn-guards upkeep`, so it runs once the implementation is done and before review.
  This change leaves it as it is.

## Not covered

- A test that reads a template from disk by name, not through the embed variable, is not matched.
  Its package still runs only at the landing.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
