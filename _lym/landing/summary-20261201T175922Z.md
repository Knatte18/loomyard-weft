# Gate keys before Finalize run the changed packages alone

The `darn-write` and `code-burler-fix` gate keys ran the computed diff scope: the changed packages and every package whose build or tests reach them.
Since most packages reach `internal/fabricengine` and `internal/loomcli`, nearly every call of those keys ran the heaviest packages whatever it changed.
Both keys run before Finalize, whose `finalize` key runs scope `all` over the whole tree once per change.
They now run the changed packages alone and leave the dependent packages to that whole-tree run.

## What changes

- `impactset.DeriveChangedTargets` derives the packages a diff changes, without the packages that reach them.
  It shares the diff, the fallbacks to whole and the guard and watch scans with `DeriveTargets`.
  The guard tests of the packages it leaves out, the dependents' included, land in `Targets.Guards`.
  A `cmd/lym` change adds no package that builds the binary.
- A gate key may hold the new scope `own` (`gateslot.ScopeOwn`).
  Under the go scoper a `lym gate test --gate <key>` call of such a key takes the computed form over `DeriveChangedTargets`, and says so on stderr.
  The guard step runs as before, over every guard test outside the set, so a dependent package's `//lym:guard` test still runs by name.
  Under the dotnet and none scopers scope `own` behaves as scope `diff`.
  `--diff` and `--tier0-base` still refuse it, as they refuse every key whose scope is not `all`.
- The template gives scope `own` to `darn-write` and `code-burler-fix`.
  The other `diff` keys (`webster-fix`, `harden-live`, `harden-burler-fix`, `pr-review`) keep scope `diff`.
- A once-per-hub reinterpretation, `gate-writer-keys-scope-own`, rewrites a hub's `gate.yaml` entries of those two keys from scope `diff` to `own`, keeping their tiers.
  A hub that tuned a key's tiers holds the whole entry, its scope included, so the template's new scope would not reach it otherwise.
  An entry of another scope is left as the hub set it.
- The `gate.gates` template comment, the `gateslot` and `gatecli` package docs, the `impactset` package doc, the `lym gate test` long help and `PATTERN-test-speed.md`'s gate key table describe scope `own`.

## Design decisions

- The narrowing is a new scope value, not a new meaning for `diff`.
  `diff` keeps its meaning for the keys that still use it, and a hub chooses per key.
  A changed meaning of `diff` would have needed a reinterpretation that restores the old meaning on every hub, which defeats the change.
- The reinterpretation moves a hub forward to the template's new scope rather than back to an old meaning.
  It does so because the record of this change asks that the hub's `gate.yaml` change with it, and the hub file pins `scope: diff` on both keys.
  It rewrites only an entry whose scope is `diff`.
- A dependent package's tests that are no guard tests now run first at Finalize's gate, not at the writer's or fixer's calls.
  A break there surfaces at landing, in front of the landing gate's fixer.

## Tests

- `TestTargetsFor` gains rows for the changed-only set: a dependent's guard test lands in `Guards`, a `cmd/lym` change adds no binary-building package, and a `go.mod` change still falls back.
- `TestGateTest_Scopes` gains a case where a key of scope `own` runs the changed package alone and the guard step runs a dependent package's guard test.
  The cases that pinned scope `diff` through `darn-write` now use `pr-review`, which keeps scope `diff`.
- `TestMoveWriterKeysToOwnScope` pins the reinterpretation's rewrites.
- `TestLoadConfig` and the template defaults carry the new scope and its refusal wording.

## Merge danger

**Door:** one-way
**Blast radius:** gate
