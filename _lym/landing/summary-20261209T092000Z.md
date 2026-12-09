# Heddle: an operator layer, conditions on entries, and placement rules

Heddle gains a third instruction layer for the operator's own rules, and entries gain a condition that limits them to repositories that track a matching file.
The rules for where an instruction to agents belongs are now written down beside the engine.

## Operator layer

- The operator layer is `heddle.json` in the per-user lym config directory: `$XDG_CONFIG_HOME/lym` or `~/.config/lym` on Linux, `%LOCALAPPDATA%\lym` on Windows.
  It sits outside every repository, so every hub on the machine reads it.
  The engine resolves it through `standalonestate.AbsoluteUserConfigDir`, and a missing file is an empty layer.
- Render order is shipped, then derived, then operator, then repository.
  In a rendered file, operator texts sit under `# The operator's instructions`, between lym's section and the repository's.
- `lym heddle set` and `remove` take `--layer operator`.
  An operator write holds a lock beside the file (`heddle.lock`), renders every live worktree as other writes do, and starts no Bolt sync, since no Bolt file changed.
  `list` and `get` show its entries with layer `operator`.
- A malformed operator file does not stop a render.
  Like the override file, it becomes a warning, and the operator's entries are left out.
- `HEDDLE.md` leaves the operator layer out.
  That file is committed and shared through the Bolt checkout, and the operator layer belongs to one machine.
  The overview's intro says so and points at `lym heddle list`.
- `heddleengine.NewRenderer` resolves the directory.
  `cmd/lym` builds one renderer for the worktree seam and the passage reader.
  A zero `Renderer` reads no operator layer, which keeps the engine's tests hermetic.
  The CLI's test binary points `XDG_CONFIG_HOME` and `LOCALAPPDATA` at a path that does not exist, so its tests never read the operator's real file.

## Conditions on entries

- An entry may carry `"when": {"tracks": "<glob>"}`.
  It then renders only where the repository tracks a file matching the glob.
  `lym heddle set --when-tracks '<glob>'` sets the condition, and an empty glob clears it.
- The glob is a git pathspec read from the repository's top, so `*.ipynb` matches a notebook in any directory.
  `fabricengine.TracksMatching` answers it with `git ls-files` through `gitrepo`, and a directory in no repository tracks nothing.
  The heddle engine still runs no git itself.
- Render, show, a session's passages and its file entries all check conditions at the worktree's anchor, asking git once per glob.
  A condition that git cannot answer leaves its entry out: a render reports a warning, and the other paths log one.
- The shuttle `PassageReader` seam now carries the session's anchor, from `configengine.Dirs.Anchor` in both engines, so prompt passages are narrowed too.
- The condition keeps unknown keys on rewrite, as the rest of `heddle.json` does.
  A condition holding only keys this binary does not know is ignored at render time.
  The Bolt replayer merges `when` as a field of its own.
- The shipped `lym-notebooks` entry now carries `*.ipynb`, so it no longer renders into a Go or C# hub.
- `HEDDLE.md` shows every entry whatever its condition, with the glob beside the entry.

## Placement rules

`internal/heddleengine/placement-rules.md` holds the rules:

- who a rule holds for decides its layer;
- who needs it, and when, decides its carrier;
- a rule stands in one place, and missing loading is fixed rather than the text copied;
- a rule names no count, model or bound.

The package doc points at the file.
`PATTERN-heddle-instructions` gains the operator layer, conditions and a placement entry, and `docs/overview.md`'s module line is updated.

## Design decisions

- A condition is checked at each render: when a worktree is made, at a take-in of an instruction file, at a hand render and after a heddle write.
  A take-in that adds the first matching file does not trigger a render by itself.
  The next render picks the entry up.
- The operator file sits in the per-user config directory, not the state directory.
  The rules there are written by the operator rather than being a cache, and the record names `~/.config/lym/heddle.json`.

## Tests

- `TestApplicable` covers the condition filter.
- `TestStore` gains rows for an unparsable glob and a pathspec-magic glob, for setting and clearing a condition, and for an unknown condition key surviving a rewrite.
- `TestRender` gains a subtest for the operator section and passage order, and for a malformed operator file.
- In the CLI's integration test, an operator entry conditioned on `*.ipynb` stays out of `CLAUDE.local.md` until the prime commits a notebook, then renders between lym's and the repository's sections.
- Existing render expectations skip shipped entries that carry a condition, since a temporary anchor tracks nothing.

## Merge danger

**Door:** one-way
**Blast radius:** heddle

`heddle.json` gains the `when` key. An older binary keeps it as an unknown key and renders the entry everywhere. Operator files written on a machine stay after a revert.
