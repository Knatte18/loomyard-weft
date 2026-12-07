# Check the hub's rename tool runs before a symbol-rename batch begins

A hub's `language.rename_tools` rules tell an implementer which structure-aware tool renames a symbol and how to run it.
Nothing provided that tool or checked that it ran.
On a Python hub the rule said to rename with rope, while rope was installed nowhere and no `python` was on `PATH`,
so each agent with a Python rename had to find its own way to run it, or could add rope to the project or rename by hand.

## What changes

- **`language.rename_checks`**, a new key of `language.yaml`: shell commands that each exit 0 only when a tool the rules name runs on this machine.
  It is classified Executable, so a worktree's local override cannot set it, and its template default is the empty list, which runs no check.
- **`languageconfig.CheckRenameTools`** runs the checks in order from a directory and stops at the first that fails.
  Its error wraps `ErrRenameToolUnrunnable` and names the command, the directory, the exit code and the last 1000 bytes of the output.
  `RunRenameCheck` runs one command through `verifyrun` with a ten-minute bound, since a first `uv run --with` may fetch the tool first.
- **`websterengine.CheckRenameTooling`** refuses cards holding a symbol Rename pair when the hub lists no rename tool, as before,
  or when a check fails.
  Webster's `begin-batch` and `recover-batch` call it before anything is recorded or spawned,
  and Weaver calls it at the start of each batch, before the first attempt's strand.
  The refusal still wraps `ErrRenameToolMissing`, so Master's `rename_tool_missing` envelope and its stuck handling are unchanged;
  its way forward now says to make the tool run on this machine or correct `language.rename_checks`.
  A batch holding only file pairs runs no check.
- **The Python rename rule** in `docs/python-hub.md` and the `languageconfig` package doc names the invocation
  `uv run --no-project --with rope python <script>`, which runs rope in uv's own cached environment and leaves `pyproject.toml` and `uv.lock` unchanged.
  The guide pairs it with the check `uv run --no-project --with rope python -c "import rope"`.

## Design decisions

- The check is a separate list of commands rather than a parse of the rename rules:
  the rules are free prose rendered verbatim into the prompt, and the repository hard-codes no language, so only the hub can say what proves its tool runs.
- The check runs at batch start rather than in the plan checks.
  A plan writer cannot fix a machine's missing tool, and the batch start is the last point before an agent is told to run it.
- Webster's begin and recover dependencies, Weaver's run dependencies and the Webster CLI carry one `RenameTooling` value
  (rules, checks and an injectable runner) in place of the bare rule list.
  This keeps `internal/websterengine/recoverbatch.go` and `internal/loomcli/wiring.go` at their file-length ratchet entries,
  and lets the engine tests script the runner instead of spawning a shell.
- `internal/languageconfig/renamecheck.go` joins the allowlisted direct callers of `verifyrun.Run` in `cmd/lym/verifiedtree_test.go` and `PATTERN-gate-slot`:
  it proves a tool runs and verifies no tree.
- The real shell run is covered once, by the subprocess test of `RunRenameCheck`; every other case uses a scripted runner.

## Tests

- `TestCheckRenameTools`: order, stop at the first failure, the quoted output tail, and a command that cannot run to an exit.
- `TestRunRenameCheck`: a real shell's working directory, exit code and standard error.
- `TestBeginBatch_Refusals`: a failing check refuses and records no batch; passing checks run from the worktree root; a file-only batch runs none.
- `RecoverSpawnOrAttach`'s rows: a failing check refuses before any strand starts.
- `TestRun` (Weaver): a failing check stops the row before any strand, naming the check.
- `TestLoad_*` and `TestWireHub_LanguageSkills`: the key loads, is refused in a local override, and reaches Webster's begin and recover dependencies.

## Merge danger

**Door:** two-way
**Blast radius:** webster
