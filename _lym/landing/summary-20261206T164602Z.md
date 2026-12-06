# Area hub boots a beam: host `lym s`, Claude account and ssh grants

A hub whose closed area is on could not start a beam from a host shell, for three reasons:

- `lym s` was refused over the hub, and the refusal named "a shell window of the hub's server", which no verb opens from a host shell.
- Inside the area, the account reservation could not take `ledger.json.lock` or `registry.json.lock` under `claude-accounts` in lym's per-user state directory.
- `git ls-remote origin` over ssh failed: the area could not read `~/.ssh/known_hosts` or reach the ssh agent.

## What changes

**`lym s` from a host shell.**
A shortcut is now exempt from the area-hub refusal when one of its argvs is exempt.
From outside the area, it runs only those argvs.
`lym s` therefore runs `lym beam start`, which starts the area and runs the start inside it, and then the host form of `lym reed attach`.
It leaves out `lym adopt --here --no-orch`, which lym refuses over the hub from outside.
`shortcutcli.Mount` takes the predicate that decides which argvs run.
`cmd/lym` supplies it, and `areacli.RootCheck` now takes the exemption as a bool instead of the command path.
The refusal's way forward now names `lym s`, `lym beam start` and `lym reed attach` as the host-shell verbs,
and a pane opened by `lym reed attach` for any other verb.

**Derived grants.**
`areaengine.Ruleset` now derives three more rules from the geometry:

- write on lym's machine-wide Claude account directory (`claude-accounts`), which `hostGeometryOf` creates when absent so that a fresh machine gets the rule;
- read on `~/.ssh/known_hosts`, when it exists, and on no private key;
- connect on the socket `SSH_AUTH_SOCK` names at the area's start, when that is an absolute path to a socket.

`areaengine.Env` sets `SSH_AUTH_SOCK` in the area's environment to that socket alone.
The host value is still dropped.
`CheckWrites` exempts the Claude account directory, as it does the hub's creel directory: it sits under `~/.local`, which is a host input,
and host-side lym only reads its records as data.
`docs/area-contract.md`, `docs/overview.md` and the package docs list the new grants.

## Design decisions

- **No grant on `~/.claude`, `~/.claude-account<n>` or `~/.claude.json`.**
  Inside an area, `claudeengine.accountLaunch` already points every account at the area's own config directory under the hub.
  The hub write grant covers that directory, so the config directories that sessions in the area use are already writable.
  A write grant on the user's own Claude directories would let an agent change settings and hooks that Claude on the host runs.
  `hostInputs` lists those directories so that no write grant reaches them, and this change keeps that.
- **Other lym state a beam start writes outside the hub.**
  I read the beam start, run start and landing paths for writes outside the hub.
  The only blocked write is the Claude account directory.
  - The hub and area registries under `hubs` stay read-only: the host writes them at `lym area start`.
  - GitHub and Slack credentials come from the area's own token and Slack directories.
  - Window placement runs on the host through the supervisor.
  - The dobby's desktop launcher writes `~/Desktop`, which a host program runs, so it stays refused. It already only logs a warning.
- **`lym s` leaves out its takeover over an area hub.**
  `lym adopt` is refused from outside the area.
  When another machine owns the prime, the start inside the area refuses with its own way forward.
- **Test of the reservation.**
  The new `TestArea` subtest writes the lock files of the session ledger and the registry from a pane.
  It does not run a full reservation, because that needs a registered Claude account with a login.
  It also reads the known hosts from a pane, has a private key read refused, and connects to an agent socket through the pane's own `SSH_AUTH_SOCK`.

## Tests

- `internal/areaengine`: `TestRuleset` pins the three new rules and their contract entries.
  The empty-geometry case drops them.
  `TestCheckWrites` holds that the Claude account directory under a host input passes.
  `TestEnv` holds that the area takes the agent socket from the roots only.
- `internal/areacli`: `TestArea` (tier 2) adds the subtest `APaneTakesAClaudeAccountAndReachesSSHWithoutAKey`.
  It restarts the area with a listening agent socket and a `known_hosts` file in place.
- `internal/shortcutcli`: a row shows that an argv left out does not run, and that trailing words go to the last argv that runs.
- `cmd/lym`: `TestShortcuts_FileAndRootListing` pins which shipped shortcuts a host shell runs over an area hub and which argvs they keep:
  `a` keeps `reed attach`, and `s` keeps `beam start` and `reed attach`.
  The area-hub refusal test expects the new way forward.

## Merge danger

**Door:** two-way
**Blast radius:** area
