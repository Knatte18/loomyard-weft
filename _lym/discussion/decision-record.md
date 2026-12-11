# Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels

## Goal

While `shuttle.tenting` is on, no agent lym starts can send the local source code anywhere in bulk,
while research agents keep the code and the web.
tenter's proxy closes the network;
lym ships the starting network policy, fills what it needs, keeps its credentials out of every tent,
alerts on spent budgets, and closes the channels outside the network that a tented agent reaches.

## Scope

In:

- `docs/tenter-network.md` (new): the starting `placeholders`, `env` and `network` sections and the operator's setup.
- The `account_dir` placeholder for every tenter start lym makes.
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` for tented Claude.
- Moving lym's GitHub and Slack credential files out of lym's per-user config directory,
  and a launch check that refuses a tent that can read one.
- githubclient inside a tent: no token, the policy's GitHub API route.
- The dobby's budget alert.
- creel's daily byte budget on a tented strand's Slack posts, and its refusal of mail from a tented strand to an untented one.
- `lym selfreport create` refusing inside a tent.
- A board note for a Codex route.

Out:

- The filesystem grants of `_tenter/grants.yaml`: the operator's,
  with the other placeholders `tenter-placeholders-state-probe` fills.
- Renewing an expired Claude token, and `lym claude login` writing a token under tenting: `tented-token-expiry-restart`.
- reed's tmux server from a tent: `tmux-verbs-outside-tent`.
- Any lym write of `_tenter/`: lym writes no grant list and no `env` or `network` section.
- The closed area's own token files, which `areaengine` places and grants.
- Codex's network route (D10 files it).
- Unconfined hubs and worktrees: with `shuttle.tenting` off, every path behaves as today.

## Decisions

### D1 — The starting env and network sections live in `docs/tenter-network.md` (new)

`docs/tenter-network.md` (new) holds one fenced YAML block the operator copies into `_tenter/grants.yaml`,
beside the filesystem grants the operator writes.
The block holds:

- `placeholders`: `account_dir: {kind: dir}`, which D2 fills.
- `env.keep`: the names a tented lym session needs, as tenter's `lym-agent` test policy keeps them:
  `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TERM`, `COLORTERM`, `LANG`, `LC_*`, `TZ`, `LYM_*`,
  the four `XDG_*_HOME` names, the Go and .NET build names, and `TMPDIR`.
  It keeps no `SSH_AUTH_SOCK`, `GH_TOKEN`, `GITHUB_TOKEN`, `TMUX*`, `XDG_RUNTIME_DIR` or `DBUS_SESSION_BUS_ADDRESS`.
- `env.set`: `ANTHROPIC_BASE_URL: http://127.0.0.1:<port>/anthropic`, `DISABLE_AUTOUPDATER: "1"`,
  `LYM_GITHUB_API_URL: http://127.0.0.1:<port>/github-api` for D5,
  and `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0` and `GIT_CONFIG_VALUE_0` setting
  `url.http://127.0.0.1:<port>/github/.insteadOf` to `https://github.com/`,
  so git inside a tent reaches GitHub through the `github` route.
- `network`: `access: proxy`, `local_tcp: deny`, one port,
  an events file and a daily key both named for the hub, the events file under `~/.local/state/tenter/`,
  and `untrusted` on port 443 under `mode: enforce` with the starting budgets
  `host_bytes: 262144`, `session_bytes: 1048576`, `new_hosts: 100` and `daily_bytes: 16777216`.
- Three trusted routes:
  - `anthropic`: upstream `api.anthropic.com`, headers `Authorization`, `anthropic-version` and `anthropic-beta`,
    allow `POST /v1/messages` and `POST /v1/messages/count_tokens`,
    `deny_body` `mcp_servers` and `tools[].type=web_fetch*`,
    and `authorization_tokens` naming `${account_dir}/.credentials.json`, field `claudeAiOauth.accessToken`.
  - `github`: upstream `github.com`, header `Git-Protocol`, a credential file holding git's `Authorization` value,
    allow `GET .../info/refs`, `POST .../git-upload-pack` and `POST .../git-receive-pack`
    under each of the hub's own repositories, its code origin and its records origin, with and without `.git`.
  - `github-api`: upstream `api.github.com`, a credential file holding the REST API's `Authorization` value,
    allowing, under the hub's own repositories only, the reads and pull-request calls `internal/pullrequest` makes
    and the issue reads, comments and closes `internal/hubissues` makes; it allows no issue creation.
- The hub's name, owner and repository names and the credential file paths are marked for the operator to fill in;
  tenter takes no placeholder in an `allow` pattern or the events path.

The doc's setup steps:

- Move each of the hub's origins from ssh to HTTPS,
  with `gh auth setup-git` as the host-side credential helper of lym's unconfined pusher.
- Make a fine-grained GitHub token limited to the hub's own repositories, contents, pull requests and issues,
  and write its two `Authorization` values to files no grant reaches.
- Approve the changed policy with `tenter approve` from a host shell.

The doc also states:

- Only bytes a tented program sends to an untrusted host count against a budget,
  so a package download costs its request heads alone, and package registries need no entry.
- The budgets bound a rate, not a total: at 16 MiB a day, a 25 MB compressed tree takes two days,
  and D6 alerts the orch at each budget spent.
- Gates read the same `_tenter/` (54b780b01), so the section covers what gate tiers reach.
- A hub in a closed area: the block's `GIT_CONFIG_*` entries replace the area's inside a tent,
  which loses nothing there, since the `github` route injects the credential the area's helper would give.

`internal/gitkit`'s hermetic git drops inherited `url.*` entries of the `GIT_CONFIG_COUNT` list, as it drops `protocol.*`,
so a gate tier's git tests never reach the `github` route.

Bound: the section lets a tented program reach Anthropic's messages API with its own account's token alone,
the hub's own GitHub repositories under the operator's token, and any public host on port 443 within the budgets.
It reaches no loopback, LAN or metadata address, since tenter's proxy vets every address.
Server-side `web_search` stays allowed; server-side `web_fetch` and MCP servers are refused,
since either sends to a URL of the program's choosing unbudgeted.

Rationale: the operator writes `_tenter/` by hand and lym writes no `network` section (operator, 2026-12-10),
so the starting section is a doc to copy.
The budgets let a research session make a few hundred web requests.

### D2 — lym fills `account_dir` at every tenter start

When `_tenter/grants.yaml` declares `account_dir`, lym passes `--set account_dir=<dir>` as it passes the other placeholders,
through `tenting.ForAgent` and `tenting.DeclaredPlaceholders`.
The value is an account's Claude config directory, the default account's `~/.claude` included:

- A session launch, a relaunch, a tenting-switch restart and `lym claude run` pass the session's own account.
- `lym claude login` passes the account it logs in.
- A code run (`shuttleengine.CodeRunConfinement`) started from a session passes that session's account,
  read from the `CLAUDE_CONFIG_DIR` it inherits, or the default account when that is unset.
  A code run started outside a session passes the account a session launch of the worktree would get now.
- A start with no account to name refuses with a line naming `account_dir` and the way forward,
  never an empty or guessed value.

Rationale: tenter refuses a declared placeholder that has no value and no default (tenter's `FillPlaceholders`),
and gate tiers read the same policy, llm-tier tests that start Claude included.

### D3 — Tented Claude runs with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`

Every Claude session lym starts inside tenter, relaunches and restarts included,
gets `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` on its launch line, which lym re-sets inside tenter by name.
Every code run lym starts inside tenter gets it in its environment too, for the Claude an llm-tier test starts.
An untented session's line and an untented code run are unchanged.

Rationale: lym sets it rather than the policy, so a policy that drops it still needs no telemetry host.

### D4 — lym's GitHub and Slack credentials stay out of every tent

githubclient's credential directory, which holds the GitHub token cache and the Slack token file `slack.json`,
moves out of lym's per-user config directory to a sibling directory of its own,
named by a constant in `internal/lymdirs/dirs.go`.
A lym process outside a tent that resolves the directory first moves each of those two files it finds at the old place,
under a lock, leaving a file already at the new place as it is.
The session launch check and the code-run check resolve the directory, and so migrate, before they probe.
A lym process inside a tent never reads the old place.
`docs/slack-app.md` names the new place.

The launch check and the code-run check refuse a tent that can open for reading
the token cache or `slack.json` at either place, or gh's `hosts.yml`.
The refusal names the file and the way forward:
for a file at the old place, deploy the current lym to every hub of the machine and start again;
otherwise, grant no path that covers it.

Bound: the check opens each file that exists, at start.
A lym binary older than this change, on another hub of the machine, may write the token cache at the old place mid-session;
the next launch refuses until the current lym moves it.
The closed area's `area-token-*` files stay where `areaengine` puts them, outside this move and check.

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

Bound: a marked call reaches only what the `github-api` route allows, under the token the route injects.
A code run carries no mark, and neither does a process that drops it;
such a call finds no token to read (D4), and reaches GitHub only as an untrusted host within the budgets.

### D6 — The prime dobby sends each tenter budget event to the orch and to Slack

While `shuttle.tenting` is on, the prime dobby reads the events file `_tenter/grants.yaml` names under `network.proxy.events`,
at most once every 10 seconds, from offsets it keeps in its state file beside its tenter policy fingerprint.
For each `budget` event it sends one line to the hub's orch through the dobby's `Notice` seam,
which hands it to the orch as creel mail, as the tenter policy watch does (`internal/dobbyengine/tenterpolicy.go`),
and, while the orch's slack button is on, one line to the hub's Slack program through `dobbyengine.KnockOffDeps`.
The line names the budget, its limit, the amount, the host when the event has one, whether tenter enforced it,
and the event's time.
Each destination sends at most one line per budget and host each UTC day; it counts later events of that pair in its log.

The first read, and a read after the events path changes, start at the file's end.
A file shorter than an offset is read from its start.
A last line without its newline waits for the next read.
Each destination keeps its own offset, advanced only after its send succeeds, so a failed send is retried alone.

Rationale: tenter's events file is append-only and shared by every start that names it (tenter README, events);
D1 names it for the hub, so a dobby reads its own hub's starts.

### D7 — creel holds a tented strand's posts to Slack to a daily byte budget

creel's daemon counts the body bytes of each post a tented strand sends to `<shortname>:SLACK` or to `<machine>::<name>`,
per hub and UTC day, in a state file outside every tent.
A post that would pass `creel.tented_slack_daily_bytes` (new key, default 1048576) is refused,
naming the key and the way forward: the operator raises it, or the hub waits for the next day.
The orch's turn-end reply hook (`internal/slackcli/hook.go`) warns once a day on that refusal and skips the rest silently.
Posts of lym's own programs, such as the dobby's knock-offs and D6's alerts, are not counted;
a knock-off line carries the run's slug, halt key, state, producer and class, never agent text
(`internal/dobbyengine/knockoff.go`).

Tented is judged as in D8.

Bound: a hub's tented strands send Slack at most the key's bytes a day;
a tented orch posting through another tented hub's orch spends that hub's budget,
so the machine's bound is the key times its tented hubs.

Rationale: an orch's text reaches Slack word for word, up to creel's 8 KiB line cap per post, with no limit on the number of posts.

### D8 — creel carries no mail from a tented strand to an untented one

creel refuses a post, or a reply, from a tented strand to an untented one,
in the same hub, another hub of the machine, or another machine.

- A sender is tented when its worktree has `shuttle.tenting` on,
  or when its process lives in another network namespace than creel's daemon,
  read by the daemon from the peer's pid (`SO_PEERCRED`).
- A receiver is untented unless its worktree has `shuttle.tenting` on and lym's record of its session's last launch says tented.
- In the same hub the post is refused at once, naming the receiver and the way forward:
  turn tenting on for the receiver's worktree.
- Across hubs the sending daemon stamps the sender's tenting into the post;
  the receiving daemon refuses it at its confirm, journals the refusal as a confirm that answers no,
  and the sending daemon posts the refusal back to the sender from `<shortname>:CREEL`.
- Across machines the envelope carries the sender's tenting and the receiving machine drops it and journals the drop;
  the bytes have already reached Slack, within D7's budget.
- Mail from lym's own programs and from EXTERNAL is outside the rule.

Bound: in a hub whose tented orch parents an untented worktree, the orch cannot reply to that worktree's agents;
the way forward is the same switch.
creel is the one channel this closes:
an untented strand can still read the board and Bolt files a tented agent writes,
and those stay a slower instruction channel the operator sees on the board.

Rationale: an untented agent can already read every local file,
so the risk is a tented agent instructing an unconfined one to send the code out.
The receiver is judged by its last launch too, since a launch with no tenter on PATH runs unconfined with the switch on.

### D9 — `lym selfreport create` refuses inside a tent

A `lym selfreport create` marked by `tenting.InsideEnv` files nothing and refuses,
naming the way forward: file the report as a board note, which the operator files with `lym selfreport create`
from a host shell.

Bound: the refusal reads the mark.
An unmarked process inside a tent still holds no GitHub token (D4, D5), and the `github-api` route allows no issue creation.

### D10 — File a note for a Codex route

The run files a board note in the `closed-area` project:
a tented Codex session needs a `chatgpt` trusted route, a base URL lym passes on its command line,
and a pinned token file under a placeholder lym fills.

Rationale: Codex is on operator hold (`codex-web-hook-probe`), and no hub runs Codex under tenter yet.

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
  a `budget` event carries `budget`, `limit`, `amount`, `enforced` and, for a per-host budget, `host`
  (tenter's proxy package, events.go).
- `PATTERN-lym-files`: D4's credential directory is named only by `lymdirs`, and its lock comes from `lock`.
- `PATTERN-config-key-names`: D7's key is rendered in messages through configengine's key-name helper.
- `PATTERN-config-layers`: D7's key ships in creel's template; the run writes no hub config.

## Auto-mode assumptions

- D1's starting budgets are values for the `lyt` trial to tune, not measured figures.
- D1, D4, D8 and D9 rest on further auto-picks, listed in the support log's question ledger.

## Open risks

- `tenter-placeholders-state-probe` lists `account_dir` among the placeholders it fills; D2 fills it here.
  The parent decides whether that entry drops `account_dir`.
- A `budget` event carries no session name, only tenter's start id, so D6's line cannot name the strand that spent the budget.

## Acceptance criteria

- A tier0 test loads the YAML block of `docs/tenter-network.md` (new) through tenter's public policy loader,
  with the operator's marks filled,
  and it loads with the three routes, `mode: enforce` and the `account_dir` placeholder (D1).
- Review: `docs/tenter-network.md` (new) states each D1 setup step and each statement under "The doc also states" (D1).
- A gitkit test holds that an inherited `url.*` entry of the `GIT_CONFIG_COUNT` list does not reach hermetic git (D1).
- One test of the tenter line lym builds, at the lowest tier that holds `internal/shuttleengine` tests,
  covers a policy declaring `account_dir`: a session on a numbered account and one on the default account pass their
  config directories, a code run with `CLAUDE_CONFIG_DIR` set passes it,
  and a policy that does not declare it gets no `--set account_dir` (D2).
- The same test, or the claudeengine launch-line test, holds that a tented Claude line carries
  `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` and an untented one does not (D3).
- A test in githubclient holds that resolving the credential directory outside a tent moves a token cache and
  `slack.json` from the old place, keeps a file already at the new place,
  and that a resolve inside a tent reads neither place (D4).
- A tier1 test of the launch check refuses a tent whose grants let it read a credential file at the old place,
  after the check's own migration has run, and passes one whose grants do not (D4).
- A test in githubclient holds that a marked call with `LYM_GITHUB_API_URL` set reaches that base URL
  with no `Authorization` header, and that one with it unset refuses (D5).
- A test of the dobby tick holds D6: an events file with a `budget` line yields one orch line and,
  with the button on, one Slack line; the first read starts at the end; the offsets survive a restart;
  a failed Slack send is retried without a second orch line; a repeat of the same budget and host that day sends nothing.
- A test in creelengine holds D7: a tented strand's Slack posts are refused once the day's bytes would pass the key,
  and neither a lym program's post nor an untented sender's is counted.
- A test in creelengine holds D8: a tented strand's post to an untented strand is refused in the same hub,
  and across hubs is refused at the confirm with the refusal posted back to the sender;
  a post between two tented strands, or from an untented one, is delivered.
- A test of `lym selfreport create` holds that it refuses inside a tent before any GitHub call (D9).
- Review: the run files the D10 note in the `closed-area` project (D10).
- Review: `docs/overview.md`'s tenting section links `docs/tenter-network.md` (new),
  the githubclient, creel, dobby and selfreport rows state D4 to D9's behaviour,
  and `docs/slack-app.md` names D4's credential directory.

## PATTERN changes

- `PATTERN-tent-exits` — adds: Reaching outside from a tent: network only via tenter's proxy, trusted routes holding the credentials; no lym credential readable in a tent; a tented strand's Slack posts within creel's daily budget and never to an untented strand; `lym selfreport` refuses. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names only via `internal/agentname`; only through creel; across hubs with the sender confirmed, across machines orch to orch via the Slack relay; authority only for a trusted hub's or approved machine's orch; never tented to untented. (test)

## Notes for the plan writer

- `PATTERN-tent-exits` needs its background file under `pattern/`.
- The dobby's tenter policy watch, `watchTenterPolicy` and its state field, is the precedent for D6.
