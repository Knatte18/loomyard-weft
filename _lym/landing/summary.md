# Run tenter as the lym binary's own `lym tenter` verb

tenter used to be a separate program that lym found on PATH and started around each agent session and each worktree code run.
It is now built into the lym binary.
Every confined start runs as `lym tenter run ...`, and the operator approves a policy with `lym tenter approve`.
One binary means no separate install, and no version of tenter that can drift from the one lym was built against.

## What changes

- **Dispatch before the root.**
  `main` in `cmd/lym/main.go` checks for a first argument `tenter` before anything else.
  It then runs tenter's own command from `github.com/Knatte18/tenter/cli`, mounted under a bare parent named `lym`.
  lym's cobra root is never built on that path.
  No root hook, root flag, log setup, pause gate or exit sweep runs in a process that starts a confined program.
  tenter starts its confined child and probes by running `/proc/self/exe` with the command path before the role name.
  With the `lym` parent, that path is `lym tenter <role>`, so each role process passes through the same dispatch.
- **`internal/tenting`.**
  - `Look` answers the running lym binary through `selfexec.LymBinary`, where it used to look `tenter` up on PATH.
  - `Line`, `LineWithEnv` and `Argv` render `<lym> tenter run ...`.
  - `ApproveLine` names `lym tenter approve`.
  - tenter now opens its lines with its command path, so the `not enforced` line a check start reads opens `lym tenter: not enforced: `.
  - `Unwrap` still reads a stored pane line of the old `<tenter> run ...` shape, so a run recorded before this change is unwrapped and wrapped again, never nested.
- **tenter dependency.**
  The pinned module moves from v0.2.0 to the pseudo-version of tenter's current `main` (`0ef5f7e`).
  v0.2.0's `cli` package has no `approve` verb, and lym's messages already send the operator there.
  `tenter.ContractOf` gained a placeholders argument; the area's contract passes nil, since its policy declares no placeholders.
- **Messages and docs.**
  The way forward for a missing tenter now says to run lym from its installed binary on Linux.
  The way forward for a check that cannot start tenter names the lym binary's path.
  The package docs of `shuttleengine`, `claudecli` and `gaterun`, `docs/overview.md` and `PATTERN-cli-cobra`'s background now describe the `lym tenter` verb and its dispatch.

## Design decisions

- `lym tenter` is not added to `newRoot`'s tree.
  Added there, it would sit under the root's persistent hooks, which run for every subcommand, and tenter's host contract forbids that.
  The tree walks would also demand lym's audience annotations of tenter's hidden role commands.
  So it does not appear in `lym --help`.
- Under go test, `Look` answers a `tenter` a test puts on PATH, standing in for the lym binary.
  The running binary is then a test binary, which must never be run again.
  This keeps the existing tests that drive a refused start and a confined deploy through a stub.
- The test for leaks runs a child copy of the `cmd/lym` test binary, which links every package lym links.
  `TestMain` reports the child's state on its first line, before any test setup touches the process.
  The test fails on any environment change and on any descriptor above standard error left open across an exec.
  Descriptors the parent itself passes to every child are left out.
  The child starts with `LYM_LOG_FILE` set, so the logger's initialiser opens its file during the check.
  A real `lym tenter run` start cannot serve here.
  It needs an approval in the approval store under the user's home, which tenter reads from the password database, and no test may write there.
- tenter itself passes the confined program only the variables its policy keeps.
  So the environment check guards the role processes between the wrapper and the program, as well as the program.

## Tests

- `TestRunTenter_MountsTenterUnderLymsName` (`cmd/lym`, tier0) runs the dispatch with no program.
  It pins the exact usage line under the `lym tenter` command path, with exit status 125.
- `TestTenterWrapper_LymPassesNoFileOrVariableToTheProgram` (`cmd/lym`, tier1) is the leak check described above.
- The tests that pinned the wrapped line, `Argv`'s arguments and the `not enforced` prefix now expect the `tenter run` shape.
  These are the `internal/tenting`, `internal/shuttleengine` and `internal/cardverify` tests.
  `TestUnwrap` gains rows that unwrap the old shape, with and without placeholders, and a row that leaves another verb's line alone.

## Merge danger

**Door:** one-way
**Blast radius:** sessions

Pane lines stored after this change carry the `lym tenter run` shape.
A revert's `Unwrap` does not read that shape, so a session revived after a revert would start nested inside the old wrapper rather than wrapped afresh.
A wrong dispatch, or a wrong `not enforced` prefix, would stop or mislabel every confined session start while `shuttle.tenting` is on.
