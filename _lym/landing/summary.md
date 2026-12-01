# Add gate scope own: run only the changed packages

Most packages reach fabric and loom, so a `diff` scope takes the changed packages plus every package whose build or tests reach them.
Nearly every call of the `darn-write` and `code-burler-fix` keys therefore ran the heaviest packages (`internal/fabricengine`, `internal/loomcli`, `internal/gatecli`), whatever the change touched.
Those calls took minutes at the median, and the same packages ran again in the final whole-tree call.

This adds the gate scope `own`: the packages the diff changes, without the packages that depend on them.
The template gives it to `darn-write` and `code-burler-fix`.
The dependents are left to the `finalize` key, which keeps scope `all`.
A change that touches no heavy package now runs only its own packages.
No before and after timing was taken.

## What changes

- `impactset.DeriveChangedTargets` derives the same `Targets` as `DeriveTargets` with the set kept to the changed packages.
  A change to the `cmd/lym` main package adds no package whose tests build the binary.
- `gatecli` takes that derivation for a `--gate` key of scope `own`, and prints a stderr line saying the call runs the changed packages alone.
  The line prints only when a tier narrows, not when every tier runs whole.
- `gateslot` accepts `own` as a scope, and the template sets `darn-write` and `code-burler-fix` to it.
  The scope error names `own`, and so does the `--copies` refusal's way forward.
- `docs/dotnet-hub.md` and `pattern/PATTERN-test-speed.md` show the new defaults.
  Under the `dotnet` and `none` scopers scope `own` runs as scope `diff`.
- The help text of `gate test` names the scope.
  Its detached-runner sentence is shortened to stay inside the help size cap.

## Design decisions

- The guard step is unchanged: it still runs every guard test outside the changed packages, the dependents' included.
  Only the packages' own tests are narrowed.
- `own` is a new scope value rather than a key setting or a change of what `diff` means.
  The keys that keep `diff` (`webster`, `webster-fix`, `pr-review`, the harden keys) behave as before.
- The `gate-writer-keys-scope-own` reinterpretation, registered for the `gate` module, moves a hub's `gate.yaml` forward.
  A hub that tuned a key's tiers holds the whole entry, `scope: diff` included, so the template's new scope never reaches it.
  The rewrite sets `scope: own` on a `darn-write` or `code-burler-fix` entry whose scope is `diff`, keeps its other values, and reports each rewrite.
  An entry of any other scope is left alone.

## To check by hand

- The reinterpretation overrides a hub's explicit `scope: diff`, which the `configreg.Reinterpretation` doc and `pattern/PATTERN-config-layers.md` do not describe.
  They say a reinterpretation keeps the meaning a hub gave the value, or flags it.
  Either widen that contract to admit this case, or make `MoveWriterKeysToOwnScope` flag each `diff` entry with `lym config gate --set 'gates.<key>.scope=own'` as the way forward and leave the file unchanged.
  The location is `internal/gateslot/reinterpret.go`, `MoveWriterKeysToOwnScope`, registered at `internal/configreg/configreg.go`.
- No whole-tree run is the first to cover the dependents of a change before `finalize`.
  Check that the dependents' tests still run there.

## Merge danger

**Door:** one-way
**Blast radius:** gate
