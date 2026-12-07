# Make the closed area's outside access a grant list each hub can extend

A closed area hit denials in ordinary use.
A pane's bash tried to read the host's `~/.bashrc`, a passphrase prompt could not open `/dev/tty`,
ssh could not read its config, and on a machine with no machine id no run could start inside.

What the area reaches outside the hub beyond lym's own layout is now `area.grants` in the hub-wide `area.yaml`.
The template holds the defaults, and a hub adds a grant under a new name, or replaces a default under its name.
[docs/area-contract.md](docs/area-contract.md) describes the grant kinds and shows an example.

## What changes inside an area

- bash panes start from an rc file the area owns, with an `(area)` prompt, history under the hub's area folder
  and the area's `PATH`. This includes the first pane and the Selvage pane. zsh and fish get no such prompt or history.
- `/dev/tty` is granted read, write and ioctl.
- `~/.ssh/config` and `~/.ssh/*.pub` are readable. No default grants a private key.
- `lym area start` writes the machine id on the host before the area starts.
- `PATH` keeps only the host's folders that lie within an execute grant or hold one.
- Only `LYM_LOG_LEVEL` and `LYM_TRACE` are kept of the host's `LYM_` variables, where every one but `LYM_LOG_FILE`
  and the spawning process's identity was kept before.
  A hub that relies on another one has to add an `env_keep` grant.
- The grants on git configuration, known hosts, the machine record and every hub's message socket
  move from code into the default list.

## Design points

- `area.grants` can widen the area, so the local config layer refuses it.
- Agents inside the area can write the hub's config. A grant they add takes effect at the operator's next start,
  and `lym area show` lists it with the source `config` beforehand.
- An invalid grant fails the load of the whole area config, including the read of `area.enabled`,
  until the file is fixed from a host shell.
- A path grant covers its resolved target. A write grant passes the same check as an area file's write row,
  except on terminal and sink devices.
- `lym config area --set enabled=...` from a host shell no longer starts an absent file from the template,
  so a later template's defaults still reach the hub.

## Not included

Claude Code still has no state home of its own inside the area.
Setting `XDG_STATE_HOME` on the session would also move lym's state folder for every lym call its tools run.

## To check by hand

- Enter a real ssh key passphrase in an area pane. The tests only write to `/dev/tty`.
- `internal/areacli/geometry.go`: the comment on `userDirsRunByTheDesktop` lacks a space before "are".

## Merge danger

**Door:** two-way
**Blast radius:** area
