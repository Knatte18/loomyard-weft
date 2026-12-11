# Run tenter as the lym binary's own `lym tenter` verb

tenter was a standalone program that lym looked up on PATH and started around each confined session and code run.
It is now linked into the lym binary and runs as `lym tenter ...`.
One binary needs no separate install, and lym and tenter can no longer be at mismatched versions.

What changes for the user:

- Confined starts run `<running lym binary> tenter run ...`. A `tenter` on PATH is no longer used.
- The approval command that refusals and notices name is `lym tenter approve`.
- tenter's own lines open with `lym tenter:`.
- With `shuttle.tenting` on, tenter is missing only off Linux or when the running binary's path does not resolve.
  A session then starts unconfined with a warning, and a code run fails, as both did when no tenter was on PATH.

## Design decisions

- `main` dispatches a first argument `tenter` to tenter's `cli` command before the cobra root is built.
  None of the root's hooks, flags, log setup or exit steps run in the processes that start a confined program.
  Package initialisers still run there.
- The command is mounted under a parent named `lym`, so the processes tenter starts from this binary reach it again.
  It is not part of the root, so root-level checks do not walk it and `lym --help` does not list it.
  A root flag placed before `tenter` sends the call to the cobra root, which has no such command.
- `tenting.Unwrap` reads both the new shape and the old `'<path>/tenter' run ...` shape,
  so a stored pane line from before this change is wrapped again correctly.
- Under `go test`, `tenting.Look` answers a `tenter` stub on PATH, because a test binary must not run itself again.
  Production code branches on `testing.Testing()` for this.
- The `github.com/Knatte18/tenter` dependency moves from `v0.2.0` to an untagged commit that carries `approve` and nested starts.
  `tenter.ContractOf` takes a third argument there, and `lym area show` passes `nil`.

## To check by hand

- No test starts a real confined program through `lym tenter run`.
  With `shuttle.tenting` on, on Linux, approve the policy with `lym tenter approve`,
  then start one session and run one confined `lym gate test`.
- The leak test in `cmd/lym/tenterwrapper_test.go` checks what a copy of the test binary holds after package
  initialisation: no added environment variable and no added descriptor that survives an exec.
  It does not inspect the program at the far end of a tenter start.
- The `tenting` key comment in `internal/shuttleengine/template.yaml` is what a hub's operator reads about this switch,
  and it described a standalone tenter on PATH before this change.
  Read the rewritten comment against the behaviour listed above.
- Confined code runs use the same start as sessions.
  Beyond the `lym gate test` run above, try one other, such as drift's capture or a language rename check.

## Merge danger

**Door:** one-way
**Blast radius:** tenter

Pane lines stored after this lands name `lym tenter run`.
A reverted binary has no `tenter` verb and its `Unwrap` does not read that shape, so such a line would not revive.
A wrong dispatch, or a wrong `not enforced` prefix, would stop or mislabel every confined session start
and every confined code run while `shuttle.tenting` is on:
tier commands and build steps, plan Verify lines, drift's capture and compare, the hardener's dev deploy
and the language rename checks.

The dependency upgrade also reaches the closed area (`lym area`), whether or not `shuttle.tenting` is on.
Its launcher restricts itself with `tenter.Restrict`,
whose seccomp filter now also kills a process that makes the confinement probe's `prctl` call.
