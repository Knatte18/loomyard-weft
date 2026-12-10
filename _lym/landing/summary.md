# Map where lym runs LLM-written code outside a tent

Adds the study `docs/research/llm-code-run-unconfined.md` and lists it in `docs/research/README.md` under platform.
It changes no code.

The study maps every path by which a lym process outside any tent starts a process
that runs code or config an LLM may have written, in a worktree or in Bolt.
It reads the code at `c8d19684a`, the commit that started LLM sessions and local gate tiers under tenter.
For each path it states where the path starts, what LLM-written input it runs,
whether a tented agent can change that input, and what would close it.
It ends with one proposed change per path.

## Findings

- A lym verb an agent calls from its own shell stays in its tent.
  The unconfined callers are the dobby and each run's driver, the daemons, reed's tmux server and the operator.
  No daemon executes a worktree file of its own accord.
- Paths that run worktree code with no tent today:
  plan card Verify lines that are not a single gate call, run as `sh -c`;
  Drift's capture and compare;
  the hardener's `go run ./tools/deploy -dev`;
  the language rename checks.
  Gate tier commands run under tenter only while `shuttle.tenting` is on, and a decision of 2026-12-10 plans to stop that.
- A worktree's tracked config layer `_lym/config/<module>.yaml` gets no category check.
  An agent can set `reed.tmux`, `reed.shell`, `reed.tmux_conf` and `reed.buttons` there,
  and can turn `shuttle.tenting` off for its worktree.
- lym's git sets no `core.hooksPath`, `core.fsmonitor` or `--no-verify`.
  Hooks and program-running config in a repository's `.git` therefore run at every unconfined commit, merge, checkout and push.
  Whether an agent can write them is up to its tenter policy.
- The Go tool calls around the gate and on the farm's hub side leave `GOTOOLCHAIN` at its default.
  A farm run is isolated by the farm's own namespaces and filter.
- Plugin SessionStart hooks, Bolt's command keys, lym's install path and VS Code workspace files
  are reachable only as far as a session's policy grants, or, for VS Code, once the folder is trusted.

## Design decisions

- The study was read from the code at one commit, and no program was run.
  Each claim cites a file and line at `c8d19684a`.
- For the gate tiers the study gives both closings the question names.
  It leaves the choice with the decision of 2026-12-10 that the gate runs unconfined, and does not override that decision.
- The landing deploy, where landed code becomes the next lym, is mapped as the boundary the question's premise sets,
  with no change proposed.

## Merge danger

**Door:** two-way
**Blast radius:** docs
