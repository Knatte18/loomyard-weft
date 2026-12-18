# gate: run the tests that name a changed embedded file under scope own

A gate key of scope `own` runs the changed Go packages alone.
A test that pins the content of an embedded file, such as a prompt template, can sit in another package.
Such a test did not run when that file changed, so its failure surfaced only once a later call happened to include the package.

The `own` set now also takes each package whose `_test.go` files name a variable that a `//go:embed` directive fills from a changed file.
For example, a changed burler template now selects `internal/burlerengine`.
A scope `diff` key that `gate.risk.low_paths` narrows to the changed packages gets the same addition.
The help text, config comments, stderr lines and the config migration message say so.

Closes #498

## Design decisions

- The new scan is in `internal/impactset/assets.go`.
  It follows a variable only to packages whose tests import the embedding package and name the variable through that import.
  Tests that reach the content some other way, or through a blank or dot import, are not selected.
- An import without an alias is matched by the last element of its path, not by the package's declared name.
- The other failure the issue reports, a reachability guard in `cmd/lym`, needs no change here.
  That test is marked `//lym:only darn-guards upkeep`.
  In a hub that declares `darn-guards`, the darn recipe and the recipes that run the arras rows already run it before code review.
  Other recipes, such as sampler, have no `darn-guards` pass.

## To check by hand

- In `deriveTargetSet` (`internal/impactset/targets.go`), a Go file the embed scan cannot read or parse must widen the set to the whole tree.
  Refusing the call would leave no way forward, since a re-run fails the same way.
  The code widens, and no test covers that path.

## Merge danger

**Door:** two-way
**Blast radius:** gate
