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
- Moving lym's GitHub and Slack token files and the closed area's token files out of lym's per-user config directory,
  and a check at every session launch, code run and revival that refuses a tent that can read one.
- githubclient inside a tent: no token, the policy's GitHub API route.
- The dobby's budget alert.
- creel's daily byte budget on a tented sender's Slack posts, and its refusal of mail from a tented sender to an untented strand.
- `lym selfreport create` refusing inside a tent.
- Inside a tent, Finalize's landing and `lym board intake close` refusing, `lym board intake import` skipping its close,
  and the intake stencil's close steps.
- A board note for a Codex route.

Out:

- The filesystem grants of `_tenter/grants.yaml`: the operator's,
  with the other placeholders `tenter-placeholders-state-probe` fills.
- Renewing an expired Claude token, and `lym claude login` writing a token under tenting: `tented-token-expiry-restart`.
- reed's tmux server from a tent: `tmux-verbs-outside-tent`.
- Any lym write of `_tenter/`: lym writes no grant list and no `env` or `network` section.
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
    `deny_body` `mcp_servers`, `tools[].type=web_fetch*`,
    and a URL source at each place the Messages API takes an image or document block:
    `messages[].content[].source.type=url`, `messages[].content[].content[].source.type=url`,
    `messages[].content[].source.content[].source.type=url`
    and `messages[].content[].content[].source.content[].source.type=url`,
    and `authorization_tokens` naming `${account_dir}/.credentials.json`, field `claudeAiOauth.accessToken`.
  - `github`: upstream `github.com`, header `Git-Protocol`, a credential file holding git's `Authorization` value,
    allow `GET .../info/refs` and `POST .../git-upload-pack`
    under each of the hub's own repositories, its code origin and its records origin, with and without `.git`.
    It allows no `git-receive-pack`, so no push.
  - `github-api`: upstream `api.github.com`, a credential file holding the REST API's `Authorization` value,
    allowing `GET /user`, which answers the token's own login that `internal/hubissues` reads first,
    and, under the hub's own repositories only, the `GET` reads `internal/pullrequest` and `internal/hubissues` make.
    It allows no write: no pull-request create, edit, comment, close or merge, and no issue creation, comment or close.
- The hub's name, owner and repository names and the credential file paths are marked for the operator to fill in;
  tenter takes no placeholder in an `allow` pattern or the events path.

Two tented lym paths need a GitHub write, which the routes refuse.
The intake agent is an LLM session lym starts through shuttle's runner (`internal/intakeagent`),
so it runs under tenter while `shuttle.tenting` is on.
Its stencil (`contracts/stencils/beam/beam-template-intake.md`) has it close an issue that is noise or already fixed
with `lym board intake close`,
and `lym board intake import` comments a pointer on the issue and closes it once it writes the board
(`internal/boardcli/intake.go`).
Finalize's landing pushes and writes the pull request (`internal/loomcli/landingdeps.go`) inside `lym loom step`,
which the run's driver runs.
A driver agent is a session lym starts through shuttle's runner, so it runs in a tent.
The Go driver `lym loom drive` is a detached child of the process that starts it
(`spawnDetachedDrive` in `internal/loomcli/drivewiring.go`), and a detached child keeps its parent's tent.

Tenting disables both, and the operator carries them out from a host shell:

- A `lym board intake close` marked by `tenting.InsideEnv` refuses before any GitHub call or board write,
  naming the way forward: the operator runs the same close from a host shell.
- A marked `lym board intake import` writes the board and skips its comment-and-close;
  it answers the error that carries the `close` payload, worded as the same refusal.
- The intake stencil's close steps say that inside a tent an issue whose close refuses gets its `failed` line at once,
  with the refusal and the `close` payload, and no retry.
- A marked Finalize landing refuses before its push and pull-request writes with a halting Stuck,
  as Finalize's other landing halts do (`landingHalt` in `internal/landingshed/stuck.go`),
  so the run halts `blocked` at Finalize and its driver lets go of the run.
  The refusal names the way forward: the operator runs `lym loom step --until-stop` from a host shell in the worktree.
  The run lock is the one `shedengine.Shed` takes around each Run and Step (`Spec.LockPath` in `internal/shedverbs/spec.go`),
  and `Shed.Step` releases it as it returns (`internal/shedengine/run.go`),
  so the host-shell step is not refused as busy once the halting step has returned;
  a parked driver holds no run lock (`resumeFromRunState` in `internal/loomcli/resume.go`).
  A step does not short-circuit a blocked run but calls its current row again (`stepLocked` in `internal/shedengine/run.go`),
  so the host-shell loop reruns Finalize outside every tent, then steps the rows after it to the run's next stop.
  The halt's kind is not one the Go driver's transient check marks (`Deps.TransientLandingHalt` in `internal/sheddriver/drive.go`),
  so no driver reruns the landing in its tent;
  the driver hands the halt back, and the orch takes the way forward from the refusal the halt records.
  A `lym loom resume` run inside a tent is no way forward:
  the parked driver it wakes, or the Go driver it spawns from its tented caller, runs in a tent, and Finalize refuses again.

A process inside a tent starts no pusher (`internal/runpusher/start.go`),
and the pusher started outside the tent pushes under the host-side credential helper.

The doc's setup steps:

- Move each of the hub's origins from ssh to HTTPS,
  with `gh auth setup-git` as the host-side credential helper of lym's unconfined pusher.
- Make a fine-grained GitHub token limited to the hub's own repositories, read-only on contents, pull requests and issues,
  and write its two `Authorization` values to files no grant reaches.
- Approve the changed policy with `tenter approve` from a host shell.

The doc also states:

- Only bytes a tented program sends to an untrusted host count against a budget,
  so a package download costs its request heads alone, and package registries need no entry.
- The budgets bound a rate, not a total: at 16 MiB a day, a 25 MB compressed tree takes two days,
  and D6 alerts the orch at each session's and day's budget spent, and at the first host budget of a kind spent each day.
- Gates read the same `_tenter/` (54b780b01), so the section covers what gate tiers reach.
- A hub in a closed area: the block's `GIT_CONFIG_*` entries replace the area's inside a tent.
  A fetch loses nothing there, since the `github` route injects the credential the area's helper would give;
  a push from inside the tent is refused, and the pusher outside the tent pushes instead.

`internal/gitkit`'s hermetic git drops inherited `url.*` entries of the `GIT_CONFIG_COUNT` list, as it drops `protocol.*`,
so a gate tier's git tests never reach the `github` route.

Bound: the section lets a tented program reach Anthropic's messages API with its own account's token alone,
read the hub's own GitHub repositories under the operator's token, and reach any public host on port 443 within the budgets.
A trusted route has no budget, and the hub's repository (`Knatte18/loomyard`) is public,
so a GitHub write would publish its body at once to anyone; the routes allow none.
Under tenting no intake close and no landing reaches GitHub from a tent; each waits for the operator's host shell.
It reaches no loopback, LAN or metadata address, since tenter's proxy vets every address.
Server-side `web_search` stays allowed;
server-side `web_fetch`, MCP servers and URL-sourced image and document blocks are refused,
since each has Anthropic send to or fetch a URL of the program's choosing unbudgeted.
A nesting of image or document blocks that the Messages API adds later passes until the doc lists it.

Rationale: the operator writes `_tenter/` by hand and lym writes no `network` section (operator, 2026-12-10),
so the starting section is a doc to copy.
The budgets let a research session make a few hundred web requests.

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

### D6 — The prime dobby sends each tenter budget event to the orch and to Slack

While `shuttle.tenting` is on, the prime dobby reads the events file `_tenter/grants.yaml` names under `network.proxy.events`,
at most once every 10 seconds, from offsets it keeps in its state file beside its tenter policy fingerprint.
For each `budget` event it sends one line to the hub's orch through the dobby's `Notice` seam,
which hands it to the orch as creel mail, as the tenter policy watch does (`internal/dobbyengine/tenterpolicy.go`),
and, while the orch's slack button is on, one line to the hub's Slack program through `dobbyengine.KnockOffDeps`.
The line names the budget, its limit, the amount, the host when the event has one, whether tenter enforced it,
and the event's time.
The host is text the tented program chose, so the line cuts it to 253 bytes, the longest DNS name.
Each destination sends one line for each `session_bytes` and `daily_bytes` event, which name no host.
For `host_bytes` and `new_hosts`, the kinds that name a host, it sends at most one line per kind each UTC day;
it counts later events of that kind in the dobby's log,
and the kind's first line of the next day names how many it counted the day before.

The first read, and a read after the events path changes, start at the file's end.
A file shorter than an offset is read from its start.
A last line without its newline waits for the next read.
Each destination keeps its own offset, advanced only after its send succeeds, so a failed send is retried alone.

Bound: the host is the one program-chosen text the alerts carry outside D7's budget,
at most 253 bytes in one line per host-naming kind a UTC day for each destination, however many hosts the program contacts.

Rationale: tenter's events file is append-only and shared by every start that names it (tenter README, events);
D1 names it for the hub, so a dobby reads its own hub's starts.

### D7 — creel holds a tented strand's posts to Slack to a daily byte budget

creel's daemon counts the body bytes of each post a tented strand sends to `<shortname>:SLACK` or to `<machine>::<name>`,
per hub and UTC day, in a state file outside every tent.
A post that would pass `creel.tented_slack_daily_bytes` (new key, default 1048576) is refused,
naming the key and the way forward: the operator raises it, or the hub waits for the next day.
The orch's turn-end reply hook (`internal/slackcli/hook.go`) warns once a day on that refusal and skips the rest silently.
A post signed as one of lym's programs, or one creel names EXTERNAL, counts as a tented strand's
when its sender is tented as D8 judges such a sender.
Only posts of a program sender outside every tent, such as the dobby's knock-offs and D6's alerts, are not counted;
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

- A strand sender is tented when its hub has `shuttle.tenting` on,
  or when its process lives in another network namespace than creel's daemon,
  read by the daemon from the peer's pid (`SO_PEERCRED`).
- A sender that signs as one of lym's programs, or that creel names EXTERNAL, is tented when its peer process is:
  it lives in another network namespace than the daemon's,
  or it runs in a strand's pane whose session's last launch was tented.
  A sender in no pane is judged by its namespace alone.
  `resolveSender` (`internal/creelengine/identity.go`) accepts a program claim from an orch's pane
  and from a process in no pane, so the claim alone exempts nothing.
- A sender whose namespace, peer process or pane's launch record cannot be read counts as tented.
- A receiver strand is tented when lym's record of its session's last launch says tented, and untented otherwise.
  The record is `RunState.Tented`, which the revival path through `RevivalWrap` (`internal/shuttleengine/tenter.go`)
  also writes for the session it starts, in the run record found by the revived strand's GUID (D2):
  false when it starts the session without tenter, with the switch off or on the path that warns no tenter is found,
  and true when it wraps the line.
  An orch is judged by the run directory its orch state names (`orchengine.State.RunDir`).
  A receiver whose record cannot be read counts as untented.
- Off Linux, where tenter does not run and creel reads identity from the environment, every sender and receiver is untented.
- A post to one of the hub's own programs is outside the receiver rule; D7 bounds the posts to `<shortname>:SLACK`.
- In the same hub the post is refused at once, naming the receiver and the way forward:
  turn `shuttle.tenting` on in the receiver's hub while it is off, and relaunch the receiver under tenter,
  with tenter on its `PATH`.
- Across hubs the sending daemon stamps the sender's tenting into the post;
  the receiving daemon refuses it at its confirm, journals the refusal as a confirm that answers no,
  and the sending daemon posts the refusal back to the sender from `<shortname>:CREEL`, with the same way forward,
  which the receiving hub's operator or orch carries out.
- Across machines the envelope carries the sender's tenting and the receiving machine drops it and journals the drop;
  the bytes have already reached Slack, within D7's budget.
- Mail from a program or EXTERNAL sender outside every tent is outside the rule.

Bound: in a hub whose tented orch parents an untented worktree, the orch cannot reply to that worktree's agents;
the way forward is the same relaunch.
A program's mail that a verb sends from a tented pane, such as the decision mail `lym loom decision add` sends
as `<shortname>:LOOM`, is a tented sender's, and is refused to an untented run the same way.
creel is the one channel this closes.
Two instruction channels remain:
an untented strand can still read the board and Bolt files a tented agent writes,
which the operator sees on the board;
and a lym program running outside every tent may relay text a tented strand wrote into its own mail.

Rationale: an untented agent can already read every local file,
so the risk is a tented agent instructing an unconfined one to send the code out.
The receiver is judged by its last launch alone, since the switch is the hub's,
and a launch with no tenter on PATH runs unconfined with the switch on.

### D9 — `lym selfreport create` refuses inside a tent

A `lym selfreport create` marked by `tenting.InsideEnv` files nothing and refuses,
naming the way forward: file the report as a board note, which the operator files with `lym selfreport create`
from a host shell.

Bound: the refusal reads the mark.
An unmarked process inside a tent still holds no GitHub token (D4, D5),
and the `github-api` route allows no write at all: no issue, comment, close or pull-request body.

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

- `tenter-placeholders-state-probe` lists `account_dir` among the placeholders it fills; D2 fills it here.
  The parent decides whether that entry drops `account_dir`.
- A `budget` event carries no session name, only tenter's start id, so D6's line cannot name the strand that spent the budget.
- D2 reads a code run's account from its session's run record;
  that a code run started by a tented verb can find and read that record is unread.
- `areaengine`'s grant of each area token directory to its area must follow D4's move;
  the code that builds that grant is unread.

## Acceptance criteria

- A tier0 test loads the YAML block of `docs/tenter-network.md` (new) through tenter's public policy loader,
  with the operator's marks filled,
  and it loads with the three routes, `mode: enforce` and the `account_dir` placeholder (D1).
  It also holds that the `anthropic` route's body guard refuses a message holding a URL-sourced image block,
  and a tool result holding a URL-sourced document block (D1).
- Review: `docs/tenter-network.md` (new) states each D1 setup step and each statement under "The doc also states" (D1).
- A tier0 gitkit test holds that an inherited `url.*` entry of the `GIT_CONFIG_COUNT` list does not reach hermetic git (D1).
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
- A tier0 test of the dobby tick holds D6: an events file with a `budget` line yields one orch line and,
  with the button on, one Slack line; the first read starts at the end; the offsets survive a restart;
  a failed Slack send is retried without a second orch line;
  many distinct hosts in one day send no more than one line per host-naming kind,
  and the next day's first line of a kind names the events counted the day before;
  a second start's `session_bytes` event that day sends its own line;
  a host past 253 bytes is cut.
- A tier0 test in creelengine holds D7: a tented strand's Slack posts are refused once the day's bytes would pass the key,
  and neither a program sender's post from outside every tent nor an untented sender's is counted;
  a program-signed or EXTERNAL post from a tented peer is counted, a row named as guarding the Goal.
- A tier0 test in creelengine holds D8: a tented strand's post to an untented strand is refused in the same hub,
  and across hubs is refused at the confirm with the refusal posted back to the sender;
  a program-signed or EXTERNAL post from a tented peer to an untented strand is refused, a row named as guarding the Goal;
  a sender whose tenting cannot be read is refused, while a program sender in no pane outside every tent is delivered;
  `lym loom decision add`'s mail from a tented pane to an untented run is refused;
  a revived receiver whose revival ran under tenter is tented;
  a receiver revived without tenter after a tented launch is untented;
  a post between two tented strands, from an untented one, or from a tented strand to a hub program, is delivered.
- A tier1 test in creelengine holds that the daemon reads a process started under tenter
  as living in another network namespace (D8).
- A tier0 test holds that a marked Finalize landing halts the run `blocked` at Finalize,
  and that it and a marked `lym board intake close` refuse before any GitHub call,
  and that a marked `lym board intake import` writes the board and makes no GitHub write (D1).
- A tier0 test of `lym selfreport create` holds that it refuses inside a tent before any GitHub call (D9).
- Review: the run files the D10 note in the `closed-area` project (D10).
- Review: `docs/overview.md`'s tenting section links `docs/tenter-network.md` (new),
  the board intake and landing rows state D1's refusals inside a tent,
  the githubclient, creel, dobby and selfreport rows state D4 to D9's behaviour,
  and `docs/slack-app.md` names D4's credential directory.
- Review: the intake stencil's close steps give an issue whose close refuses inside a tent its `failed` line at once,
  with the refusal and the `close` payload, and no retry (D1).
- Review: `pattern/PATTERN-tent-exits.md` (new) states the entry's rules, D4's old-place window among them,
  and names the tests that hold them.

## PATTERN changes

- `PATTERN-tent-exits` — adds: Reaching outside from a tent: network only via tenter's proxy, routes holding the credentials; no lym credential readable in a tent but one an older lym writes mid-session; Slack posts within creel's daily budget and no mail to an untented strand; no GitHub write from a tent. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names only via `internal/agentname`; only through creel; across hubs with the sender confirmed, across machines orch to orch via the Slack relay; authority only for a trusted hub's or approved machine's orch; never tented to untented. (test)

## Notes for the plan writer

- The dobby's tenter policy watch, `watchTenterPolicy` and its state field, is the precedent for D6.
