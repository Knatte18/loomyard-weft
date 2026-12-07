# Give a Claude session in a closed area its own state home

Inside a closed area, Claude Code cannot create its state directory under the home directory.
Claude finds that directory through `XDG_STATE_HOME`, which lym also reads for its own per-user state,
such as the hub registry and the Claude account records.
This change moves Claude's state home without moving lym's.

- An agent session's Claude launch inside an area sets `XDG_STATE_HOME` to `claude-state` in the hub's area directory.
- The area's environment carries a new variable, `LYM_STATE_HOME`, holding the host's state base.
  On every platform but Windows, lym reads an absolute `LYM_STATE_HOME` ahead of `XDG_STATE_HOME`.
- The default area grants gain `claude-state-home`, write access on `{area}/claude-state`.
- `lym area start` creates the directory of every write grant inside the area directory before it resolves the grants.
  It sets each such directory to mode 0700, existing ones included.
  This also applies to write grants a hub adds there.

## Design decisions

- The state home is set on the `claude` command alone, not exported into the pane's shell.
  Processes that Claude starts still inherit it, which is why lym needs its own variable.
- The launch sets it only when the area's environment has an absolute `LYM_STATE_HOME`.
  An area still running from before this change has none, so its sessions keep the old behaviour until it restarts.
  Without this condition, lym calls from those sessions would read and write a second, empty state.
- The supervisor sets the area's `LYM_STATE_HOME` to the base it resolves from its own environment,
  where an absolute `LYM_STATE_HOME` on the host comes first.
  A grant that keeps the variable cannot override that value or add a second entry.
- The test kit clears `LYM_STATE_HOME`, so a test's own `XDG_STATE_HOME` still decides when the suite runs inside an area.

## To check

- The open-session launch must not leave `XDG_STATE_HOME` in the pane's shell after Claude exits
  (`OpenLaunch` in `internal/shuttleengine/claudeengine/command.go`).
  `TestOpenLaunch` has an in-area case for the command lines; check it in a real pane.
- The supervisor's wiring of `LYM_STATE_HOME` (`supervise` in `internal/areacli/inside.go`) is asserted only in `TestArea`.
  That test skips on a kernel without a recent enough Landlock, without `tmux` on `PATH`,
  and in part without a reachable user bus, so check that the assertion runs where you test.
- The test kit's clearing of `LYM_STATE_HOME` (`internal/testkit/tmuxkit/tmuxkit.go`) is what keeps a suite run
  inside an area off the host's lym state; `TestSetEnv` asserts it.
- No test covers the 0700 mode on write grant directories (`mkdirPrivateBeneath` in `internal/areacli`).
- Start a real area and confirm that Claude Code writes its state under `claude-state`.
- The operator login launch (`internal/shuttleengine/claudeengine/accountregistry.go`) sets no state home
  inside an area; this change leaves it as it was.

## Merge danger

**Door:** two-way
**Blast radius:** area
