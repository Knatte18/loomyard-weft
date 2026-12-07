# Give an area Claude session its own state home, leaving lym's state put

Inside a closed area Claude Code cannot create `~/.local/state/claude`, since no grant covers the home directory.
Claude Code finds that directory through `XDG_STATE_HOME`,
but lym resolves its own per-user state (the hub registry, the Claude account records, the area state directory) from the same variable.
Setting it on a Claude session alone would have moved lym's state for every lym call the session's tools run.

## What changes

- **lym's state base.** `standalonestate` now reads an absolute `LYM_STATE_HOME` ahead of `XDG_STATE_HOME`
  as the base of lym's per-user state directory, on every platform but Windows.
  A relative value is ignored, as a relative `XDG_STATE_HOME` already is.
  `UserStateHome` answers that base.
- **The area's environment.** The supervisor sets `LYM_STATE_HOME` in the area to the host's state base,
  and drops any host value of it, as it does for `LYM_AREA_DIR`.
  lym inside therefore reads the same state directory the host does, whatever `XDG_STATE_HOME` a process sets.
- **The Claude launch.** Inside an area, a Claude launch exports `XDG_STATE_HOME` as the area directory's `claude-state`,
  beside `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR`. Outside an area the launch line is unchanged.
- **The grant list.** The default `area.grants` gains `claude-state-home`: write on `{area}/claude-state`.
  It is an ordinary grant-list entry, so a confinement layer that takes the list as it is grants the same.
- **Area start.** `lym area start` creates the directory of every write grant that lies in the hub's area directory
  before it resolves the grants, following no symbolic link under the hub.
  A path that does not exist gets no rule, so without this a write grant in `{area}` would take effect only from the second start.
  A narrowed task session keeps the grant-list rules but not the hub-wide write on the hub root,
  so this grant is what lets its Claude session write its state.
- **Tests' isolation.** The shared tmux test kit clears `LYM_STATE_HOME`, so a test that points `XDG_STATE_HOME`
  at a temp directory still decides where lym's state goes when the suite runs inside an area.

## Design decisions

- `LYM_STATE_HOME` is a base, like `XDG_STATE_HOME`, rather than the `lym` directory itself,
  so it slots into the one existing resolution and every caller of `UserStateDir` and `Derive` follows it.
- Creating the directory is generic over write grants in `{area}` rather than a Claude-specific step in the area code,
  which keeps engines out of the area's start.
- The test kit names the variable with its own constant: `standalonestate`'s tests run through the kit,
  so the kit importing that package would be an import cycle.
- The pattern character of a path grant moved from the area CLI to `areaengine.GrantPathPattern`,
  since the new `AreaWriteDirs` needs it too.

## Merge danger

**Door:** two-way
**Blast radius:** area
