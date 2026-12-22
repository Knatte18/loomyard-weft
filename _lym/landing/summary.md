# Remove tenter from machine setup and the sandbox judge

Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard.
This change removes the machine side, and nothing takes its place.
The removed code stays readable at the tag `before-tenting-removal`.

## What goes

- **`lym machine setup`** no longer checks the kernel's Landlock ABI and `dev.tty.legacy_tiocsti`,
  and the item state `n/a`, which only those two items had, is gone.
  Every other check and install step is unchanged.
  A machine with tenter installed keeps it: nothing uninstalls it or warns about it.
- **`lym machine restore-bytes`** is deleted with `internal/restorebytes`,
  the `tent.restore` key of the language table and the helpers only the measurement used:
  `ShippedAgentPolicy`, `DefaultTokenPaths`, `StateDirUnder` and `ConfigDirUnder`.
- **`docs/tenter-network.md`** and its test package `internal/tenternetdoc` are deleted.
  `PATTERN-tent-exits.md` loses the rule on the `anthropic` route's `deny_body`, which only that document and its tests held.
- **The sandbox judge** no longer reads the tenting of a sandbox's prime.

## Behaviour that changes

- A write row on a sandbox hub is now admitted whether or not that sandbox's tenting is on.
  The permit in `creel.sandbox_hubs`, the flag and slug checks and the config write rules still apply.
- `lym machine setup` no longer reads a hub's shuttle config,
  so a `shuttle.yaml` that does not load no longer makes its report incomplete.

## What stays, and why

- `internal/sandboxhub` stays: `lym sandbox`, the strand broker and the commands that declare sandbox rows use it.
  Only its tenting check is gone.
- Its rule that a confinement key may only be set to its most confining value stays, since `shuttle.tenting` still exists.
  So `tenting=false` is still refused on a sandbox.
- `RowTentSettings` and `NodeConfigFiles` in `internal/tenting`, and `GHHostsFile` and `OldPlaceTokenFiles` in `internal/githubclient`, stay:
  the start of a tented session uses them.
- `docs/benchmarks/cold-restore-bytes.md` keeps its text as a record, and it links to the deleted network document.
  The Markdown link test therefore allows that one broken link.

## Not run

The changed packages compile and pass `go vet`, test files included, but none of their tests was run on this change.
`internal/creelcli/smoke_broker_sandbox_test.go`, which starts real servers, now sends its sandbox write without turning tenting on first.

## Merge danger

**Door:** two-way
**Blast radius:** sandboxhub
