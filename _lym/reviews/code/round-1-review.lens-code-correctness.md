```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against concrete inputs.

**Cases run**
- `cmd/lym/main.go` `exemptOverAreaHub`:
  - A non-shortcut command such as `lym board list` → `IsExemptCommand` → false. Correct.
  - Shortcut `s` → Load → argv `[adopt --here --no-orch]`: Find gives `lym adopt`, not exempt. `[beam start]` is exempt → true. Correct.
  - `p` → `[tender pause]` → false → refused as before. Correct.
  - Load fails → false → refused. Correct, and consistent with Mount, which mounts nothing when the file does not parse.
  - Name not found → false. Correct.
- `argvExemptOverAreaHub`: `[reed attach]` → true; `[adopt …]`, whose Find args keep the flags → false. Correct.
- `shortcutRunsArgv`:
  - `underAreaHub` false (no area, or the process is inside one): every argv runs. Correct.
  - true: only exempt argvs run. Correct.
  - true together with "no argv exempt" cannot reach RunE: `checkAreaHub` already refused, so `argvs[last]` with `last == -1` is unreachable. Correct.
- `checkAreaHub`:
  - Exempt shortcut under an area hub → RootCheck passes → log dir set, `underAreaHub` true.
  - Non-exempt → RootCheck refuses and sets `underAreaHub`.
  - A cwd under an area root is refused whether or not the command is exempt.
  - Correct.
- PersistentPreRunE guard: an exempt shortcut skips `InstallHubGuard`; each inner root re-checks its own argv. Correct.
- `newShortcutCmd` argv filter:
  - Every argv kept → same as before.
  - `reed attach` left out → trailing words go to `beam start` (the new test row).
  - Global words are prepended after the filter, which is applied to the raw argv.
  - Correct.
- `areacli.RootCheck(canonical, exempt)`: off Linux → nil. Inside an area with exempt true → nil. Outside, under a hub, exempt false → refusal with the new way forward. Correct.
- `agentSocket`, with `SSH_AUTH_SOCK`:
  - unset or "" → `IsAbs` false → "".
  - Relative `agent.sock` → "".
  - Absolute but missing → Stat fails → "".
  - Absolute regular file → not a socket → "".
  - Absolute symlink to a socket → Stat follows it → the symlink path is kept; the Landlock rule opens through it to the socket inode, and the env carries the same path.
  - Correct.
- `gatherMachineFor` known hosts: file missing → "" → no rule. Correct.
- `hostGeometryOf` `MkdirAll(claude-accounts, 0700)`:
  - Absent → created.
  - A file stands there → error naming the path and the way forward.
  - A later failure leaves the dir behind, which is harmless.
  - Also runs from `describeArea` (`lym area show`) and from `RestrictionToMeasure`; see finding 1.
- `areaengine.Ruleset`:
  - Empty `KnownHostsFile` or `SSHAgentSocket` → `add` skips it.
  - Socket rule: `dir=false`, `AccessResolveUnix` → goes to `Outside.Connect` only.
  - Known hosts: `accessReadFile`, `dir=false` → Read.
  - `ClaudeAccountsDir`: writable, `dir=true` → Write.
  - Correct.
- `CheckWrites`: `ClaudeAccountsDir` is not in its grants list, so it is never checked against host inputs; this matches the doc's stated exception. Correct.
- `areaengine.Env`:
  - `roots.SSHAgentSocket` "" → no `SSH_AUTH_SOCK`; the host value is still dropped by `keepsInArea`.
  - Set → exactly one entry.
  - Correct.
- `supervise`: the env socket and the rule socket come from the same `geom`, which reads the supervisor's environment, inherited from the starting shell through `spawnSupervisor`. Consistent.

**Findings**

1. **LOW · consistency** · `internal/areacli/measure.go:31` (`RestrictionToMeasure` doc).
   The doc says it "creates the area's temp root and the lym temp root when absent, and writes nothing else".
   It now also creates `claude-accounts` in the per-user state directory, through `hostGeometryOf`'s new `MkdirAll` (`internal/areacli/geometry.go` hostGeometryOf, diff 004 lines 148–152).
   `lym area show` (`internal/areacli/show.go` `describeArea` → `hostGeometryOf`) gets the same side effect, though it is a read verb.
   Evidence: measure.go lines 30–58 and show.go lines 121–137, as read.

2. **NIT · design** · `cmd/lym/main.go` `exemptOverAreaHub` / `argvExemptOverAreaHub` (diff 002 lines 48–68, 85).
   Every shortcut invocation builds a full `newRoot()` per argv, and does it twice in PersistentPreRunE (once in `checkAreaHub`, once for the guard install). That holds even when no area hub is involved.
   This costs time and gives no wrong result.

Seen but not raised: inside the area, `XDG_STATE_HOME` is dropped (`keepsInArea`, env.go:140), so lym inside resolves `$HOME/.local/state/lym`, while the host grant follows `XDG_STATE_HOME`. This applies equally to the existing `HubDir` and supervisor-socket paths, so the diff does not introduce it.

Tool calls:
1. `standalonestate.UserStateDir`, `areacli` `userStateDir` uses and `env.go` `keepsInArea`: to check that the state dir resolves the same inside and outside the area, which the manifest did not cover.
2. `show.go` `describeArea` and `measure.go` `RestrictionToMeasure`: the bodies of the other `hostGeometryOf` callers, which the manifest only listed.

No throwaway repository was created.
