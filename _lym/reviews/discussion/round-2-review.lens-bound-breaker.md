```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the record's bounds, guarantees and claims about existing code.

**Claims attacked**
1. D4: the old machine-file shape is "refused by the claude engine's own load check". **Broken.** It contradicts the added entry "Old account keys read as absent with a warning", and the refusal comes earlier, from `configengine`, not from the claude engine.
2. D4: `--unset` runs on a refused file, because `Unset` rewrites the file with no load. **Held.** `configcli.unsetKeys` calls `configengine.Unset` directly.
3. D4: `Unset` refuses a key the file lacks and writes nothing. **Held** (`set.go:124`, `set.go:140-143`).
4. D4: the machine layer is per hub. **Held** (`&lt;BoltDir&gt;/.lym/config/&lt;module&gt;.machine.yaml`, per `PATTERN-config-layers`).
5. D5: an older build refuses the new `claude.accounts` shape. **Held** (`layers.go:363-369`).
6. D5 and D6 against the added entry "Accounts are registered per hub" (a number the hub has not registered never runs). **Broken.** A row whose account is later dropped from `claude.accounts` keeps launching under it.
7. D9: "The run's deadline does not end it during the wait." **Broken.** Shed's tackler has its own deadline and stops the strand.
8. D9: the seven-day cap, and a stop or pause ending the wait. **Held** inside `shuttleengine`. The restart path is noted in F4.
9. D7: an old `account.json` that names neither `default` nor a number reads as no recorded account. **Broken** for old names that are digits.
10. D1 and D10: the `LYM_STRAND_NAME` bound and the registration check behind it. **Held.** D5 backstops a write from another machine.
11. D5: teardown drops the row, and a new worktree overwrites a stale row. **Held.**
12. D8: the earliest-block-end rule applies to every pick but the switch. **Held.**

**Findings**

- **F1. BLOCKING, design. Location: `_lym/discussion/decision-record.md:199-204`.**
  D9's promise that the run's deadline does not end the wait fails one hop past `shuttleengine`.
  - Evidence: `internal/sheddriver/tackler.go:167-168`, `249`, `290-311`. Shed's tackler sets its own deadline at `now.Add(settings.Timeout)` and, once that deadline passes, calls `StopStrand` with `CauseTimeout` ("the tackler ran past its deadline"). The deadline is extended only by hub pause time (`extendDeadlineByPausedTime`), never by a usage-limit wait. D9 says a stop ends the wait.
  - Counterexample: a tackler producer on a fixed account hits a limit that resets in 5h while its row timeout is shorter. Sheddriver stops the strand at its deadline, so the run ends as a timeout and is handed back instead of waiting for the reset.
  - Fix: D9 states that the tackler's deadline is extended by the usage-limit wait, as it is for pause time. Add a criterion in sheddriver.

- **F2. BLOCKING, design. Location: `_lym/discussion/decision-record.md:113`, with D5 at `:122-131` and D6 at `:151`.**
  The registration check runs only when a value is resolved, never on an existing row's account. Nothing stops a launch under a number the hub has since unregistered, which breaks the added entry "Accounts are registered per hub".
  - D4 even plans for this case: the transcript search covers "a row whose number was later dropped from the list".
  - Task worktrees: a launch with a row present resolves nothing, since the fill runs only with no row (D5) and only a launch writes rows (D7).
  - Prime and beams: D6 keeps an `auto` row's current account without re-checking that it is registered.
  - Counterexample: a hub registers 1 and 2. A task row, or the prime's `auto` row, holds 2. The operator removes 2 from the hub's `claude.accounts` so the hub has no way to reach account 2, which is exactly the operator's stated case. Every later launch of that worktree still exports `~/.claude-account2`.
  - Fix: every launch refuses a row whose account the hub no longer lists, naming D10's `set` and `lym config claude --layer machine`. D6 re-picks an `auto` row whose account is unlisted. Add a criterion.

- **F3. BLOCKING, consistency. Location: `_lym/discussion/decision-record.md:109-112`; also Constraints `:291`, Open risks `:308-309`, the D4 criterion `:320`, and support-log Q11.**
  D4 still refuses an old machine file. That contradicts the added entry "Old account keys read as absent with a warning", and the fold the entry calls for cannot be made as D4 describes it.
  - Evidence: `configengine.readLayers` runs `ValidateMachine` on the machine file before any claude-engine code sees it (`internal/configengine/layers.go:511-517`).
    - An old list under the new map template is refused as "the template holds a different shape" (`layers.go:367-369`).
    - `account_pins`, once dropped from the template, is refused as "not in the template" (`layers.go:363-365`).
    - Only `RetiredKeys` with `CategoryMachine` admit a key unchecked (`layers.go:357-362`). `accounts` cannot be retired while its own path stays live, because `retiredCovering` would then exempt the new map shape too (`layers.go:211-223`).
  - Fix:
    - State the mechanism by which the claude engine reads the old keys as absent and warns. For example, retire `account_pins` as `CategoryMachine`, give the new map a new key name, and retire the old `accounts`; or teach `ValidateMachine` a per-key old-shape exemption.
    - Drop D4's refusal, the Constraints bullet's "refused" and the Open risks line.
    - Rewrite the D4 criterion to pin the warning and a working launch.
    - Mark Q11 resolved.

- **F4. LOW, design. Location: `_lym/discussion/decision-record.md:168-169`.**
  Old account names that are digits break D7's rule for old `account.json` names.
  - Evidence: old names match `^[a-z0-9-]+$` (`internal/shuttleengine/claudeengine/accountconfig.go:32`).
  - Counterexample: an old config names an account `2` whose `config_dir` is `~/.claude-work`. Its `account.json` and usage records under `2` read as the new account 2, whose directory is `~/.claude-account2` and may be a different login. D9 then blocks the wrong login and an `auto` switch excludes the wrong one, and D8 weighs stale readings until they expire.
  - Fix: D7 reads an old `account.json` as a number only when its `config_dir` is that number's directory; otherwise it reads as none. Usage records are rekeyed the same way, or dropped.

- **F5. LOW, design. Location: `_lym/discussion/decision-record.md:205-207`.**
  D9 says nothing about the wait's restart path, so its seven-day cap is not bounded across a waiter restart.
  - Evidence: `internal/shuttleengine/accountrelaunch.go:58-116`. A dead waiter's run is picked up as an attach and the held turn end is read again.
  - Counterexample: if the cap is measured from when the limit was read, each re-read after a restart starts a new seven days. The record also never says that a re-attached waiter neither counts nor re-sends the held turn.
  - Fix: anchor the cap to the limit turn end's own timestamp. State that a re-attached run resumes the wait. Add a criterion.

**Tool calls**
1. Grepped `configcli` for its unset path, to check whether the CLI loads or validates before `configengine.Unset`. The manifest held only `Unset` itself.
2. Grepped `sheddriver` and `shed` for deadlines, and `shuttleengine` for `usageLimited`, to find what ends a run besides shuttle's own deadline. That is one hop past the D9 sites in the manifest.
