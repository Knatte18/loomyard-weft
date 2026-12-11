## Goal

Fill tenter's account_dir placeholder at every start and cut tented Claude's nonessential traffic

Takes: D2 and D3 whole. The placeholders are built in `forAgent` and `DeclaredPlaceholders` (internal/tenting/tenting.go), reached through `shuttleengine.AgentConfinement` from `codeRunConfinement`, `revivalLine`, `checkTenterStart` (internal/shuttleengine/tenter.go) and `claudecli/machine.go` (`lym claude run` and `login`). The launched-account record is claudeengine's unexported `account.json` (`readLaunchedAccount`, accountenv.go) and the registry is accountregistry.go. A code run carries `LYM_STRAND_NAME` and the `LYM_TENTED` mark but no run directory or strand GUID, so the code run reaches its session's run record through the strand's GUID and `FindRun` (rundir.go), which open risk 3 names. Reed's `revivalCmd` (internal/reedengine/lock.go) hands the rewrite the strand GUID; reedcli, battencli and areacli pass `RevivalWrap` by name.
Delivers: `--set account_dir=<dir>` at every session launch, relaunch, tenting-switch restart, `lym claude run`, `lym claude login`, revival and code run whose policy declares it; the refusals for an unregistered account and for no account to name; `CLAUDE_CONFIG_DIR` set or unset by name on a tented code run's env list; `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` on every tented Claude line and tented code run.
Exports: `tenting.PlaceholderAccountDir`, whose production callers are `shuttleengine.AgentConfinement` and `claudecli`'s operator launch in this part; an exported claudeengine accessor of the launched account, whose production caller is shuttleengine's revival and code-run paths in this part; the revival hook's strand GUID argument, whose production caller is reedengine's `revivalCmd` in this part.

## Scope

The part changes these packages:

- internal/tenting (about 40 changed lines)
- internal/shuttleengine (about 220 changed lines)
- internal/shuttleengine/claudeengine (about 90 changed lines)
- internal/claudecli (about 60 changed lines)
- internal/reedengine (about 40 changed lines)
- internal/gatecli (about 30 changed lines)
- internal/hubgeom (about 20 changed lines)

## Decisions

### D2 — lym fills `account_dir` at every tenter start

When `_tenter/grants.yaml` declares `account_dir`, lym passes `--set account_dir=<dir>` as it passes the other placeholders,
through `tenting.ForAgent` and `tenting.DeclaredPlaceholders`.
The value is an account's Claude config directory, the default account's `~/.claude` included:

- A session launch, a relaunch, a tenting-switch restart and `lym claude run` pass the session's own account.
- `lym claude login` passes the account it logs in.
- A revival through `shuttleengine.RevivalWrap`, the reed, batten and area resumes and relaunches,
  passes the account the revived run names.
  Reed's revival hands the rewrite the revived strand's GUID, which `revivalCmd` (`internal/reedengine/lock.go`)
  holds in its `Strand`.
  The rewrite finds that strand's shuttle run by shuttle's run lookup by strand GUID
  (`findRunByStrand` in `internal/shuttleengine/rundir.go`), which matches the reed strand GUID a run start records,
  and passes the account claudeengine's launched-account record in that run directory names.
  A strand no shuttle run started, such as a plain shell pane, passes the account a session launch of the worktree would get now.
  A revival whose lookup meets an unreadable run record, or whose run names no account, refuses with the line the last bullet names.
- A code run (`shuttleengine.CodeRunConfinement`) started from a session passes the account
  lym's run record of that session names, never the `CLAUDE_CONFIG_DIR` it inherits.
  A code run started outside a session passes the account a session launch of the worktree would get now.
- A start refuses an account that is neither the default account
  nor a numbered account in lym's account registry (`claudeengine`'s machine-wide registry),
  wherever its directory lies, a closed area's included,
  naming the way forward: `lym claude account register <n>`.
- A start with no account to name refuses with a line naming `account_dir` and the way forward,
  never an empty or guessed value.

A tented code run's environment inside tenter names its account as a launch line does,
by name on the wrap site's env list, as D3 sets `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`:
`CLAUDE_CONFIG_DIR` is set to the `account_dir` it passes for a numbered account, and for every account in a closed area,
and unset for the default account outside one, since setting it to `~/.claude` moves Claude Code's `.claude.json`.
So the Claude an llm-tier test starts runs on the account the `anthropic` route pins.

Rationale: tenter refuses a declared placeholder that has no value and no default (tenter's `FillPlaceholders`),
and gate tiers read the same policy, llm-tier tests that start Claude included.

### D3 — Tented Claude runs with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`

Every Claude session lym starts inside tenter, relaunches and restarts included,
gets `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` on its launch line, which lym re-sets inside tenter by name.
Every code run lym starts inside tenter gets it in its environment too, for the Claude an llm-tier test starts.
An untented session's line and an untented code run are unchanged.

Rationale: lym sets it rather than the policy, so a policy that drops it still needs no telemetry host.

## Constraints

- The proxy, budgets, trusted routes and token pinning ship in tenter `v0.2.0`, which lym's `go.mod` already requires:
  the proxy commits 873d68d, 1cece66 and 1286c7c and the token-file placeholders 8632b17 are in tag `v0.2.0`
  (`git -C <tenter> tag --contains`, run during Discussion).
  No commit or tag is named `netconfine`: the body's wait on tenter's tag is met by `v0.2.0`.
- Claude Code runs under the `anthropic` route's two endpoints:
  tenter's `claude-code` template carries the same route,
  and tenter's live Claude Code attack test ran under it (tenter a8b808e, c431797).
- tenter sets `HTTPS_PROXY`, and `NO_PROXY` to `127.0.0.1,localhost,::1`, for the program
  (tenter README; tenter's grants package, sections.go), so git and Claude Code reach a route on `127.0.0.1` directly.
- tenter routes a plain-HTTP request by its path's first segment on the proxy port, forwards it over TLS,
  sets the route's credential header from a file read once at start, and refuses any grant reaching that file
  (tenter README, Trusted routes).
- git reads `GIT_CONFIG_COUNT` config from 2.31 (git-config(1), ENVIRONMENT); the hub machine runs git 2.53.0.
  lym's host-side git passes its pins as `-c` flags (`internal/gitexec/confine.go`), so they do not collide.
- The repository config the unconfined pusher reads, and so its push URL, is a path no tent may write:
  the launch check guards each checkout's git program paths (`internal/shuttleengine/tenter.go`).
- tenter's events have the kinds `start`, `connect`, `close`, `request`, `refused`, `budget` and `end`;
  a `budget` event carries `budget`, `limit`, `amount`, `enforced` and, for `host_bytes` and `new_hosts`, `host`
  (tenter's proxy package, events.go and budget.go).
  A start writes one `host_bytes` event per host, and one `new_hosts` event naming the first host past it.
- The Messages API takes a `url` source for an image block (`URLImageSource`) and a document block (`URLPDFSource`),
  and takes image and document blocks inside a `tool_result` block's `content`
  and image blocks inside a document's `content` source
  (Anthropic's Messages API reference, https://platform.claude.com/docs/en/api/messages, read during review).
- tenter's body selector descends into every element of an array at each `[]`, at any depth,
  so `messages[].content[].source.type=url` reaches a content block's source type
  (tenter's proxy package, guard.go, `parseBodySelector` and `matchesElements`).
  A selector stops at a string `content`, which holds no source.
- `PATTERN-lym-files`: D4's credential directory is named only by `lymdirs`, and its lock comes from `lock`.
- `PATTERN-config-key-names`: D7's key is rendered in messages through configengine's key-name helper.
- `PATTERN-config-layers`: D7's key ships in creel's template; the run writes no hub config.

## Auto-mode assumptions

- D1's starting budgets are values for the `lyt` trial to tune, not measured figures.
- D1, D4, D6, D8 and D9 rest on further auto-picks, listed in the support log's question ledger.
- D8's read of a tented peer's `/proc/<pid>/ns/net` is unobserved.
  tenter v0.2.0 clones `CLONE_NEWNET` (tenter `cli/namespace_linux.go`);
  the tier1 D8 test pins the read, and an unreadable namespace counts as tented.

## Open risks

- D2 reads a code run's account from its session's run record;
  that a code run started by a tented verb can find and read that record is unread.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - code-run-lookup-by-strand-name-stale-record (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- One test of the tenter line lym builds, at the lowest tier that holds `internal/shuttleengine` tests,
  covers a policy declaring `account_dir`: a session on a numbered account and one on the default account pass their
  config directories;
  a code run from a session on a numbered account passes the account the session's run record names,
  whatever `CLAUDE_CONFIG_DIR` it inherits, and carries that directory as `CLAUDE_CONFIG_DIR` inside tenter;
  a code run on the default account outside a closed area has `CLAUDE_CONFIG_DIR` unset inside tenter;
  a revival through `RevivalWrap` passes the account of the run its strand's GUID finds,
  a strand no shuttle run started passes the account a launch would get now,
  and one whose lookup meets an unreadable run record refuses;
  an account outside the account registry refuses;
  and a policy that does not declare it gets no `--set account_dir` (D2).
- The same test, or the claudeengine launch-line test, holds that a tented Claude line carries
  `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` and an untented one does not (D3).

## Rulings

<!-- lym:ruling arbiter-r1-07d47a -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run tent-account-dir: The Goal settles it as choice (a): resolve LYM_STRAND_NAME to the live strand's GUID through reedengine.LoadState of the worktree's .lym, look the session's run up by that GUID with FindRun/findRunByStrand, match an opened session's strand.json by that GUID too, and drop the newest-running-record pick by name. Add a TestTentAccount row where a stale running record under the same strand name is not chosen.
<!-- /lym:ruling arbiter-r1-07d47a -->
