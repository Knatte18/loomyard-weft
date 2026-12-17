# Add shuttle.tenting=shim: the git shim with no tenter confinement

## Why

lym's git shim reached an agent's PATH only while `shuttle.tenting` was on,
so its git rules could not be tried apart from tenter's file and network confinement.
In daily use under tenting, most of what can stall a run is git: a refused `push`, `rebase`, `stash` or `--amend`,
and commits through the strand broker.
The new value lets a hub run its agents on the shim's git rules first and turn the full tent on later.

## What changes

`shuttle.tenting` now takes `false`, `true` or `shim`.
Every spelling that loaded as a boolean, such as `on` or `no`, keeps its meaning.
Any other value fails the config load with an error that names the three.

At `shim`, a session's launch and revival run outside tenter with the shim directory first on PATH
and the variables a tented session gets for the shim.
The shim therefore forwards the session's code-store writes to the strand broker, as it does inside a tent.
A missing or unapproved host git policy refuses the start, since the broker's git runs under that policy.
The state needs a kernel that enforces tenter; on any other it reads `n/a`.

The shim is a convenience and never the boundary.
Nothing confines a session at `shim`: a call of the real git by its path skips the shim and writes the store,
and the commit hooks run unconfined.

Reed's status bar and the hub view gain a `shim` button between `on` and `off`.
The machine setup report asks a hub at `shim` for the kernel items too.

## Design decisions

- **No shim for the prime's checkout or for a run kept outside tenter.**
  The broker runs no git in the prime, so a shim there would forward writes that nothing runs.
  These sessions, the orch's included, run as with the switch off.
- **Code lym runs gets no shim.**
  Test, build, verify, format, drift, dev-deploy and rename-check commands have the shim's PATH entry and variables
  taken off their environment, though the session starting them has both.
  There are two exceptions.
  A verify or card line that is a single `lym gate test --wait` call keeps the environment,
  and that call takes the shim off what it runs.
  `lym batten`'s land and row commands keep it too, as listed under Known limits.
- **Most rules that ask whether tenting is on treat `shim` as off.**
  The prime dobby is an exception: it keeps creel's daemon up at `shim`, since the shim forwards through it and starts none.
- **A change between `false` and `shim` restarts no running session.**
  The shim reaches it at its next launch or revival.
  A change between `true` and `shim` restarts it, and from `true` to `shim` the host git policy is checked first,
  so a refusal leaves the session running inside tenter.
- **`true` and `false` stay booleans in the file**, so no hub's config needs reinterpreting.

## Known limits

- A relaunch for a usage limit or a failed login ends the session's process before the host git check.
  At `shim` with no approved policy, such a relaunch ends the run.
- `lym batten`'s land and row commands inherit the caller's environment, shim included.

## Tests

New and extended tests cover the rendered shim line and its reading back, launch and revival at `shim`,
the config values, the held restart from `true`, the daemon start, the gate's child environment
and the third button on Reed's status bar.
The tmux recordings are recorded again with that button.
The hub view's `shim` button has no test.
Of the places that take the shim off code lym runs, only the gate's child environment has a test.

## To check by hand

- Boolean spellings and the tenting switch: `TentingSwitch.UnmarshalYAML` in `internal/shuttleengine/tentingstate.go`
  should accept every spelling that loaded before.
- Creel daemon upkeep at `shim`: `ensureCreelWhileTenting` in `internal/beamcli/dobbyprime.go` should start the daemon.
- Restart from `true` to `shim`: `restartOnTentingChange` in `internal/shuttleengine/tentingrestart.go`
  should check the host git policy before it stops the session.
- Documentation of the switch: `docs/overview.md` and `docs/design/gui/spec.md` should describe four states
  and three buttons.
- Rule documents: `PATTERN.md`, `pattern/PATTERN-gitrepo-client-boundary.md` and `pattern/PATTERN-tent-git-writes.md`
  should not tie the shim to a tent.
- The merge danger below: confirm that `one-way` and `hub` are not understated,
  given that creel's daemon, the broker, the dobby and the orch load the same shuttle config and would refuse `shim`
  on an older binary.

## Merge danger

**Door:** one-way
**Blast radius:** hub

The change writes no setting on its own.
Once a hub sets `shim`, a binary built before this change fails to load that hub's shuttle config and starts no session.
Every machine of a hub needs this build before the hub sets `shim`,
and the hub must set the switch back to `true` or `false` before this change is reverted.
