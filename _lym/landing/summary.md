# Remove the tenter parts of `lym machine` and the sandbox write check

Loomyard is dropping all tenting, and a new tenter is being designed in a repository of its own that knows nothing of Loomyard.
This change removes the machine side and builds nothing in its place.
The removed code stays readable at the tag `before-tenting-removal`.

## What changes

- `lym machine setup` no longer checks the kernel's Landlock ABI or `dev.tty.legacy_tiocsti`,
  no longer reads a hub's shuttle config, and no longer has the `n/a` item state.
  Its other checks and installs behave as before.
  A machine that already has tenter keeps it, without a warning.
- `lym machine restore-bytes`, its hidden stage, `internal/restorebytes` and the `tent.restore` field of the language table are gone.
- `docs/tenter-network.md` and its test package `internal/tenternetdoc` are gone.
- `lym sandbox` admits a write row whatever the target hub's `shuttle.tenting` says.
  The permit, flag, slug and config write rules are unchanged,
  so a config write still cannot turn `tenting` off or unset it.
- Helpers this leaves unused are deleted from `internal/tenting`, `internal/githubclient` and `internal/standalonestate`.
  The rest of `internal/tenting` stays.

## Text that outlives the document

- The `githubclient.ErrNoTentRoute` message no longer points at the document.
  It says to run the command from a host shell,
  or to have the operator add a GET-only route to api.github.com to the hub's policy and approve it.
- `pattern/PATTERN-tent-exits.md` words the `github` and `github-api` routes as ones a hub's own policy may add,
  since the shipped policy declares neither, and states that no test holds their `allow` lists.
  Its `deny_body` rule now says what the shipped policy refuses: `mcp_servers` and the `web_fetch` and `web_search` tools.
- Research and benchmark records keep their text.
  The one broken link this leaves, in `docs/benchmarks/cold-restore-bytes.md`, is allowlisted in `internal/lymcwd/docslink_test.go`.

## Test executables

Separate from the removal, and in test code alone:
`internal/gaterun/prebuild_integration_test.go` and `internal/viewcli/header_linux_integration_test.go`
now write the executables they start under `syscall.ForkLock`, the second through `lymbin.CopyExecutable`.
Without it, a child forked during the write can keep the file open, and the start fails with `text file busy`.

## To check by hand

- Run `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `internal/creelcli`, which was not run.
  Its sandbox hub no longer turns tenting on.
- `pattern/PATTERN-tent-exits.md`, Network section:
  the `deny_body` rule stays because the shipped guard does; compare its wording with `internal/tenting/agentpolicy/grants.yaml`.
- `internal/githubclient/transport.go`, `ErrNoTentRoute`:
  confirm the steps it names can be followed, since the shipped policy has no GitHub API route and no document describes one.
- `internal/gaterun/prebuild_integration_test.go` and `internal/viewcli/header_linux_integration_test.go`:
  check the executable writes described above, which the removal does not call for.

## Merge danger

**Door:** two-way
**Blast radius:** lym
