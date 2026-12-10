# Mount tenter's own CLI as lym tenter

lym called tenter's library function `Restrict` alone, so tenter's mount namespace, network namespace and config approval never applied on lym's path.
This change mounts tenter's own command under lym's root as `lym tenter`, the first step toward lym running under tenter.
How lym starts its sessions does not change: the area still calls `Restrict`.

## What changes

- `go.mod` takes `github.com/Knatte18/tenter` at `v0.2.0`.
  Its package `cli` exports the tenter command as `cli.Command`.
  A verb's failure comes back as a `*cli.ExitError`, and `cli.ExitStatus` maps an error to the exit status.
- `cmd/lym/tentermount.go` mounts `cli.Command()` under the root as `tenter` and marks it with an annotation.
  `lym tenter <verb>` behaves as `tenter <verb>`:
  - the root's `PersistentPreRunE` returns at once for the subtree;
  - `run` finds the target first and executes a tenter invocation outside `clihelp.RunRoot`, so tenter's lines get no JSON error envelope and no exit sweep;
  - the exit status is the one `cli.ExitStatus` answers;
  - an error with no `*cli.ExitError` in its chain prints one `lym tenter: <err>` line, as tenter's own `main` does.
- `lym area show` keeps stating the area's network as open.
  In v0.2.0, `tenter.ContractOf` takes a `NetworkPolicy` and states the network of a program confined in a network namespace of its own.
  The area restricts its processes in place with no such namespace.
  `areaContract` in `internal/areacli/show.go` passes a valid closed policy and replaces the network line with the open-network statement that v0.1.0 printed.
  The rest of the contract is what tenter v0.2.0 renders.
- `docs/overview.md` lists the `tenter` module and qualifies "All commands print JSON" to exclude `lym tenter`.

## Design decisions

- **The root hook steps aside for the subtree, and the root keeps its global `cobra.EnableTraverseRunHooks`.**
  tenter's package doc asks a host to keep its persistent hooks, and the code before and after `Execute`, out of the subtree.
  Its hidden roles re-run the binary as `lym tenter <role>` before the confinement, and they take their arguments unparsed.
  An early return in the root's hook keeps the global untouched, since tests call `run` concurrently.
  Routing in `run` on the `Find` target also covers a root flag before the mount, such as `lym -v tenter …`.
- **The mount is marked by an annotation instead of by its name**, so the subtree check does not depend on what tenter calls its command.
- **lym's CLI form guards skip the subtree.**
  tenter's commands keep their own `Short`, `Use`, audience-free annotations, usage errors and exit 125.
  `walkCommands` in `cmd/lym/clitree_test.go` skips the mount as it skips cobra's completion.
  `tenter` joins the root's `Available modules` list.
  The sandbox coverage allowlist names it with a reason, since its `run` confines a program in namespaces on the host.
- **lym's root persistent flags reach the subtree's visible commands.**
  Those flags are `-v`/`--verbose`, `--envelope`, `--json` and `-h`/`--help`,
  and tenter's hidden roles take them unparsed.
  `-v` and `--envelope` are accepted and do nothing there,
  and `--json` prints cobra's plain help, with lym's Global Flags block, and exits 0 instead of tenter's 125 refusal.
  tenter's `cli` package doc lets a host accept what these flags do in the subtree.
- **lym's package initialisers still run in every process of the subtree**, the hidden role processes before the confinement included.
  Among them, the logger opens and creates `LYM_LOG_FILE` when it is set.
  `internal/logger` is not changed here.
- `pattern/PATTERN-cli-cobra.md` gains a `Mounted tenter command` section stating these rules.

## Tests

`cmd/lym/tentermount_test.go` drives `run` with `tenter` and with `-v tenter bogus`.
It pins tenter's own usage line under the name `lym tenter`, exit status 125, and an empty stdout, so no envelope is written.

## To check by hand

- The mount inherits lym's root persistent flags (`cmd/lym/tentermount.go`, `newTenterCommand`; `cmd/lym/main.go`, root flags).
  Confirm that `lym tenter --json` printing cobra's help and exiting 0, where `tenter --json` exits 125, is acceptable for this first step.
- `lym tenter run <program>` confining a real program was not run on a host here.
  Run it once on Linux and confirm the mount namespace, network namespace and config approval apply as with `tenter run`.
- With `LYM_LOG_FILE` set, run `lym tenter run …` and confirm the log file the hidden role processes open before the confinement does no harm.

## Merge danger

**Door:** two-way
**Blast radius:** cli
