## Goal

Move lym's GitHub, Slack and area tokens out of every tent's reach, and route tented GitHub calls through the policy

Takes: D4 and D5 whole, and the revival path tent-account-dir lands. The token cache is githubclient/cache.go (`cacheDir`, `CredentialDir`), resolved through `standalonestate.UserConfigDir`; `hubgeom.SlackMachine` (slackgeom.go) builds `slack.json`'s path from `githubclient.CredentialDir`, and its lock, presence and peers files stay put; `areaengine.TokenFile` (file.go) and areacli's `places.tokenDir` feed `Geometry.TokenDir`, which areaengine/ruleset.go grants, as open risk 4 names. `Confinement.Check` (tenting.go) reports writable paths only; `checkStart` in shuttleengine/tenter.go serves the launch, code-run and revival checks. githubclient's leaf import allowlist (leaf_enforcement_test.go) gains what the move and the mark need, with no import cycle through tenting.
Delivers: a credential directory beside lym's per-user config directory, named in internal/lymdirs and resolved in standalonestate; the migration under a lock from internal/lock; githubclient, hubgeom and areaengine resolving token files there; the read probe in the three checks with its refusal; githubclient inside a tent calling `LYM_GITHUB_API_URL` with no `Authorization`, no token read and no `gh`, refusing when the variable is unset.
Exports: the credential directory resolver, whose production callers are githubclient's cache, `hubgeom.SlackMachine` and areacli's `places.tokenDir` in this part; the read field of `tenting.Check`, whose production caller is shuttleengine's `checkStart` in this part.

## Scope

The part changes these packages:

- internal/lymdirs (about 5 changed lines)
- internal/standalonestate (about 40 changed lines)
- internal/githubclient (about 450 changed lines)
- internal/hubgeom (about 30 changed lines)
- internal/areaengine (about 40 changed lines)
- internal/areacli (about 40 changed lines)
- internal/tenting (about 200 changed lines)
- internal/shuttleengine (about 150 changed lines)
- internal/slackengine (about 5 changed lines)

## Decisions

### D4 — lym's GitHub and Slack credentials stay out of every tent

Three kinds of token file move out of lym's per-user config directory to a sibling directory of its own,
named by a constant in `internal/lymdirs/dirs.go`:
githubclient's GitHub token cache, the Slack token file `slack.json`,
and the closed area's `area-token-*` directories, which `areaengine.TokenFile` then resolves under the new directory.
The Slack socket lock, presence and peers files stay where `hubgeom.SlackMachine` puts them today,
in the per-user config directory, which a tent may read:
the orch's turn hooks (`internal/slackcli/hook.go`) read and write the presence inside a tent,
and every lym version on the machine then takes the one socket lock.
A lym process outside a tent that resolves the directory first migrates each token file it finds at the old place,
under a lock:
it moves one the new place lacks, replaces the new-place file with a newer old-place file,
and removes an old-place file older than the new-place one.
The session launch check, the code-run check and the revival check resolve the directory, and so migrate, before they probe.
A lym process inside a tent never reads the old place.
`docs/slack-app.md` names the new place.

The launch check, the code-run check and the revival check refuse a tent that can list or open for reading the new directory
or anything under it, whether or not a token file exists there yet.
They also refuse one that can open for reading any of those token files at the old place, or gh's `hosts.yml`.
The revival check is the check start `RevivalWrap` makes before it wraps a revived line
(`revivalLine` in `internal/shuttleengine/tenter.go`).
It passes no guarded path today and runs with no runner, so it resolves the credential paths itself,
and a revival it refuses replays nothing.
A check start today reports only the paths it can write or redirect (`Check.Writable` in `internal/tenting/tenting.go`),
so the read probe is new for all three checks.
The refusal names the path and the way forward:
for a file at the old place, deploy the current lym to every hub of the machine and start again;
otherwise, grant no path that covers it.

Bound: the check probes at every session launch, code run and revival,
and at the old place it opens each token file that exists then.
A lym binary older than this change, on another hub of the machine, can write a token file at the old place mid-session,
and a running tent reads it until the next launch's migration takes it.
That window is the case the carve-out of the declared `PATTERN-tent-exits` text names,
`no lym credential readable in a tent but one an older lym writes mid-session`, not a departure from it.
The new directory has no such window, since a tent that can read it does not start.

Rationale: a policy must grant lym's per-user config directory for reading,
since it holds the machine record and heddle files that a tented lym reads,
and Landlock cannot exclude a file inside a read grant.
The credentials for trusted hosts stay outside the confined agent, and tenter's proxy injects them (D1).
The check follows the write check e6a21ef9b added for `.credentials.json`.

### D5 — githubclient inside a tent uses the policy's GitHub API route and holds no token

A lym process marked by `tenting.InsideEnv` sends GitHub API calls to the base URL `LYM_GITHUB_API_URL` names,
sends no `Authorization` of its own, reads no token, and never runs `gh`.
With `LYM_GITHUB_API_URL` unset it refuses the call, naming the variable and `docs/tenter-network.md` (new).
Outside a tent nothing changes.

Bound: every tented process, marked or not, reaches what the `github` and `github-api` routes allow
under the operator's token, since tenter's proxy injects it for any caller on the program's loopback;
that is reads of the hub's own repositories and no write (D1).
The mark only decides where githubclient sends its calls.
A code run carries no mark, and neither does a process that drops it;
such a process finds no token to read (D4), so its own calls to GitHub's hosts go untrusted, within the budgets.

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

- `areaengine`'s grant of each area token directory to its area must follow D4's move;
  the code that builds that grant is unread.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F11 (class design, severity BLOCKING, open in rounds 2)
  - F12 (class decision, severity MEDIUM, open in rounds 2)
  - F13 (class decision, severity MEDIUM, open in rounds 2)
  - revival-criterion-not-driven-through-revivalwrap (class decision, severity MEDIUM, open in rounds 1, 2)
  - tented-refusal-names-missing-network-doc (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier0 test in githubclient holds that resolving the credential directory outside a tent moves a token file
  the new place lacks, replaces the new-place file with a newer old-place file,
  removes an old-place file older than the new-place one,
  and that a resolve inside a tent reads neither place (D4).
- A tier1 test of the launch check refuses a tent whose grants let it read a token file at the old place,
  an area token file included, after the check's own migration has run,
  refuses one whose grants reach the new directory while it holds no token file, and passes one whose grants do neither;
  a revival through `RevivalWrap` whose policy's grants reach the new directory refuses and replays nothing (D4).
- A tier0 test in githubclient holds that a marked call with `LYM_GITHUB_API_URL` set reaches that base URL
  with no `Authorization` header, and that one with it unset refuses (D5).

## Rulings

<!-- lym:ruling arbiter-r2-7c8190 -->
- Ruled by arbiter on 2026-12-11, on finding F12, at round 2 at Code-Bouncer of run tent-credentials-out: Accept the gap. docs/tenter-network.md is already on main (c9dc0a4cc) and names LYM_GITHUB_API_URL and the github-api route, so the refusal's reference resolves when this branch lands. No copy is added in this part.
<!-- /lym:ruling arbiter-r2-7c8190 -->

<!-- lym:ruling arbiter-r2-54c91b -->
- Ruled by arbiter on 2026-12-11, on finding F13, at round 2 at Code-Bouncer of run tent-credentials-out: Accept revivalLine as the tested seam for acceptance criterion 2. RevivalWrap only loads the config layers and the account, then calls revivalLine with tenterSeams{}, so the test's refusal and no-replay cover the revival check.
<!-- /lym:ruling arbiter-r2-54c91b -->
