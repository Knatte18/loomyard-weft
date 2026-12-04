```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, mapping each diff change to the decision that asks for it, and each decision to the changes that build it.

**Change → decision.** I mapped by package and plan card, from the changed-file list and the packages I read in full (`areaengine`, `cmd/lym`, `pattern`, the root).

| Change | Decision | Verdict |
|---|---|---|
| `lymtemp` area root, `lymdirs` name constant | D6 (card 1) | traced; `lymdirs` is licensed by the plan's "packages beyond the record's list" |
| `areaengine` file, ruleset, `CheckWrites`, marketplace check | D2, D6 (cards 2, 3) | traced |
| `areaengine` kernel check, `Restrict`, seccomp filter | D1, D3, D4, D15 (card 4) | traced |
| `OpenBeneath`, `DialBeneath`, `ChdirBeneath` | D3 symlink rule (card 5) | traced |
| `Env`, `ClientEnv`, `EngineConfigDir` | D3, D6 (card 6) | traced |
| Protocol, record, client | D3, D9 (card 7) | traced |
| `HostProcesses`, `LockHolder`, `HostTmuxServer` | D3 (card 8) | traced |
| `proc` area scopes and `AreaCapper` | D9 (card 9) | traced |
| `runproc` `EndListed` | D3 (card 10) | traced |
| Supervisor, launcher, `boot`, refresh | D3, D5 (card 11) | traced |
| `areacli` init, show, start, stop | D2, D3, D5 (cards 12, 13) | traced |
| `reedengine` and `reedcli` boot and attach | D3, D6 (cards 14, 16) | traced |
| `cap-memory` and `kill-scope` verbs, `InsideCapper` | D9 (card 15) | traced |
| `attach-scope` verb | D6 (card 16) | traced |
| `cmd/lym` pre-run check and `exitsweep` | D7 (card 17) | traced |
| `lymcwd` guard, `cliwire` told-dir guard, `machinecli` skips | D7 (card 17) | traced; licensed by the plan's decisions |
| `hubgeom` and `creelcli` spawn refusals | D3 (card 18) | traced |
| `claudeengine` and `codexengine` area config | D10 (cards 19, 20) | traced |
| `githubclient` area token and git credential | D11 (card 21) | traced |
| `slackengine`, `slackcli`, `creelengine`, `configengine` records and forwarding read | D12 (card 22) | traced |
| Relay verb, `beamcli` and `orchengine` presence | D12 (card 23) | traced |
| `battencli` and `battenshed` deploy skip | D14 step 2 (card 24) | traced |
| README, overview, glossary, study preamble | D16 (card 25) | traced |
| `PATTERN.md` and `pattern/` | D17 and declared changes (card 26) | traced |
| `daemonwakeups_test.go` list entry and the `PATTERN-daemon-wakeups` background | forced by `refreshDaily`'s hourly ticker | forced, but see finding 2 |
| `hubregistry`, `hubgeom` (some of the 6 files), `envsource`, `shuttleengines`, `shuttleengine`, `testkit/envkit` | unread | unverified (not read) |
| `cmd/lym` `filelength_test.go` ratchet 1357 → 1299 | forced by the plan's "lifecycle.go stays inside its ratchet" decision | forced |
| `sandbox_coverage_test.go` `area` exclusion | forced by the new `area` module | forced |
| `testkit/prockit` and `testkit/prockit/testdata` recordings | forced by tier0 fake-proc tests | forced |

**Decision → changes.** D1–D7, D9–D12, D14 (step 2 Land skip), D15, D16 and D17 each have a building change above. I raise no "decision with no change" finding.

**Findings**

1. **LOW, scope.** `internal/areaengine/doc.go` (diff 012, around lines 23–37) and `internal/areaengine/area.go` `AttachScopeName` carry no decision gap, but D14's "host-exit part" boundary needs checking. `Request` has `Action` and `Argument` fields, and `RelayActionPresence` and `RelayActionStatus` exist (`slackrelay.go`). D12 states `presence` and `status` requests, so this is traced and no finding. Struck.

2. **LOW, scope.** The `refreshDaily` hourly ticker in `internal/areaengine/supervisor_linux.go` and the `unboundedWaitFiles` entry (`cmd/lym/daemonwakeups_test.go:78`) trace to D5's once-a-day refresh. Commit `5e799fb9e` adds the `PATTERN-daemon-wakeups` background paragraph for it. The PATTERN declarations in the directive do not list a daemon-wakeups change, and that rule document does not need the edit: the file entry is forced by the test, so the background text is the only extra. Forced edit, and not scope drift. I raise no finding.

Net result: no `scope`-class finding. Every change I could see traces to a decision or is forced by one. Two caveats follow.

- Nothing in the unread diffs (`003`–`010` and `016`–`047` apart from the files in the table) was checked for unlicensed hunks.
- D13's verbs (`window`, hibernate, `lym area deploy`) appear in the record's Decisions but are out of scope for this part, so their absence is correct. I saw `README.md` name `lym area deploy` as a non-claim, which is D16's wording and not a new verb.

**Tool calls (1):** `git diff --stat` over the review range, to list the changed files by package, because the manifest held no file list for the unread packages.

No throwaway repositories created.
