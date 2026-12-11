## Goal

Ship the starting tenter network section and refuse GitHub writes from a tent

Takes: D1 whole but the overview rows, D9 and D10. The doc test reads `docs/tenter-network.md`'s YAML block from a new test-only package `internal/tenternetdoc` through `tenter.ParsePolicy` (github.com/Knatte18/tenter/tenter), with the operator's marks filled. gitkit's `dropProtocolKeysFromConfigEnvList` (hermetic.go) widens to `url.*`. `intakeClose` and `intakeImport` (internal/boardcli/intake.go) read `tenting.Inside()`. The Finalize refusal is a non-transient `HaltKind` (internal/landingshed/handback.go) returned through `landingHalt` before `PushTask` and the pull-request writes in finalize_pr.go, its mark read through a Deps field loomcli's landingdeps.go wires; sheddriver's transient check needs no edit. D1's `LYM_GITHUB_API_URL` and `account_dir` are the names tent-credentials-out and tent-account-dir build; the doc only names them.
Delivers: `docs/tenter-network.md` with the block, setup steps and statements; its tier0 test; gitkit's `url.*` drop; the intake close refusal, the import's skipped close, the stencil's close steps; Finalize's halting refusal; `lym selfreport create` refusing inside a tent; the D10 note in `closed-area`.
Exports: the new landing `HaltKind`, whose production caller is landingshed's Finalize in this part; the landing Deps field for the tent mark, whose production caller is loomcli's landingdeps.go in this part.

## Scope

The part changes these packages:

- docs (about 220 changed lines)
- internal/tenternetdoc (about 60 changed lines)
- internal/gitkit (about 25 changed lines)
- internal/boardcli (about 40 changed lines)
- internal/landingshed (about 60 changed lines)
- internal/loomcli (about 15 changed lines)
- internal/selfreportcli (about 30 changed lines)
- contracts/stencils/beam (about 10 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - unguarded-github-writers-in-tent (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier0 test loads the YAML block of `docs/tenter-network.md` (new) through tenter's public policy loader,
  with the operator's marks filled,
  and it loads with the three routes, `mode: enforce` and the `account_dir` placeholder (D1).
  It also holds that the `anthropic` route's body guard refuses a message holding a URL-sourced image block,
  and a tool result holding a URL-sourced document block (D1).
- Review: `docs/tenter-network.md` (new) states each D1 setup step and each statement under "The doc also states" (D1).
- A tier0 gitkit test holds that an inherited `url.*` entry of the `GIT_CONFIG_COUNT` list does not reach hermetic git (D1).
- A tier0 test holds that a marked Finalize landing halts the run `blocked` at Finalize,
  and that it and a marked `lym board intake close` refuse before any GitHub call,
  and that a marked `lym board intake import` writes the board and makes no GitHub write (D1).
- A tier0 test of `lym selfreport create` holds that it refuses inside a tent before any GitHub call (D9).
- Review: the run files the D10 note in the `closed-area` project (D10).
- Review: the intake stencil's close steps give an issue whose close refuses inside a tent its `failed` line at once,
  with the refusal and the `close` payload, and no retry (D1).

## Rulings

<!-- lym:ruling arbiter-r1-63b137 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run tent-github-writes: Option (a), narrow the claims. The fixer rewords docs/tenter-network.md: the "writes none" bullet, the "routes allow no GitHub write" line and "What tenting disables". After the change they claim only the four refusals, and they say that PR-Review's task push and pull-request writes, lym beam pr, lym beam ready, lym beam pr close and pair teardown's pull-request close are not refused inside a tent: the github route refuses their push, and their REST calls do not go through the github-api route. It also drops the blanket clause "a tent makes no GitHub write" from the doc comments that carry it (landingshed deps.go Tented, handback.go's tented HaltKind, boardcli doc.go, intake.go and intakestart.go). No new guard is built in this task.
  Follow-up work outside the run, filed as the board note tent-github-writ-followup-63b137 (Refuse PR-Review, beam pr verbs and pair teardown GitHub writes inside a tent).
<!-- /lym:ruling arbiter-r1-63b137 -->
