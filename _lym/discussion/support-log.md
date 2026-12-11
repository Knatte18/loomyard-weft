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
- existing-paths 2, interactions 2, walkthrough 3, bound-breaker 7 (area token files): fixed, left to `areaengine`, out of D4.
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
- walkthrough 4 (intake agent's issue calls): fixed, `github-api` allows `internal/hubissues` reads, comments and closes.
- walkthrough 7, bound-breaker 6 (duplicate orch lines): fixed, one offset per destination.
- bound-breaker 1 (switch on, tenter missing): fixed, the receiver is judged by its last launch too,
  the sender also by its network namespace.
- bound-breaker 2 (board and Bolt as instruction channel): fixed, D8's bound names them as remaining.
- bound-breaker 3 (budget as rate): fixed, the doc states the rate with the measured 25 MB tree.
- bound-breaker 5 (unbounded `new_hosts` events): fixed, one line per budget and host a day.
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
- Judge a tented sender by its network namespace: the receiver still has to be judged by the switch,
  and one rule for both ends is simpler to state.
- A byte budget on every cross-hub creel post instead of D8: a short instruction to an unconfined agent needs no bulk.
- Leave `account_dir` to `tenter-placeholders-state-probe`: the Anthropic route pin this entry asks for needs it,
  and code runs fail on a declared placeholder without a value.
- Let the policy set `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`: a policy that drops it would need telemetry hosts.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): where the starting section lives. Picked `docs/tenter-network.md` with one YAML block, checked by a test loading it through tenter's loader.
- Q2 (auto-pick): which starting budgets. Picked `enforce` with 256 KiB a host, 1 MiB a session, 100 new hosts and 16 MiB a day, for the `lyt` trial to tune.
- Q3 (auto-pick): server-side `web_search` and `web_fetch`. Picked `web_search` open, `web_fetch` and MCP servers refused.
- Q4 (auto-pick): what `account_dir` gets in a code run. Picked the starting process's `CLAUDE_CONFIG_DIR`, else the account a launch would get now.
- Q5 (auto-pick): how lym's GitHub and Slack tokens stay out of tents. Picked moving githubclient's credential directory and a read check at launch.
- Q6 (auto-pick): how lym reaches GitHub from a tent. Picked `LYM_GITHUB_API_URL` naming the `github-api` route, with no token in the tent.
- Q7 (auto-pick): the Slack channel. Picked a daily byte budget in creel's daemon, `creel.tented_slack_daily_bytes`, default 1 MiB.
- Q8 (auto-pick): creel to a less confined hub. Picked refusing any post from a tented strand to an untented one, judged by the switch.
- Q9 (auto-pick): `lym selfreport` in a tent. Picked refusing, with a board note as the way forward.
- Q10 (auto-pick): Codex under tenting. Picked a board note, since Codex is on operator hold.
- Q12 (auto-pick, after the lens review): the closed area's token files. Picked leaving them to `areaengine`.
- Q13 (auto-pick, after the lens review): who counts as tented for creel. Picked the switch or a foreign network namespace
  for the sender, and the switch with a tented last launch for the receiver.
- Q14 (auto-pick, after the lens review): a tented orch parenting an untented worktree. Picked refusing its replies,
  named as a bound, over exempting parent mail.
- Q11 (open, for the parent): `tenter-placeholders-state-probe` also lists `account_dir`; recorded under Open risks.
