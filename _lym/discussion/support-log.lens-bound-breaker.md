```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guard and claim about existing code in the decision record.

**Findings**

1. **MEDIUM, D8 (and D7):** the switch can be on while the session runs unconfined, so judging tentedness by the switch breaks D8's guarantee.
   - Counterexample: worktree B has `shuttle.tenting` on, but tenter is missing from PATH when B's agent launches. The launch then "logs a warning and starts the session unconfined" (`launchWithTenter`, per the subagent's read of `internal/shuttleengine/tenter.go`).
   - D8 treats B as tented and delivers a tented strand's instructions to it. B's unconfined agent has the open network.
   - The 523033968 restart fires on a switch change, not on tenter appearing, so B stays unconfined.
   - Fix: judge the receiver by the launch's recorded tented mark (`Launch.Tented`), or refuse delivery whenever the receiver's last launch was not tented.

2. **MEDIUM, D8 purpose:** creel is not the only instruction channel to an unconfined agent.
   - Bolt is granted read/write in a tent (the `lym-agent` policy's `bolt` grant), so a tented agent can write a board note or Bolt file.
   - An untented strand of the same hub reads the board and acts on it.
   - D8 states its bound only for creel. The record should say which shared writable channels remain (board, Bolt scratch, pushed refs), or narrow the stated purpose.

3. **MEDIUM, D1 rationale claim ("a whole source tree, many megabytes, exceeds a day's budget"):** the budget slows a leak but does not prevent it.
   - Measured: `tar czf - internal cmd docs pattern | wc -c` gives 24,899,695 bytes.
   - With `daily_bytes` at 16 MiB, that whole set leaks in two days, and the Go source alone is a fraction of it.
   - The record should state the budget as a rate, with D6's alert as the stop, not as a bound on bulk.

4. **MEDIUM, D6 (events file shared across hubs):** D1 puts the events file at a fixed place under `~/.local/state/tenter/` and only says "one daily key per hub".
   - Two hubs on the machine that copy the starting section share one events file.
   - Each prime dobby then sends the other hub's `budget` events to its own orch and Slack.
   - Fix: D1 says the events path is per hub (the operator fills in the hub's name), and states the same for the daily key.

5. **MEDIUM, D6 ("so the alerts stay few"):** under `enforce`, tenter writes "one budget event for every name past" `new_hosts` (tenter overview, `server_test` row).
   - A session probing many hosts therefore makes events without bound.
   - D6's coalescing caps it at one line per 10-second read, which is still up to 8,640 lines a day to the orch and Slack.
   - Add a cap per budget and day, or a cooldown.

6. **LOW, D6 retry:** "the offset advances only after both sends succeed" duplicates lines.
   - If the orch line succeeds and the Slack send fails, the next read sends the orch line again.

7. **MEDIUM, D4 (area token files):** the area token path is installed by the area supervisor through `githubclient.InstallAreaToken`, and the files live in `~/.config/lym` (`area-token-lym-…`).
   - Moving them breaks a closed area whose `areaengine` grants and supervisor name the old path, and D4 does not say `areaengine` follows the move.
   - Either keep area token files out of the move or name the `areaengine` change.

8. **MEDIUM, D1 with areas (`GIT_CONFIG_COUNT` collision):** `internal/areaengine/env.go` sets `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_n` and `GIT_CONFIG_VALUE_n` for the area's credential helper.
   - D1's `env.set` sets `GIT_CONFIG_COUNT` and index 0 too.
   - Inside a tented session of an area hub, `env.set` wins, so the area's helper key is overwritten or dropped.
   - The constraint "the policy's environment config and lym's pins do not collide" covers gitexec's `-c` flags only. It misses the area's env list.

9. **MEDIUM, D4 bound ("no lym program writes one inside the directory a tent could read"):** this breaks in two ways.
   - An older lym binary on the same machine (another hub's install, or before deploy) still writes `credentials.json` to `~/.config/lym`. That is mid-session, after the launch check passed.
   - `docs/slack-app.md`, per the PATTERN Slack boundary text, tells the operator to place `slack.json` beside the token cache, so new installs recreate it at the old place.
   - The launch check fails closed only at the next launch.

10. **MEDIUM, D4 coverage vs. D1's setup steps:**
    - D1 tells the operator to add a host-side credential helper for HTTPS origins. If they pick `store`, the token lands in `~/.git-credentials`.
    - D4 checks only lym's files and gh's `hosts.yml`, so the helper's own store is unchecked.
    - Name the helper (`gh auth setup-git`, which `hosts.yml` covers), or extend the check.

11. **MEDIUM, D2 entry points:**
    - The closed-area body says `lym claude run` and `login` also run inside tenter.
    - D2 lists session launch, relaunch, restart and code runs only.
    - `login` against an account with no `.credentials.json` hits the `missing: refuse` read-only mount the starting section implies. It also cannot write the token.
    - D2 should name these two verbs and how they fill `account_dir`, or exclude login from tenting.

12. **LOW, D2 ("`CLAUDE_CONFIG_DIR` lym set in the process that starts it"):**
    - The process environment cannot tell a lym-set value from one inherited from the operator's shell.
    - A driver started from a shell with `CLAUDE_CONFIG_DIR` set names that account.
    - This is harmless but makes the claim inexact.

13. **LOW, D7 bound ("a tented orch sends Slack at most the key's bytes a day"):**
    - A tented orch can post across hubs to another tented hub's orch (allowed by D8), which posts to Slack under its own budget.
    - The real bound is the key times the hubs on the machine.

14. **LOW, D7 (uncounted lym program posts), unverified:**
    - Knock-off and stale-mail lines (`slackengine` `reportStale`) are lym's own posts and go uncounted.
    - If they quote agent-written halt text or mail bodies, agent text reaches Slack outside the budget.
    - The record should say whether they do.

15. **LOW, D5 bound ("no `GH_TOKEN` kept (D1)"):** D1 is a doc the operator copies.
    - A policy keeping `GH_TOKEN` defeats the bound, and D4's check covers files, not the environment.

**Held**

- D3: re-set inside tenter by name; reed scrubs `CLAUDE_CODE_*`.
- D2's nested gate starts cannot widen grants.
- D9: the `github-api` route has no issues `POST`; untrusted CONNECT is budgeted and holds no token.
- The pusher URL guard on session launches.
- The constraint that `authorization_tokens` is read per request.
- `NO_PROXY` loopback.
- The `web_search` claim: the query goes to the search provider, not a host the program picks.
- The `v0.2.0` tag claim.

**Tool calls**

- Read `internal/areaengine/env.go` and `internal/githubclient/areatoken.go`: my context lacked the area's `GIT_CONFIG_*` use and the area token's path source.
- Ran `tar | gzip | wc -c` on the source dirs and grepped for the stale notice: my context lacked a size figure to test D1's bulk claim and the stale-notice content.
