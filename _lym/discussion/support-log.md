# Support log — area-network-policy

## Interview

The session ran autonomously, with no advisors: every question below was settled by an auto-pick, recorded in the question ledger.

### Turn 1 — the board and the landed work

- The entry is a `motif` task in `closed-area`.
  No `Decision for area-network-policy:` note exists.
- Touching entries: `tenter-placeholders-state-probe` (fills `account_dir` among other placeholders),
  `tented-token-expiry-restart` (token renewal), `tmux-verbs-outside-tent` (creel's daemon as strand broker),
  `area-trial-lyt` (waits on this task), `deploy-needs-operator-approval`, `tenter-config-di-followup-9cd3e7`.
- tenter's board holds no `netconfine` entry; the proxy, budgets, routes and token pinning are all in tenter `v0.2.0`,
  which lym already requires, so the entry's wait is met.

### Turn 2 — exploration by four subagents

- tenter: the grants file's `env`, `network.proxy` and trusted route shapes, routing by path segment,
  the events file's kinds, tenter's `claude-code` template and its `lym-agent` test policy, nested starts.
- lym's launch: placeholders filled only when declared; the code-run path uses the same `tenting.ForAgent`;
  no lym code sets `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or `ANTHROPIC_BASE_URL`;
  the prime dobby's tenter policy watch is the precedent for a dobby watching a tenter file.
- Outside channels: the Slack relay forwards orch posts word for word, 8 KiB each, uncounted;
  creel posts cross hubs and machines, 8 KiB each, uncounted, trust only stamping;
  `lym selfreport` posts up to 64 KiB to `Knatte18/loomyard` from the calling process;
  the pusher pushes to the URL repository config names.
- Docs and dobby: no starting `_tenter/` policy ships; the dobby posts to the orch through its notice seam
  and to Slack through `KnockOffDeps.Slack` under the slack button.

### Turn 3 — reads in this session

- tenter's `lym-agent` test policy: lym's per-user config directory is granted for reading,
  the git common dir's `config` is read-only, and `.credentials.json` is a read-only mount.
- `internal/githubclient/cache.go`: the GitHub token cache and `slack.json` live in lym's per-user config directory,
  beside `machine.json` and heddle's files; the machine's directory also holds area token files.
  So a policy that grants that directory hands every tent lym's GitHub and Slack tokens: D4.
- tenter's `FillPlaceholders`: a declared placeholder with no value and no default refuses the start,
  so code runs must fill `account_dir` too: D2.
- tenter sets `NO_PROXY` to the loopback names; lym's gitexec passes its pins as `-c` flags,
  so `GIT_CONFIG_COUNT` from the policy reaches git: D1's `insteadOf`.
- `guardedPaths` in `internal/shuttleengine/tenter.go` already guards each checkout's git config, so the pusher's URL is safe.
- `pattern.MaxEntryTextChars` is 280; both PATTERN lines fit.

### Turn 4 — design picks

Each pick is in the question ledger.

### Turn 5 — lens review

Six forks reported; their reports are the `support-log.lens-*.md` files. Duplicates across lenses are merged.

- leanness 1 (Goal repeats Scope): fixed, Goal states the outcome.
- leanness 2 (token-renewal constraint): fixed, cut.
- leanness 3 (pusher URL constraint): rejected, it is the one-line invariant the design rests on.
- leanness 4 (PATTERN constraints restating decisions): fixed, kept only lym-files, config-key-names, config-layers.
- leanness 5 (auto-mode assumptions restating): fixed, one pointer to the ledger.
- leanness 6 (setup steps mixed with facts): fixed, split under "The doc also states".
- leanness 7 (web_search argument): fixed, the reach stays and the argument lives here.
- leanness 8 (notes repeat relevant.md): fixed.
- leanness 9 (Anthropic endpoints deferred): fixed, pinned to tenter a8b808e and c431797 as a Constraint.
- leanness 10 (git 2.31 unpinned): fixed, cites git-config(1).
- leanness 11 (lines over 120): partly fixed; a few lines with long code spans remain.
- board-scope 1 (`account_dir` also in `tenter-placeholders-state-probe`): kept under Open risks for the parent.
- board-scope 2 (D6 transport): fixed, the `Notice` seam is traced to creel mail through the autonomy module.
- existing-paths 1 (code runs lack the tent mark): fixed, D5 and D9 bounds say a code run rests on D4 and the budgets.
- existing-paths 2, interactions 2, walkthrough 3, bound-breaker 7 (area token files): fixed, left to `areaengine`, out of D4;
  revised in round 1, D4 moves them.
- existing-paths 3, interactions 6, bound-breaker 9 (old binaries rewrite the old place): fixed, move under a lock,
  bound named, refusal's way forward is deploying lym to every hub, `docs/slack-app.md` updated.
- existing-paths 4 (hook warns every turn): fixed, once a day.
- existing-paths 5, interactions 7, walkthrough 6 (tented orch cannot reply to an untented run): fixed, named as D8's bound.
- existing-paths 6 (`url.*` in hermetic git): fixed, gitkit drops `url.*` entries, with a test.
- interactions 1, bound-breaker 4 (shared events file across hubs): fixed, events file and daily key named for the hub.
- interactions 3, walkthrough 5 (async cross-hub and cross-machine refusal): fixed, refusal at the confirm posted back;
  cross-machine is a receiver-side drop within D7's budget.
- interactions 4 (issue close is an issue call): fixed, D9 says no issue creation.
- interactions 5 (Claude in a code run lacks the telemetry var): fixed, D3 covers code runs.
- walkthrough 1 (default account unsets `CLAUDE_CONFIG_DIR`): fixed, D2 names the account directory, `~/.claude` included.
- walkthrough 2 (migration before the check): fixed, the checks resolve and migrate first.
- walkthrough 4 (intake agent's issue calls): fixed, `github-api` allows `internal/hubissues` reads;
  revised in round 2, a tented intake close refuses and the operator closes from a host shell (D1).
- walkthrough 7, bound-breaker 6 (duplicate orch lines): fixed, one offset per destination.
- bound-breaker 1 (switch on, tenter missing): fixed, the receiver is judged by its last launch too,
  the sender also by its network namespace; revised in round 1, the receiver by its last launch alone.
- bound-breaker 2 (board and Bolt as instruction channel): fixed, D8's bound names them as remaining.
- bound-breaker 3 (budget as rate): fixed, the doc states the rate with the measured 25 MB tree.
- bound-breaker 5 (unbounded `new_hosts` events): fixed, one line per budget and host a day;
  revised in round 2, one line per budget kind a day.
- bound-breaker 8 (area `GIT_CONFIG_*` collision): fixed, the doc states the area's entries are replaced at no loss.
- bound-breaker 10 (credential helper store): fixed, the doc names `gh auth setup-git`, which the `hosts.yml` check covers.
- bound-breaker 11 (`lym claude run` and `login`): fixed, D2 names both; login's token write stays with `tented-token-expiry-restart`.
- bound-breaker 12 (`CLAUDE_CONFIG_DIR` inherited from a shell): fixed by rewording D2 to the inherited value.
- bound-breaker 13 (Slack bound across hubs): fixed, D7's bound states the machine's bound.
- bound-breaker 14 (knock-off text): fixed, D7 cites the knock-off line's fields, which carry no agent text.
- bound-breaker 15 (a policy keeping `GH_TOKEN`): rejected, the policy is the operator's and the doc keeps neither name.

## Rejected alternatives

- Ship tenter's whole `lym-agent` policy as lym's starting policy:
  the filesystem grants depend on placeholders another task fills and are the operator's to write; the entry asks for the network section.
- Ship the starting section as a lym verb that writes `_tenter/`: lym writes no `_tenter/` file (operator, 2026-12-10).
- Keep tenter's `deny_body` on server-side `web_search`: it costs research agents web search,
  while a query reaches only the search provider.
- `mode: log` budgets: they record a bulk send without stopping it.
- tenter's test policy's `session_bytes: 16384`: about ten web fetches a session, too few for research.
- Leave lym's credential files in place and ask the operator to grant lym's config files one by one:
  every new lym file there would need a policy edit, and a missed edit breaks tented lym verbs.
- Judge a receiver by its network namespace: a receiver with no live process has no namespace to read,
  and its last launch says how its next turn runs.
- A byte budget on every cross-hub creel post instead of D8: a short instruction to an unconfined agent needs no bulk.
- Leave `account_dir` to `tenter-placeholders-state-probe`: the Anthropic route pin this entry asks for needs it,
  and code runs fail on a declared placeholder without a value.
- Let the policy set `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`: a policy that drops it would need telemetry hosts.

## Review rounds

### Round 1

- F1: the `github` route allows no push and `github-api` no write; D1's Bound names the public repository.
- F2: D1's `deny_body` refuses URL-sourced image and document blocks; the API schema and selector grammar are Constraints.
- F3, F6, F10: D4 moves the token files only, area token files included; migration takes the newer file.
- F4: program and EXTERNAL senders are judged by their peer process for D7 and D8.
- F5, F8: D2 takes a code run's account from the session's run record, checks the registry, and covers revivals.
- F7, F9, F12, F13: D8 judges a receiver by its last launch alone, fails closed on Linux,
  refuses program mail sent from a tented pane, and leaves posts to hub programs to D7.
- F11: D5's Bound states that every tented process reaches the routes.
- F14: each test names its tier; the PATTERN background file is a Review criterion.
- F16: D6 cuts the host to 253 bytes and bounds it.

### Round 2

- F1: the intake agent and Finalize's landing run tented; tenting disables their GitHub writes,
  and the operator carries them out from a host shell.
  Read: `internal/intakeagent/shuttle.go` starts the agent through shuttle's runner;
  `internal/boardcli/intake.go` comments and closes in both `intakeImport` and `intakeClose`;
  `spawnDetachedDrive` in `internal/loomcli/drivewiring.go` starts the Go driver as a detached child.
  No `lym loom land` verb exists; the landing is Finalize's step, wired in `internal/loomcli/landingdeps.go`.
- F2: D4's checks probe the new directory itself; the old place's window is a declared departure from `PATTERN-tent-exits`.
- F3, F4: a revival finds its run by the strand's GUID; `RunState.StrandGUID` is the reed strand's GUID (`internal/shuttleengine/run.go`).
  The account lives in claudeengine's launched-account record in the run directory, not in `RunState`.
  A strand no shuttle run started takes the account a launch would get now, since `RevivalWrap` serves every reed revival.
- F5: D6 sends one line per host-naming kind a day, and one per event of the others;
  tenter's `admitTunnel` (budget.go) names a host in `new_hosts` events too.

### Round 3

- F6: D4's checks also run at a revival; the old place's window is the case the declared carve-out names, not a departure.
  This replaces Round 2's F2 reading of the window.
  Read: `revivalLine` in `internal/shuttleengine/tenter.go` calls `checkStart` with no guarded paths and no runner;
  `tenting.Check` reports only `NotEnforced` and `Writable` (`internal/tenting/tenting.go`).
- F7: a tented landing halts `blocked` at Finalize, and the operator runs `lym loom step --until-stop` from a host shell.
  Read: `Shed.Step` takes the run lock and releases it on return (`internal/shedengine/run.go`);
  `stepLocked` calls a blocked run's current row again;
  the loop's first child steps whatever the status is (`stepUntilStop` in `internal/shedverbs/loop.go`);
  `resumeFromRunState` (`internal/loomcli/resume.go`) wakes a live parked driver,
  or spawns a Go driver from its caller for a go-seeded run with none;
  the Go driver reruns a blocked landing only for a kind `Deps.TransientLandingHalt` marks (`internal/sheddriver/landingrerun.go`).

## Question ledger

- Q1 (auto-pick): where the starting section lives. Picked `docs/tenter-network.md` with one YAML block, checked by a test loading it through tenter's loader.
- Q2 (auto-pick): which starting budgets. Picked `enforce` with 256 KiB a host, 1 MiB a session, 100 new hosts and 16 MiB a day, for the `lyt` trial to tune.
- Q3 (auto-pick, revised in round 1): server-side `web_search` and `web_fetch`. Picked `web_search` open, `web_fetch`, MCP servers and URL-sourced image and document blocks refused.
- Q4 (auto-pick, revised in round 1): what `account_dir` gets in a code run. Picked the account the session's run record names, checked against the account registry, else the account a launch would get now.
- Q5 (auto-pick, revised in round 1): how lym's GitHub and Slack tokens stay out of tents. Picked moving the token files alone, area token files included, and a read check at launch.
- Q6 (auto-pick): how lym reaches GitHub from a tent. Picked `LYM_GITHUB_API_URL` naming the `github-api` route, with no token in the tent.
- Q7 (auto-pick): the Slack channel. Picked a daily byte budget in creel's daemon, `creel.tented_slack_daily_bytes`, default 1 MiB.
- Q8 (auto-pick, revised in round 1): creel to a less confined hub. Picked refusing any post from a tented strand to an untented one, the receiver judged by its last launch.
- Q9 (auto-pick): `lym selfreport` in a tent. Picked refusing, with a board note as the way forward.
- Q10 (auto-pick): Codex under tenting. Picked a board note, since Codex is on operator hold.
- Q12 (auto-pick, revised in round 1): the closed area's token files. Picked moving them with D4's token files.
- Q13 (auto-pick, revised in round 1): who counts as tented for creel. Picked the switch or a foreign network namespace
  for a strand sender, the peer process for a program or EXTERNAL sender, and a tented last launch for the receiver.
- Q14 (auto-pick, revised in round 1): a tented orch parenting an untented worktree. Picked refusing its replies,
  named as a bound, over exempting parent mail; the way forward is relaunching the receiver under tenter.
- Q15 (auto-pick, round 2): a tented intake close and landing. Picked refusing both, with the operator carrying them out
  from a host shell, over a host-side carrier: the dobby that would carry them runs in its starter's tent.
- Q16 (auto-pick, round 2): D4's old-place window. Picked declaring it a departure from `PATTERN-tent-exits`,
  over refusing until every hub runs this lym, since no read of a hub's deployed lym version was found.
- Q17 (auto-pick, round 2): D6's alert count. Picked one line a day per host-naming budget kind,
  keeping one line per event of the kinds that name no host.
- Q11 (open, for the parent): `tenter-placeholders-state-probe` also lists `account_dir`; recorded under Open risks.
