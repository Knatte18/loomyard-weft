# Remove the git shim, the strand broker and the host git behind them

All tenting is leaving LoomYard, and a new tenter is being designed in a repository of its own.
This change removes the ways a tented session had of getting work done on the host.
Nothing replaces them.
The removed code stays readable at the tag `before-tenting-removal`.

Set `tenting` to `off`, and end or restart every session started under `shim` or `true`, before installing this build.
A hub that goes on using `tenting: true` must also install the shipped policy as its `_tenter/grants.yaml` and approve it.
The installed one declares `git_shim_dir`, which `lym` no longer fills,
and tenter refuses a declared placeholder with no value, so sessions and code runs under it do not start.

## What goes

- `internal/gitshim`, `internal/gitshimcli` and `lym gitshim`.
- `internal/strandbroker`, the broker requests over creel's socket, `lym shuttle join`,
  and the tented branches of the commands that sent those requests.
- The host git that only the shim and the broker reached, in `internal/fabricengine`, `internal/fabriccore`,
  `internal/gitrepo` and `internal/gitexec`, and the session-start check that the host git policy is approved.
- The `shim` value of the `tenting` switch, on reed's status bar and in the hub view too.

No use of the broker was found outside a tent or the shim, so no part of it is kept.
Outside a tent, commands are meant to behave as before.
The rest of `internal/tenting` stays for later removal, as does tenting of the code that `lym` itself runs.

## What changes in behaviour

- A config that still holds `tenting: shim` loads and reads as `off`, without rewriting the file or warning.
  Those sessions lose the shim's rules on what their git may write.
- `tenting: true` still starts sessions inside tenter, but such a session can do much less.
  It cannot write the code store or the records store, and nothing on the host writes them for it,
  so it cannot commit its code or its records.
- Commands that reach reed's tmux server no longer go through the broker from inside a tent,
  and are no longer refused up front with a message naming the host shell.
  A tented session therefore cannot start a session (`lym shuttle run`, `lym webster run`, `lym loom start`)
  or end one (`lym reed remove`, `lym orch stop`).
- Some of those commands now act before they fail.
  `lym reed down`, `lym batten cancel`, a pair's teardown and `lym beam stop --all` belong in a host shell.
  Run inside a tent, reed's down ignores a failed kill and can delete the worktree's `reed.json`
  while the session keeps running, and report success.
  This is read from the code; no tent was started.
- `lym sandbox` inside a tent runs its row in the tent instead of on the host.
- The farm listener refuses every gate call from a tented process, including one for that process's own worktree.

## Check by hand

None of these was run.

- Sessions already running with the shim on `PATH`, under `shim` or `true`:
  their `git` script runs `lym gitshim`, which no longer exists, so every `git` call in them should fail.
  Turning the switch from `shim` to `off` restarts none of them,
  and a revival of a pane line stored under `shim` replays it with the shim still on `PATH`.
- In a tented session, try the commands that end a session (`internal/reedcli`, `internal/orchcli`,
  `internal/beamcli/hubstop.go`) and see what each does and leaves behind.
- A hub that keeps `tenting: true`: after installing and approving the shipped policy, confirm that a session starts.
- The board pull: confirm that no `HEAD` comparison made only for pulls run on the host remains
  in `internal/fabricengine`.
- `docs/design/gui/spec.md`: confirm that the tenting switch it describes offers no `shim` state.
- `pattern/PATTERN-lym-files.md`: confirm that its summary line and temp-root rule name only the exception that remains.
- `docs/overview.md`: confirm that each package in the tree has a line of its own.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
