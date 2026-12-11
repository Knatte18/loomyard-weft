# Add the starting tenter network section; refuse GitHub writes in a tent

A tented program reaches the network only through tenter's proxy.
This change ships the starting `network` and `env` sections an operator copies into `_tenter/grants.yaml`,
and makes four GitHub writers refuse inside a tent (`lym board intake close`, `lym board intake import`'s close, Finalize and `lym selfreport create`),
since the routes the section sets allow no GitHub write and the hub repository is public.

## What changes

- `docs/tenter-network.md` (new) holds one fenced YAML block:
  - an `account_dir` placeholder;
  - the kept and set environment, with `ANTHROPIC_BASE_URL`, `LYM_GITHUB_API_URL`
    and a `GIT_CONFIG_COUNT` entry that rewrites `https://github.com/` onto the proxy's `github` route;
  - an `untrusted` section on port 443 under `mode: enforce`, with starting budgets;
  - three trusted routes:
    - `anthropic`, allowing `POST /v1/messages` and `count_tokens`.
      Its `deny_body` refuses `mcp_servers`, `web_fetch` tools and URL-sourced image and document blocks at each nesting the Messages API takes.
    - `github`, allowing only `info/refs` and `git-upload-pack` on the hub's code and records repositories, so no push.
    - `github-api`, allowing `GET /user` and the `GET` reads `internal/pullrequest` and `internal/hubissues` make on those repositories, and no write.

  It also holds the setup steps (HTTPS origins with `gh auth setup-git`, a read-only fine-grained token in two credential files, `lym tenter approve`),
  what the budgets bound, the closed-area note, and the list of what tenting disables.
- `internal/tenternetdoc` (new, test-only) loads that block through `tenter.ParsePolicy` with the operator's marks filled.
  It checks the three routes, `mode: enforce` and the placeholder,
  and drives the `anthropic` route's body guard through an in-process proxy:
  a message with a URL-sourced image block and a tool result with a URL-sourced document block are refused.
- `internal/gitkit`'s hermetic git drops inherited `url.*` entries of the `GIT_CONFIG_COUNT` list, as it already dropped `protocol.*`,
  so a test's git never follows the section's rewrite onto the `github` route.
  `dropProtocolKeysFromConfigEnvList` is renamed `dropTransportKeysFromConfigEnvList`.
- `lym board intake close` refuses inside a tent before any GitHub call, naming the close the operator runs from a host shell with its payload.
- `lym board intake import` inside a tent writes the board, skips the comment and close,
  and answers an error carrying the `close` payload, worded as the same refusal.
- The intake stencil (`contracts/stencils/beam/beam-template-intake.md`) gives an issue whose close refuses inside a tent its `failed` line at once, with no retry.
- Finalize inside a tent halts `blocked` with the new `HaltTented` halt kind before it pushes the task branch,
  reopens or closes a pull request, or runs its landing gate for a landing through GitHub.
  The refusal names the way forward: `lym loom step --until-stop` from a host shell in the task worktree.
  A local landing with no GitHub call still lands.
- `lym selfreport create` refuses inside a tent before it reads anything, naming a board note as the way forward.
  The orch role, its findings, the autonomy run notice and the friction reflection stencil now say to file such a bug as a board note inside a tent;
  the reflection writes its report and records the note's slug instead of failing.
- The board skill's intake section states the two intake refusals.

## Design decisions

- The mark is read from `tenting.Inside()`.
  boardcli carries it on `intakeCaller.tented`;
  landingshed reads it through the new `Deps.Tented` func, which `internal/loomcli/landingdeps.go` wires and which reads nil as outside a tent.
- `HaltTented` is not a transient kind, so the Go driver's transient check reruns no landing in its tent;
  the driver hands the halt back.
  A host-shell `lym loom step` is not refused as busy, since `Shed.Step` releases the run lock as it returns,
  and a step on a blocked run calls Finalize again, now outside every tent.
- The tented halt sits before the landing gate for a landing through GitHub, so the gate does not run twice.
- Only these four verbs refuse inside a tent.
  PR-Review's task push and pull-request writes, `lym beam pr`, `lym beam ready`, `lym beam pr close`
  and pair teardown's pull-request close are not guarded:
  the `github` route refuses their push, and their REST calls do not go through the `github-api` route.
  The doc states this, and guarding them is left as follow-up work.
- The doc names `LYM_GITHUB_API_URL` and the `account_dir` placeholder but this change does not build them:
  nothing in this diff reads `LYM_GITHUB_API_URL` or fills `account_dir`.
- The budgets are starting values to tune in a trial, not measured figures.

## To check by hand

- GitHub writers left unguarded inside a tent: PR-Review's task push and pull-request writes,
  `lym beam pr`, `lym beam ready`, `lym beam pr close` and pair teardown's pull-request close.
  Confirm the doc's "What tenting disables" section words their state correctly, and that none is meant to refuse in this change.
- The doc's setup steps and the block were not run against a live tent.
  Copy the block into a hub's `_tenter/grants.yaml`, fill the marks, approve it,
  and check that a tented fetch, a REST read and a Claude Code session work, and that a push is refused.
- The doc's budget-alert statement describes alerts this diff does not add; check that it matches the code that lands them.

## Merge danger

**Door:** two-way
**Blast radius:** landing
