# Area hub boots a beam: lym s from host, Claude and ssh grants

A hub whose area is on could not start a beam from a host shell.
`lym s` was refused as a verb over an area hub, and `lym beam start` failed inside the area:
the area's contract granted nothing on lym's Claude account state, so an account reservation hit `permission denied`,
and nothing for ssh, so `git ls-remote origin` could not read `~/.ssh/known_hosts` or reach the agent.

## What changes

- `lym s` over a hub whose area is on, run from a host shell, now starts the beam inside the area and attaches.
  A shortcut is exempt from the hub refusal when one of its argvs is, and then runs only the argvs that are.
  For `lym s` that is `beam start` and `reed attach`; its adopt, which lym refuses over the hub from outside, is left out.
  `exemptOverAreaHub` in `cmd/lym/main.go` decides the exemption, and `shortcutcli.Mount` takes a predicate that picks the argvs to run.
  `areacli.RootCheck` now takes the exemption as a bool instead of a command path and arguments.
- The refusal's way forward names the verbs a host shell can run: `lym s`, `lym beam start` and `lym reed attach`.
  It no longer points at "a shell window of the hub's server".
- The derived contract grants three more things outside the hub, none of them through the area file:
  - write on `claude-accounts` in lym's per-user state directory, where every session launch reserves its account.
    `hostGeometry` creates the directory when absent, since a rule takes a path only while it exists.
  - read on `~/.ssh/known_hosts`, a single file, when it exists.
  - connect on the socket `SSH_AUTH_SOCK` names, when it is an absolute path of a socket.
    The area's environment carries `SSH_AUTH_SOCK` as that socket and no other, so git signs through the agent and no grant covers a private key.
- `README.md`, `docs/area-contract.md` and `docs/overview.md` state the new behaviour and list each grant.

## Design decisions

- The account directory is the one write grant outside the hub that `CheckWrites` lets stand.
  lym on the host reads its records as data to pick an account and runs nothing from them, so the rule against writes a host program reads or runs still holds.
- The user's own Claude folders (`~/.claude`, `~/.claude-account<n>`, `~/.claude.json`) are not granted.
  Inside an area the Claude launch uses the area's own config directory under the hub, which the hub write grant already covers.
  `docs/area-contract.md` says so.
- The ssh agent socket is taken from the shell the area starts from, so an area started where `SSH_AUTH_SOCK` is unset or names no socket gets no ssh grant.

## To check by hand

- Claude config directories: `~/.claude`, `~/.claude-account<n>` and `~/.claude.json` are not granted;
  `internal/areaengine/ruleset.go` adds no rule for them, and `docs/area-contract.md` says so.
  Confirm that a login and a session inside an area work through the area's own config directories.
- `TestArea` in `internal/areacli` has not run: it skips on a kernel below Landlock ABI 9, and the kernel the change was written on is below it.
  Two of its subtests carry claims in this description:
  - `TheShortcutFromAHostShellIsNotRefusedAsAHostVerb` asserts that the output of `lym s` holds no hub refusal.
    If `lym s` blocks at the attach step, it times out and needs the attach step cut out.
  - `APaneTakesAClaudeAccountAndReachesSSHWithoutAKey` probes write on `ledger.json.lock` and `registry.json.lock` inside the account directory,
    a read of `~/.ssh/known_hosts`, a connect to the agent socket and a refused read of a private key.
  The ssh grants above are otherwise covered only by the `Ruleset` unit tests.
  Run `TestArea` on a host with ABI 9.
- Account reservation: no test runs one.
  `ReserveAccount` is reached only through `battencli.AdmitTaskStart` for a run that starts a Claude session.
  Start a beam in an area on a hub whose origin is ssh and confirm the reservation and `git ls-remote origin` succeed.

## Merge danger

**Door:** two-way
**Blast radius:** area
