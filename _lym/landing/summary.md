# Run tier1 over edited test packages in a per-card test call

A per-card `lym gate test --gate card --card <id>` call ran only the tiers its key listed, usually tier0.
A change that broke a tier1 test in a package it touched passed that call.
One such case was a change that renamed a setting's values while a tier1 test still wrote and expected the old value through table rows.
The test file was edited and its package's tier1 tests did not run, so the call stayed green.

Under the `go` scoper the call now also runs tier1 over each package of the scope where the change edits a test file and that holds tier1 tests.
Support files under `_test.go` count, so a card that edits a package's tests runs that package's tier1 tests.

Closes #394

## Design decisions

- **Trigger is an edited test file, not a listed target.**
  The change is the diff from the merge base with the parent branch, untracked files included.
  A table-driven fixture the card's target list omits still triggers the run once its test file is edited.
- **Tier of a test file.**
  A file's tiers are those its functions name in an opening `tiergate.Require` call, read through `impactset.RequiredTier`.
  A file with no such call has the one tier its build constraint names, and tier0 when it names none.
  A package counts when some `_test.go` file in it holds a tier1 test.
- **When the run is left out.**
  It is skipped when the key already lists tier1 or a tier that covers it, when tier1 is declared manual,
  when its command takes no targets or sets `carry: false`, under `--no-carry`,
  and when the call has words after `--` and the tier1 command holds no `{args}`.
  It is also skipped when the diff cannot be read, as the existing scope computation does for its other diff-driven steps.
- **Order and output.**
  The tier1 run follows the listed tiers and precedes the vet runs.
  A stderr line names tier1 and its packages.
  The closing line that names declared tiers the call did not run counts this run, so tier1 drops off it when it ran.
  `//lym:guard` tests of tier1 are planned as for a listed tier over the same packages.
- **Bound.**
  A tier1 test in a package where the change edits no test file still waits for the batch run.
  Only tier1 is added; higher tiers such as the tmux tier stay with the batch run.
- **Layout.**
  `tagTiers` and `tagAddsFile` moved from `scope.go` to the new `cardtiers.go`, which also holds the new selection.
  This took `scope.go` off the file-length ratchet in `cmd/lym/filelength_test.go`.

`contracts/specs/loom-plan-spec.md`, `pattern/PATTERN-test-speed.md` and the `internal/gatecli` package doc describe the new run.

## Not addressed

Issue #394's second symptom, the cost of reading a long target list, is not addressed: no change here touches target-list size or form.
The issue stays partly open, so the reviewer may judge whether `Closes #394` fits.

## To check by hand

- Run a per-card call on a change that edits only a tier1 test file in a package whose key lists tier0,
  and confirm the stderr line and the tier1 run appear.
- Confirm that a card edit to a package with no tier1 tests adds no tier1 run.

## Merge danger

**Door:** two-way
**Blast radius:** testing

The behaviour reaches every per-card `lym gate test` call whose change edits a test file, each of which gains a tier1 run and its time.
The diff also rewrites the per-card contract in `contracts/specs/loom-plan-spec.md`,
a row of `pattern/PATTERN-test-speed.md`, and the ratchet in `cmd/lym/filelength_test.go`.
