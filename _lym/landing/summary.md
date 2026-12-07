# The closed area's outside reach is a grant list each hub can extend

## What changes

What a hub's closed area reaches outside the hub, beyond the grants derived from the hub's own layout, is now the per-name map `area.grants` in the hub-wide `area.yaml`.
The template holds the default list.
A hub's own `area.yaml` adds a grant under a new name, or replaces a default under its name, and every other default stays as the template has it.
`area.grants` is a Guard key, so the local layer refuses it, and a load refuses a grant of an unknown kind, an unknown access or a path that is neither absolute nor opens with `~`, `{area}`, `{lym_config}` or `{creel_root}`.

A grant has a kind:

- `path` gives some of `read`, `write`, `exec`, `ioctl` and `connect` on a path; a `*` in the last element matches files, and a path absent on the machine gets no rule.
- `shell_rc` starts an area shell from an rc file the area owns.
- `machine_id` has `area start` write the machine id on the host before the area starts.
- `path_from_exec` builds the area's `PATH` from the host's directories the area may execute in.
- `env_keep` keeps the `LYM_` variables it names; the area keeps no other `LYM_` variable.

The shipped defaults:

1. The area shell starts from `<hub area dir>/shell/bashrc`, which `area start` writes with no link followed.
   It sets a prompt opening `(area)`, `HISTFILE` under the hub's area directory, and the area's `PATH`.
   reed now starts bash with `--rcfile` both for a session's first pane and for the `default-command` pin.
   Before, the first pane ran the configured shell bare, so bash read the host's `~/.bashrc` and was denied.
2. Read, write and ioctl on `/dev/tty`, so a passphrase prompt works.
   A write grant on a device file is exempt from the host-input write check, as `/dev/null` and `/dev/pts` are.
3. `area start` writes the machine id on the host first, so lym inside only reads the machine record.
4. Read on `~/.ssh/config` and `~/.ssh/*.pub`; private keys stay denied.
5. `PATH` is the host's `PATH` cut to the directories that lie within an execute row or hold one, and `LYM_LOG_LEVEL` and `LYM_TRACE` are kept.
6. Connect on `{creel_root}`, so an orch posts creel mail to every hub on the machine that trusts it.

The read grants on `~/.gitconfig`, `~/.config/git`, `~/.ssh/known_hosts` and the machine record, and the connect on the creel root, move from code into the list.
`area init` no longer writes the git configuration and machine record as area-file read rows, since the list covers them.
`area show` lists the list's rules with the source `config`.

The switch write from a host shell, `config area --set enabled=…`, now writes the hub's file sparse.
It used to write the whole template, which would have pinned the template's grants in every hub's file and kept later defaults from reaching it.

## Design decisions

- The Claude Code state home under the hub's area directory, the design round's fourth default, is left out.
  Claude Code finds its state through `XDG_STATE_HOME`, and lym resolves its own per-user state directory from the same variable.
  Setting it on a Claude session would move lym's state for every lym call the session's tools make.
  It is filed as its own follow-up, `area-claude-state-home`.
- Each kind's behaviour is code, and which behaviours apply is the list.
  A hub can add path and variable grants; it cannot remove a default, which the record did not ask for.
- Agents inside the area can write the hub's `area.yaml`, as they can write `area.enabled`.
  A grant they add widens the area only at the operator's next `area start`, and `area show` lists it before then.
- The tier-3 survey walk keeps its stand-in programs through a hub `env_keep` grant for `LYM_REED_CLAUDE` and `LYM_SHUTTLE_CLAUDE`.
  The walk's own `PATH` entries outside the execute rows are now cut from the area's `PATH`.

## Tests

- `TestArea`'s new step opens a window in the area's prime session.
  It checks that the shell answers with the area's `HISTFILE` and prompt and shows no denial.
  It also checks that a pane reads a hub-added grant and is denied a sibling file, and that it reads `~/.ssh/config` and a `.pub` file and writes `/dev/tty`.
  The machine record holds an id after the start, and every `PATH` entry is covered by an execute row.
  An unlisted `LYM_` variable from the starting shell reaches no area process.
- `TestGrants` covers the template load with a hub grant added, each refused grant, path expansion, `AreaPath`, the rc content and the kept names.
- `TestRuleset`, `TestCheckWrites` and `TestEnv` follow the moved grants, the device exemption, the area `PATH`, the kept names and the rc variable.
- reed's shell-line table and `TestServerSpawnArgv` cover `--rcfile` for the first pane and the pinned default command.

## Merge danger

**Door:** two-way
**Blast radius:** area
