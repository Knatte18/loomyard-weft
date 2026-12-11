# Give a tented Codex session a chatgpt trusted route

`tented-codex-route` · Note · enhancement, codex, shuttle

A tented Codex session reaches no model API under the starting network section in `docs/tenter-network.md`: it holds only the `anthropic`, `github` and `github-api` trusted routes.

A Codex session under tenter needs:

- a `chatgpt` trusted route to the Codex backend, with the headers and allow patterns the Codex CLI sends;
- a base URL lym passes on the Codex command line, pointing at that route on the proxy port;
- a pinned token file under a placeholder lym fills at each start, as `account_dir` is for Claude.

Codex is on operator hold (`codex-web-hook-probe`), and no hub runs Codex under tenter yet, so the route waits until it does.
