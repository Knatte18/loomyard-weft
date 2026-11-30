```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case.

**Decisions walked**
- D1, with `lym area start` on an ABI 9 kernel: one domain plus the filter, and no supervisor in the connect path. Purpose met.
- D2, with `lym area init` and then `lym area start` on a hub whose Bolt has a shortname. The refusal set gets the inputs it needs. Purpose met.
- D3, with start, then `boot` from a cold worktree, then a dead supervisor, then `stop`:
  - The record and socket exist before the launcher builds the ruleset.
  - Orphans reparent to the subreaper.
  - A pane in the supervisor's scope tests as inside; the relay, Konsole and `place-window` test as outside.
  - Purpose met.
- D4, with a pane calling `clone3` with `CLONE_INTO_CGROUP`: `ENOSYS`, and glibc falls back to `clone`. Purpose met.
- D5, with a pane connecting to another hub's daemon that starts later. It works through the creel-root directory grant, and the daily time refresh keeps the hub's own directory inode. Purpose met.
- D6, with a host `lym reed attach` followed by `detach-client -E`:
  - The client child is moved to the attach scope before it restricts itself, so `attach-scope` sees no filter.
  - The command runs restricted, and the supervisor ends the scope before the attach returns.
  - Purpose met.
- D7, with `lym board list` run from a host shell in `<hub>/wt`. The cwd ancestor walk refuses it before any hub read. The exempt relay and attach read nothing from the hub. Purpose met.
- D8, with a post from area hub A to non-area hub B, and B confirming back:
  - A's daemon takes its socket path from the registry.
  - B judges A's daemon as inside and serves only `deliver` and `confirm`.
  - B dials A's socket from the registry.
  - The relay is a host process with no pane, so its `SLACK` program claim still passes (`internal/creelengine/doc.go:43-48,388-393`).
  - Purpose met.
- D9, two cases:
  - A pane cap made through `cap-memory`: met.
  - An agent's `lym gate test` in a pane: **not met**, see F1.
- D10, with a Claude session under the default account: the config directory moves to `<hub>/.lym/area/`. Purpose met as stated. The study ran only `claude --version` under the ruleset (`landlock-area-2026-11-23.md:70,86,89`); the tier3 criteria cover the rest.
- D11, with an HTTPS push by dobby's background pusher rather than an agent launch line: **not met as written**, see F2.
- D12, with `EnsureRelay` called from a pane: the relay is the supervisor's child and is found by its program claim. Purpose met.
- D13, two cases:
  - `window`: met.
  - `deploy` right after a local landing: met, with a gap, see F3.
  - `hibernate`: the request is hub-scoped as today (`internal/hibernateengine/doc.go:5`). Met.
- D14, D15, D16: no mechanism to walk.

**Findings**

F1 — MEDIUM, class `design`, location D9 (`_lym/discussion/decision-record.md:323-338`).
D9 sends only `proc.CapProcessMemory` and `proc.RunMemoryCapped` through `cap-memory`. A gate run in an area keeps neither its tier memory cap over the whole tree nor its low-CPU-weight scope, and the record does not say so.
- A gate run goes `gaterun.RunTiedChild` → `proc.RunScopedVia` (`internal/gaterun/child.go:93`, `internal/gaterun/command.go:107`, `internal/gatecli/build.go:55`), with the tier's `MemoryLimit` (`internal/gatecli/tierrun.go:641`).
- Inside the area, `probeMemoryScope` runs `systemd-run`. D3 strips `DBUS_SESSION_BUS_ADDRESS` but leaves `XDG_RUNTIME_DIR` (`internal/proc/memorycap_linux.go:61`). The connect to the bus is refused, so `starter` is `""` (`:111-138`).
- With a limit above 0, `runMemoryCapped` then falls back to a per-process `RLIMIT_DATA` (`:256-258`). A limit of 0, as the gate's build uses, starts in place with no scope (`:176-177`). `MemoryCapCoversTree` turns false.
- No acceptance criterion covers a gate run in an area.

F2 — MEDIUM, class `consistency`, locations D11 (`decision-record.md:360`) against D3 (`decision-record.md:100-102`).
D11 sets git's credential helper through `GIT_CONFIG_COUNT` in "the area's launch environment". D3's `boot` builds the one environment every in-area process inherits, and its list of removals and settings has no `GIT_CONFIG_*`.
- Git that no agent launch line starts, such as dobby's or batten's background pusher, then reads the host's `~/.gitconfig` helpers, whose credential stores are denied. Its HTTPS push fails.
- The criterion D11 at `:586` tests only one pushing process.
- Fix: D3's server environment carries D11's entries.

F3 — LOW, class `design`, location D13 `deploy` (`decision-record.md:413-417`).
The Land row records the pending deploy at a local landing, while commits reach origin through the background pusher. `lym area deploy` fetches `deploy_branch` from GitHub and refuses a commit that is not on it.
- Run before the push lands, it refuses with no way forward that names waiting for the push. The record names none.
- Evidence: `internal/battenshed/land.go:250-300`, and the pusher in the `PATTERN-run-fsm` and `PATTERN-pair-remote` overview lines.

**Tool calls**
1. Grepped creelengine's sender identity, the hibernate code, the relay's board reads and githubclient's `gh` use. The manifest held none of these.
2. Read `internal/creelengine/doc.go:40-72,380-396`, to check how the relay's `SLACK` claim is identified.
3. Grepped where reed's scrub is built and read `hubgeom/slackgeom.go`, to check whether the supervisor's server environment reads hub config.
4. Grepped `RunTiedChild` and `MemoryCapCoversTree` callers and the gate's `MemoryLimit`, to confirm the gate's cap path from F1.
5. Grepped `landlock-area-2026-11-23.md` for what was measured of Claude Code under the ruleset, to ground the D10 walk.
6. Grepped production code for `GIT_CONFIG_COUNT`, to check whether lym's git runner overrides D11's variables. It does not.
