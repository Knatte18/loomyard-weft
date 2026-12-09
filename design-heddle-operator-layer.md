# Heddle: an operator layer, conditions on entries, and the placement rules

`heddle-operator-layer` · Task · feature, heddle, docs · running · Code-Burler-Review

## Aim

Give heddle the layers and conditions that the placement rules below need, and write those rules down where lym's developers find them.

## The placement rules (operator, 2026-12-09)

Document these in `internal/heddleengine/doc.go` or a markdown file beside it, as lym's rules for where an instruction lives:

1. Who a rule holds for decides its layer:
   every hub that runs lym is shipped; this repository alone is the repository layer; the operator alone, in every repository, is the operator layer.
2. Who needs it, and when, decides its carrier:
   - every agent of either engine, all the time: the `agents-file` target, which renders into `CLAUDE.local.md` and `AGENTS.override.md`;
   - Claude agents alone: `claude-file`, or `claude-prompt` for the system prompt; Codex agents alone: `codex-file`;
   - Claude's tool permissions and settings: `claude-settings`;
   - the orch, all the time: the orch role text under `contracts/orchrole` when shipped,
     and the `orch-prompt` target for the repository and operator layers;
   - the orch at one kind of mail: that kind's autonomy stencil under `contracts/stencils/autonomy/`;
   - one role at one row: that role's stencil;
   - every role that picks an entry's recipe, profile or bundle: the `board-policy` skill, which each of those roles loads;
   - how a command is used: its skill, such as `ly:board`, or its `--help`.
3. A rule stands in one place, chosen so that it is already loaded for every agent it concerns.
   When no carrier reaches exactly those agents, fix the loading, never copy the text.
   A short pointer, such as "written by the rule on X", is fine where it helps the reader.
4. A rule names no count, model or bound; it names the command that shows them, such as `lym board profiles`.

## The operator layer

- A third heddle layer read from the operator's own file outside every repository, `~/.config/lym/heddle.json` on Linux and its equivalent on Windows.
- It holds entries in the same form as the repository layer, renders after the shipped and before the repository entries,
  and applies to every hub on the machine.
- `lym heddle set --layer operator` writes it; `lym heddle list` shows its entries with layer `operator`.
- A missing file is an empty layer.

## Conditions on an entry

- An entry may name a condition under which it renders, so an entry that fits only some repositories reaches only those.
- The first condition is that the repository tracks a file matching a glob.
- The shipped `lym-notebooks` gets the condition `*.ipynb`, so it no longer renders into a Go or C# hub.
