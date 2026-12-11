# Ship the starting tenter network policy; refuse GitHub writes in a tent

A tent's network policy lets a tented program read the hub's own GitHub repositories but never write to them:
the hub repository is public, and a trusted route has no budget, so any write would publish at once.
This change ships the starting env and network sections an operator copies into `_tenter/grants.yaml`,
and makes every lym verb that writes to GitHub refuse inside a tent, naming the host-shell step that does the write instead.

## What changes

- **`docs/tenter-network.md` (new)** holds one YAML block: the kept and set environment, a proxy with `untrusted` port 443 under `mode: enforce` and starting budgets, and three trusted routes.
  - `anthropic` allows the two Messages endpoints, with a `deny_body` that refuses `mcp_servers`, `web_fetch` tools and URL-sourced image and document blocks at each nesting the Messages API takes.
  - `github` allows `info/refs` and `git-upload-pack` on the hub's two repositories, and no `git-receive-pack`.
  - `github-api` allows `GET /user` and the `GET` reads `internal/pullrequest` and `internal/hubissues` make, and nothing else.

  The page also gives the setup steps (HTTPS origins with `gh auth setup-git`, a read-only fine-grained token in two files no grant reaches, `lym tenter approve`) and states what the block bounds.
  `docs/overview.md` points at it and names the tented refusals.
- **`internal/tenternetdoc` (new, tests only)** loads the page's block through `tenter.ParsePolicy` with the operator's marks filled.
  It asserts the three routes, `mode: enforce`, the `account_dir` placeholder, read-only `github-api` patterns and no `git-receive-pack`.
  It drives the `anthropic` route's body guard through tenter's proxy server with a dial that always fails:
  a refused body answers 403 and a passed one 502.
  A URL-sourced image block, a URL-sourced document inside a tool result, a `web_fetch` tool and `mcp_servers` are refused.
  Plain text and a `web_search` tool pass.
- **`internal/gitkit`**: hermetic git drops inherited `url.*` entries of the `GIT_CONFIG_COUNT` list as it drops `protocol.*` ones.
  This keeps an `insteadOf` rewrite onto a loopback credential-injecting route away from a test's git.
- **`lym board intake close`** inside a tent refuses before any GitHub call.
  The refusal names the close payload for the operator to run from a host shell.
- **`lym board intake import`** inside a tent writes the board, skips the comment and close, and answers that refusal with the `close` payload in its error.
  The intake stencil gives such an issue its `failed` line at once, with no retry.
- **Finalize** inside a tent halts with the new `HaltTented` kind before it pushes the task branch or opens, reopens, edits, closes or merges a pull request.
  The halt's way forward is `lym loom step --until-stop` from a host shell in the task worktree.
  `HaltTented` is not transient, so no driver re-runs the landing in its tent.
  A landing with no GitHub write still lands.
  `loomcli` wires the mark through the new `landingshed.Deps.Tented`.
- **`lym selfreport create`** inside a tent refuses before reading anything, naming a board note as the way forward.

## Design decisions

- Finalize checks the mark at each GitHub write site, not on entry:
  before closing a recorded pull request, before reopening one, and before the task push that opens the merge on GitHub.
  A local landing writes nothing to GitHub, so it goes on.
  Its push is made by the parent's pusher, which runs outside the tent.
- `Deps.Tented` is a `func() bool`, not a `bool`.
  The drift test of `landingDeps` asserts every field is non-zero, and a `bool` read outside a tent would always be zero.
- The intake verbs read `tenting.Inside()` once into the caller they already build.
  The handler tests then set the mark per row and stay parallel, with no `t.Setenv`.
- The doc test prepends a minimal filesystem grant before parsing, since tenter refuses a policy without grants and the block holds none by design.
- Two names the page carries take effect only with later changes: `LYM_GITHUB_API_URL`, which no code here reads yet, and the budget alerts it states.
  They are in the block now so the operator's copy needs no edit when those changes land.

## Tests

- `TestDocPolicyLoads` and `TestAnthropicRouteBodyGuard` load the page's block and check its body guard.
- `TestDropTransportKeysFromConfigEnvList_KeepsOnlyNonTransportEntries` covers gitkit's dropped entries.
- `TestIntakeClose` has a new tented row, which makes no GitHub call and leaves the board unchanged.
- `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload` covers a tented import, which writes the board, makes no GitHub write and returns the close payload.
- `TestFinalize_PullRequest` has tented rows for an open pull request, a closed pull request the operator ended, a recorded one to close, and a local landing.
  Each of the first three halts with `HaltTented` before any write.
- `TestCommand_RefusedBeforeTransport` has a tented row with no request sent.

## Merge danger

**Door:** two-way
**Blast radius:** landing
