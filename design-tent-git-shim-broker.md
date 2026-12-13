# Send a tented session's git writes through a git shim and a typed broker request

`tent-git-shim-broker` · Task · feature, shuttle, claude, creel, git, fabric, cwd, cli, pattern · running · Plan-Burler-Review · plans ahead of tent-git-host-runs

Decision record: [Sketch](decision-tent-git-shim-broker.md)

Depends on: [`tent-git-host-runs`](design-tent-git-host-runs.md)

Filed from the Sketch `tent-git-writes-via-broker`.

Takes: From `tent-git-host-runs`: the own-branch `fabricengine` verbs, the stage against a private index copy, the host-git confinement and its refusal, the slug-only pair branch read, and `LYM_CODE_STORE` and `LYM_WORKTREE` in the tent's environment. The record's D1, D2, D4 and D5 whole; D3's routing in the shim; D6's placement, the `Decide` rules for the git request and the prime refusal; D7's steps the broker alone needs: the round lock and remote-refs lock tried before a ref-moving reset's swap with the floor and origin's tip read again, the detached-HEAD write as a no-follow host file write, and the daemon's one log line per operation.
Delivers: The hidden `lym gitshim` verb and its per-binary shim directory under a `lymdirs` shim root, written by rename before each tented start and revival and put first on PATH through `tentaccount.go` and ahead of lym's install directory in the Claude env file; the shim directory stripped from PATH for every code run at `tenting.Confinement`; the one real-git resolver that `gitexec`'s spawns and the shim share; the shim's table, routing, hook runs and pathspec rewrite; creel's `git` broker verb with stage, commit and reset, its per-verb after-accept message, `Decide`'s git rules and the handler's facts; a `gitrepo` method taking the push round lock outside a push; `PATTERN-gitrepo-client-boundary` and `internal/gitexec/doc.go`.
Exports: `lym gitshim` (caller: the shim script this part writes). `strandbroker.Client.Git` and the `git` broker verb (caller: the shim, in this part). The shared real-git resolver (callers: `gitexec` and the shim, in this part). The round-lock `gitrepo` method (caller: the broker's ref-moving reset, in this part). The shim root and per-binary directory in `lymdirs` (callers: the tented start in `shuttleengine` and the code-run PATH strip in `tenting`, in this part).

The part changes these packages:

- internal/gitshim (about 1700 changed lines)
- internal/gitshimcli (about 60 changed lines)
- cmd/lym (about 10 changed lines)
- internal/gitexec (about 220 changed lines)
- internal/shuttleengine (about 120 changed lines)
- internal/shuttleengine/claudeengine (about 30 changed lines)
- internal/tenting (about 60 changed lines)
- internal/creelengine (about 60 changed lines)
- internal/strandbroker (about 900 changed lines)
- internal/fabricengine (about 500 changed lines)
- internal/gitrepo (about 150 changed lines)
- internal/creelcli (about 80 changed lines)
- internal/lymdirs (about 20 changed lines)
- pattern (about 30 changed lines)
