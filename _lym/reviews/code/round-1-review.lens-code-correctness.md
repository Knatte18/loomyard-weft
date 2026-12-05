```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function, branch and error path the diff adds or changes.

**Per function, the case I ran, and the result**

- `areacli.runSession`
  - `Self` fails (unreadable `/proc`): returns 1 and the error, and no line runs. Correct, and fails closed.
  - Outside an area, line `exit 3`: runs `/bin/sh -c "exit 3"`, `exitCodeOf` gives 3. Correct.
  - Child killed by a signal: `ExitCode()` is -1, so the verb answers 1. Acceptable.
  - `cmd.Wait` fails without an `ExitError`: the error text says "wait for the attach client". Wrong (F4).
- `areacli.narrowSession`
  - `LYM_STRAND_NAME` empty: `Parse` fails, so it refuses with a way forward. Correct, fails closed.
  - Name with no slug: no narrowing. Correct.
  - Writer role (`lym:feat:darn`): narrows. Correct for that role.
  - Webster or fixer roles that start strands: they narrow, then fail when they start one. Wrong (F1).
- `areacli.sessionPlaces`
  - cwd in the code worktree: Worktree is the owner root, Records is the `-weft` sibling.
  - cwd in the records sibling: `ResolveWithin` gives the same owner root. Correct.
  - `.scratch` resolves into the records sibling (checked: `.scratch` points into `-weft/.lym/scratch`), so it is covered.
  - `dotgit.Read` fails: refuses, way forward named. Correct.
  - Farm directory absent: empty, so no rule. Correct as specified.
- `areaengine.NarrowsToPair`
  - The table's names all give the expected answer.
  - The exemption list leaves out the roles that start strands: webster (Merriam) and any agent whose card gate starts a fixer. Wrong (F1).
- `areaengine.SessionRuleset`
  - Exact-path drop of the hub-root rule; the duplicate common dir is removed; an empty FarmDir and an empty Worktree add no rule; LymDir outside the hub adds no rule.
  - No hub-root rule: refused. Correct.
  - All other area rules are kept, the AreaRoot write grant included. AreaRoot holds the hub's tmux socket directory. Wrong against its own contract (F2).
- `areaengine.SessionLaunchLine`
  - Empty line and `exit` are kept as they are.
  - A quoted line is quoted again safely in POSIX single quotes.
  - `lym` is found through PATH, which reed's launch script prepends. Correct.
- `shuttleengine.inAreaSession`
  - Inside: wraps both lines. Outside: unchanged. Correct.
  - `Self` fails: wraps "by doubt". The pane's `lym area session` then hits the same failing `Self` and starts nothing. The doc comment claims the provider still starts. Wrong claim (F3).
- Wrap order in `run.go`, `accountrelaunch.go`, `open.go` and `relaunch.go`: `inAreaSession` is applied before `withSessionEnd` / `endSessionLine`. An `exit` resume line stays bare, so `endSessionLine` still drops it. Correct.
- `restrict_linux.Narrow` and `restrictLandlock`
  - Order: close descriptors, `no_new_privs`, create the ruleset, add rules, `restrict_self` with TSYNC.
  - A rule whose path cannot be opened returns an error naming the path, and no domain is applied. Correct.
  - `Restrict` keeps its old order with `installFilter` after. Correct.
- `restrict_other.Narrow`: returns `ErrUnsupported`. Correct.
- `areaengine.HubRulesFromInside` and `callFromInside`
  - Dial fails: error returned.
  - Old supervisor without the rules verb: its refusal names the restart. Correct.
  - Empty Rules: `SessionRuleset` refuses with the restart way forward. Correct.
- `hostexits.askFromInside`: behaviour unchanged. Correct.
- Supervisor `VerbRules`: answers `cfg.Rules` and changes no state. Correct.

**Findings**

1. **F1 — BLOCKING, design** — `internal/areaengine/session.go:337` (`hubWideRoles`).
   A narrowed task session that starts a strand fails, because starting a strand needs the hub's tmux socket, which a narrowed session is never granted.
   - Webster's Merriam session (`MerriamStrandRole = "webster"`, `internal/websterengine/roles.go:34`) runs `lym webster fix-verify`. That calls `websterengine.FixVerifySpawnOrAttach` (`internal/webstercli/fixverify.go:166`), which starts a verify-fixer strand.
   - Any task agent's red `lym gate test --gate card` builds `newStrandRig` and starts a cold fixer through reed (`internal/gatecli/cardfixer.go:160-210`).
   - Neither role is exempt, so inside an area the verify fix and the card-gate fixer break.
2. **F2 — MEDIUM, design** — `internal/areaengine/session.go:394-400`.
   `SessionRuleset` keeps the area's AreaRoot rule, which grants every right but connect (`ruleset.go:123-125`). The hub's tmux socket directory is `AreaRoot/<tmux dir>` (`attach_linux.go:91`).
   - A narrowed session can therefore remove or replace the hub's tmux socket file, and read every other session's files under the area temp root.
   - This contradicts the doc comment's "grants nothing on the hub's tmux socket" (`session.go:388`) and the PATTERN text "never granted the hub's tmux socket".
3. **F3 — LOW, consistency** — `internal/shuttleengine/areasession.go:31-33`.
   The comment says a line wrapped by doubt still starts its provider outside an area. But `runSession` makes the same `HostProc().Self()` call and returns an error before running the line (`internal/areacli/session.go:112-115`). When `/proc` cannot be read, no session starts.
4. **F4 — LOW, design** — `internal/areacli/session.go:129`.
   `runSession` reuses `exitCodeOf`, whose non-exit wait error reads "area: wait for the attach client" (`internal/areacli/attach.go:220`). A failed wait on the session's provider is reported as the attach client's.
5. **F5 — MEDIUM, design** — `internal/areacli/session.go:161`.
   After `Narrow`, any `lym creel` call from the session, the provider's hooks included, spawns the creel daemon on demand when none runs (`internal/creelcli/cli.go:223`, `internal/creelcli/goclient.go:94`).
   - That daemon inherits the narrowed domain. It then serves the whole hub's mail without the tmux socket and without signal scope beyond the pair, so delivery to other panes fails until the daemon restarts.
   - The change description names this consequence but leaves it unhandled.

No throwaway repository created.

Tool calls:
1. grep of the `FixVerifySpawnOrAttach` caller, the creel daemon spawn sites, the scratch-link code, plus `readlink` of `.scratch`. The manifest named neither the webster fix-verify caller, the creel client's on-demand spawn sites, nor where `.scratch` resolves.
