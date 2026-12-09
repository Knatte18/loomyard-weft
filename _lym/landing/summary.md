# Heddle: operator layer, entry conditions, placement rules

Heddle gains a third instruction layer, the operator's own, and a per-entry condition that limits an entry to some repositories.
The rules for where an instruction lives are now written down beside the engine.

## What changes

**Operator layer.**
The operator's own `heddle.json` sits in the per-user lym config directory, outside every repository:
`$XDG_CONFIG_HOME/lym` or `~/.config/lym` off Windows, `%LOCALAPPDATA%\lym` on Windows.
It holds entries in the repository layer's form and applies to every hub on the machine.
It renders after the shipped entries and before the repository's.
In `CLAUDE.local.md` and `AGENTS.override.md` it gets its own heading, which appears only when another section precedes it.
A missing file is an empty layer.
A file that does not decode is reported as a warning and ignored, as an override file already is.

- `lym heddle set` and `remove` take `--layer operator`, which writes that file under a lock beside it.
  No overview lists the file and no sync commits it, since it belongs to one machine.
- `lym heddle list` shows its entries with layer `operator`, and `get` lists any later entry sharing a slug as shadowed.
- The agent area gains a read grant on the file (`operator-instructions` in `areaengine/grants.yaml`),
  so sandboxed sessions can read the operator's entries.

**Conditions.**
An entry may carry `"when": {"tracks": "<glob>"}` and then renders only in a repository that tracks a file matching the glob.
`lym heddle set <slug> --when-tracks '<glob>'` sets it, and an empty glob clears it.
The glob is a git pathspec read from the repository's top, where `*` also matches `/`, so `*.ipynb` matches a notebook anywhere.
The check is `fabricengine.TracksMatching`, which asks git once per glob per render.

- Shipped `lym-notebooks` now carries the condition `*.ipynb`, so a Go or C# hub no longer gets it.
- File renders, `show`, and the passages and file entries a session launch reads all apply the condition.
  `Renderer.Passages` and `FileEntries` therefore take the session's worktree anchor,
  and an empty anchor names no repository, so it drops every conditional entry.
- A condition that names nothing, or a glob that opens with pathspec magic or does not parse, is refused when the entry is set.
- A condition git cannot answer leaves its entry out with a warning that names the cause and the way forward.
- A condition holding only keys this binary does not know always holds, and its keys are written back unchanged.

**Placement rules.**
`internal/heddleengine/placement-rules.md` states which layer holds a rule and which carrier delivers it.
The `heddleengine` package doc and `pattern/PATTERN-heddle-instructions.md` point at it.

## Design decisions

- The operator layer is read through `Renderer.OperatorDir`.
  `NewRenderer` fills it from the config directory, and a directory that does not resolve is logged and leaves the layer unread.
  Only a write to the layer is refused in that case.
- `Entry.When` is a pointer, and `Condition.Unknown` keeps keys a newer binary wrote.
  The Bolt replayer compares an entry's condition as its JSON text, so a change of condition replays as a change.
- `appendUnknown` no longer writes a comma before the first key of an object that has no known member.
  Without that, a condition holding only unknown keys encoded as invalid JSON.
- `readHeddleStanding` in `cmd/lym/passagereader.go` becomes `heddlePassageReader`.
  It takes the session's worktree anchor, so a session's passages and file entries honour conditions.

## To check by hand

- Run `lym heddle set <slug> --layer operator ...` on a machine with no config directory variable set,
  and confirm the refusal names the way forward.
- Render a Go or C# hub and confirm `CLAUDE.local.md` has no notebook section, then a hub that tracks a `.ipynb` file and confirm it does.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
