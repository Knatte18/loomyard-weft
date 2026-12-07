# Check the rename tool runs before a symbol Rename batch begins

A hub's `language.rename_tools` rule told the implementer to rename Python symbols with rope,
but nothing provided rope, said how to run it or checked that it ran.

- A new `language.rename_checks` key holds shell commands that prove the rename tools run on this machine.
- For a batch holding a symbol Rename pair, the commands run in order from the worktree root:
  in `begin-batch`, in `recover-batch` when it spawns a new recovery strand (not when it attaches to one),
  and in Weaver before the batch's attempts.
  The first that fails refuses the batch, naming the command and the tail of its output.
- With a rename tool listed and no check set, the batch goes ahead with a warning that the tool was not checked.
- `docs/python-hub.md` and the `languageconfig` package doc give the Python rule and its check,
  both through `uv run --no-project --with rope`, which leaves the project's dependencies unchanged.

Closes #414

## Design decisions

- lym still hard-codes no language, so the template's lists stay empty.
  The uv invocation is documented hub config, not a built-in default.
- An unset check warns instead of refusing, so a hub without the new key keeps working.
- `rename_checks` runs commands, so it is classed Executable and a worktree's local override cannot set it.
- A check gets the hub's env config variables, as the implementer does, and the .NET build-server switches set off.
  Each command is bounded at 10 minutes, since a first run may download the tool.
- In `begin-batch` and `recover-batch`, a failed check reuses the `rename_tool_missing` refusal
  that an empty `rename_tools` list already raises.
- Weaver stops the run with an error on a failed check.
  It now does the same for such a batch when `rename_tools` is empty, which it did not check at batch time before.

## To check by hand

- Set the Python rule and check from `docs/python-hub.md` in a Python hub's `language.yaml`.
  The change edits no existing hub's config, so such a hub keeps its old instruction and gets only the warning.
- A hub with no `rename_checks` gets no check, only the warning
  (`CheckRenameTooling` and `RenameCheckNotice` in `internal/websterengine/renametooling.go`).
  Confirm that is enough: Weaver only logs the warning, while `begin-batch` and `recover-batch` return it in `warnings`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
