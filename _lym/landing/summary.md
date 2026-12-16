# Fix tests and rm in a tent; hide the account config dir from test code

Under `shuttle.tenting`, a `lym gate test` from a tented agent was refused before any test started,
and `rm` failed with `/bin/sh: bad interpreter: Permission denied`.

## What changes

- **Code an agent starts from inside its tent runs without the account's config directory.**
  The account grant names a new empty directory, the code gets none of the account's variables,
  and the Claude engine leaves the confined config directory as the outer start made it.
  It still reaches the provider through the outer start's proxy, whose trusted route spends the account.
- **That nested start takes the session's own `TMPDIR`.**
  The outer policy lets a program run from that directory and from no other under lym's temp root,
  so `go test` needs it to run the binaries it links.
- **`lym claude run` refuses to start from inside a tent** while `shuttle.tenting` is on.
- **The `rm` wrapper runs.**
  The agent policy grants read and execute on `rm-guard` in the confined config directory,
  and lym creates that directory before each start made outside a tent, replacing a link or file left there.
  tenter moves to v0.10.0, whose test copy of the policy carries the same grant.
- **A refused `git revert` now names `git restore` as the way forward.**
  The refusal stays, with `--no-commit` too: a revert writes into the code store, which is read-only in the tent.
  The old way forward was a host shell, which an agent cannot reach.

## To do after the merge

Copy `internal/tenting/agentpolicy/grants.yaml` into `_tenter/` in the hub's Bolt checkout
and approve it with `lym tenter approve`, without `--standing`.
Without the new grant `rm` keeps failing,
and tenter refuses every nested start while `_tenter` is approved as a standing directory.

## To check by hand

- **A real `lym gate test` from a live tented agent has not been run.**
  The new test drives a nested start in a real hub with a program written to `TMPDIR`,
  so a later step of a real call could still meet another refusal.
- **Nested code loses the account's config directory and variables, but can still spend the account through the proxy.**
  Confirm that `docs/overview.md`, the research entry and its index line, `internal/shuttleengine/doc.go`
  and `internal/tenting/tenting.go` claim no more protection than that.
- **`lym claude run` inside a tent is refused**, not started on a config directory its policy does not grant.
  See `operatorLaunchInTenter` in `internal/claudecli/machine.go`.
- **The policy's comments require an ordinary approval of `_tenter`** and no longer describe a standing one.
  See the header and `bolt-tenter` in `internal/tenting/agentpolicy/grants.yaml`.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
