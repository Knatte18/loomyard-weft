# Card 25 — test-speed-names-the-module

**Prosa:**
- `PATTERN.md`
- `pattern/PATTERN-test-speed.md`
- `docs/overview.md`

**After:**
- `1-module-and-tier-check`
- `18-gate-runs-nested-modules`
- `21-scans-walk-the-module`

**Intent:** State the module's side of the test rules now that the code holds it.

The entry's line in `PATTERN.md` becomes:

```markdown
- `PATTERN-test-speed` — Tests: via `lym gate test` by key; one `tiergate.Require` tier (`lymnet`: its tier check), lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget. (test) — [background](pattern/PATTERN-test-speed.md)
```

The background says, each where its section already treats the subject:

- A test of the network module opens with `tiercheck.Require`, which reads the same variable, and `internal/testkit/tiergate`'s tests hold the two together.
- A `lym gate test` with no target and every whole tier run cover the module,
  and `lym gate test ./lymnet/<pkg>` runs one package of it; `./...` from the root holds none.
- A `//lym:guard` or `//lym:only` marker in the module marks nothing, so a guard over its files lives in lym.
- The module's `spawn` and `gitstore` calls are barred in a `tier0` file.

`docs/overview.md`'s section on the test kits names the module's `testkit` packages beside `internal/testkit`:
`testmain`, `tiercheck` and `netkit`.
