# gatecli: close gaps where a passing targeted or farm run misses tests

A passing `lym gate test` could be read as the commit being sound while tests that judge the change never ran.
This widens what targeted calls build and run, names what a card call leaves unrun,
and sends more farm skips back to the hub's machine.
The vet, replay and unrun-test additions apply under the `go` scoper only.

Closes #454
Closes #459
Closes #458

## Targeted calls

- **Importers are vetted.**
  A call whose listed runs hold the changed packages alone now adds a `go vet -tags tier0` run over their importers,
  test imports included.
  These are `--gate card`, a key of scope `own`, and a key a low-risk change narrows.
  An import cycle closed through another package's test files then fails the change's own call,
  when a `tier0` build holds those files; a test file that a higher tier's tag adds is not compiled.
  If a module's packages cannot be listed, the call says so on stderr and vets none of its importers.
- **`--guards` beside explicit targets reads the branch diff.**
  Within the guard step's module, it vets the impacted packages the targets do not name,
  and the guard step also runs the impacted tier0 and tier1 tests that replay a `tmuxrec` or `ghrec` recording.
  A replay is found when the test's own file imports the kit,
  or the test reaches it through plain function calls within its package's test files.
  A stale recording that one of the found tests replays now fails the targeted call.
  With no parent branch, or a diff that cannot be narrowed, nothing is added and stderr says so.

## Card calls name the tests they leave unrun

A `--card` call now prints the tests it did not run from the changed `_test.go` files in its scope's packages,
such as tier2 tests, with the `lym gate test` call that runs them.
Tests of a manual or undeclared tier are never named, nor are changed tests outside the card scope,
so a silent call does not mean every changed test ran.
The card gate does not run those tier2 tests itself, and the report does not fail the call.
The printed call names a package whenever the tier's command takes targets,
so a run agent is not handed a tmux-tier call that would be refused.

## Farm skips

Skips that name tenter's approval store, say the test was `skipped inside a farm run`,
or say `tenter does not enforce here` now count as a missing host capability.
Those tests run again on the hub's machine, as Landlock and user-bus skips already did.
The last of these was needed because tenter names its layers in lower case, which the `Landlock` match missed.

## Code moves

`cardDependents`, `cardChanges` and `parentMergeBase` move from `scope.go` to the new `changereach.go`.
The step sections of the package documentation move from `doc.go` to the new `stepsdoc.go`.

## To check by hand

- Recording tests reached through a helper in another test file, in `recordingTests` (`internal/gatecli/guardscan.go`).
  The scan now follows plain function calls through the package's own test files.
  It does not follow a method call or a helper in another package,
  so a replay reached only that way is still not run by `--guards` beside targets.
- The new skip matches are tested in `TestCounters` on constructed output lines.
  Confirm on a farm host that the real skips are moved to the hub's machine.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
