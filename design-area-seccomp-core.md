# Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay

`area-seccomp-core` · Task · feature, reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten

Decision record: [Sketch](decision-area-seccomp-core.md)

Depends on: [`launch-waits-account-room`](design-launch-waits-account-room.md), [`flake-shuttle-concurrent-sends`](design-flake-shuttle-concurrent-sends.md), [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md), [`claim-push-lock-blocks-start`](design-claim-push-lock-blocks-start.md)

Builds Stage 1 of P7's decision record: D1 to D7, D9 to D12, D16 and D17's remaining backgrounds (D14 step 2).

## Builds

- D1: the packages `internal/areaengine` and `internal/areacli`, wired as `lym area` in `cmd/lym/main.go`.
  No `bwrap`, user namespace, AppArmor profile, seccomp listener or root step is part of the area.
- D2: the area file `~/.config/lym/area-<hub key>.yaml`, read only by `areaengine` from outside the area,
  with its `read`, `write`, `exec`, `connect`, `tmux`, `shortname`, `repository`, `deploy` and `deploy_branch` keys and no barrier key.
  `lym area init` writes it in full, `deploy_branch` as `main`.
  The start refuses a write grant on, under or above a host-side input, local-directory marketplaces included.
- D3: the area state directory and the supervisor record.
  `lym area start` checks the kernel and refuses below ABI 9 (D15);
  it refuses with no live supervisor while a scope of the area holds a process, and while the hub has a host-side process outside the area's scopes;
  it creates the creel root and the hub's own creel directory.
- D3: `lym area supervise` as child subreaper in its own scope, with its socket, the `SO_PEERCRED` check of every caller and the `boot` verb.
- D3: the one launcher `lym area exec`, started with the allow-list environment;
  it sets `no_new_privs`, then applies the Landlock ruleset with `LANDLOCK_RESTRICT_SELF_TSYNC`, then D4's filter with `SECCOMP_FILTER_FLAG_TSYNC`.
- D3: `lym area stop` in its order, whether the supervisor is alive or dead;
  reed's server spawn through `lym area start` and `boot`;
  dobby's and creel's spawn sites refusing from outside;
  the symlink rule for every host-side process that touches an area hub.
- D4: the static seccomp filter refusing foreign-ABI calls and `clone3` with `ENOSYS`, with no listener and no connect rule.
- D5: `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` granted on the supervisor's socket, the creel root and the area file's `connect` entries, and nothing else;
  the daily time refresh of the creel root and the hub's creel directory;
  `lym area show` listing every grant with its source.
- D6: the ruleset handling every ABI 9 filesystem right and both scopes, and no network right;
  its read, execute and write grants;
  the per-hub area root under `internal/lymtemp`;
  the area's `TMPDIR`, `GOTMPDIR`, `TMUX_TMPDIR`, `GOCACHE` and `GOMODCACHE`.
- D6: the host-side `lym reed attach` of an area hub, which reads no hub config before it restricts itself
  and runs its client under the area through the `attach-scope` verb,
  with the `legacy_tiocsti` refusal and the terminal allow list.
- D7: host-side lym refusing over an area hub, as the first root pre-run step and at every hub selection;
  the refusal of a cwd under any area root;
  machine walks skipping area hubs with a notice.
- D9: the memory caps through the supervisor's `cap-memory` and `kill-scope` verbs.
- D10: the area's own engine config directories under `<hub>/.lym/area/`.
- D11: the area's own GitHub token and `lym area git-credential`.
- D12: the Slack relay as the supervisor's host-side child through the `slack-relay` verb,
  its records split across the boundary, and `lym area slack-setup`.
- D14: inside an area the Land row skips `landing.deploy` with a notice naming the hand route of D14 step 4.
- D16: `README.md`, `docs/overview.md`, the new packages' `doc.go` files and the glossary's `area` line.
- D17: the changes to `PATTERN-child-processes`, the area root in `PATTERN-lym-files`' Temp root background,
  the area-file sentence in `PATTERN-config-layers`, and the new `PATTERN-closed-area`.

## Takes and exports

Takes the creel part's exports, and the probe `docs/research/platform/landlock-resolve-unix-probe/main.go` as the socket grant's starting point.
Exports the supervisor's verb protocol and client, the launcher's start-request protocol, and the area file type and loader,
on which the host-exit part adds verbs.

## Packages

- internal/areaengine (new)
- internal/areacli (new)
- cmd/lym
- internal/reedengine
- internal/reedcli
- internal/proc
- internal/lymtemp
- internal/runproc
- internal/dobbyengine
- internal/creelcli
- internal/machinecli
- internal/hubregistry
- internal/hubgeom
- internal/shuttleengine/claudeengine
- internal/shuttleengine/codexengine
- internal/githubclient
- internal/slackengine
- internal/slackcli
- internal/battenshed
- internal/heddleengine (the glossary)
- README.md, docs and pattern

## Landlock area: per-role rulesets nested in the hub domain

Imported from [issue #355](https://github.com/Knatte18/loomyard/issues/355).

### Seen

The Landlock area in `docs/research/platform/landlock-area-2026-11-23.md` is one domain per hub: the hub root is granted with every right, so every agent of the hub can write every worktree, `_bolt` and `.lym` state.
A reviewer, a read-only probe and an implementer therefore have the same reach.

Landlock nests: a ruleset applied inside a domain can only narrow it, and the research measured that a nested ruleset cannot widen the first.
Its scopes (signals, abstract sockets) admit the same domain or one nested in it, so a role's narrower domain stays reachable from the hub domain's processes (orch, dobby).

### Idea

Add a second, per-role layer on top of the hub domain.

- The pane command of a strand becomes a launcher, `lym area exec --role <role> -- <agent argv>`, that applies a role ruleset nested in the hub domain, then execs the agent.
  The tmux server and the hub domain stay as the research has them.
- Role rulesets, as a start: a reviewer or read-only role gets the hub root read-only plus its scratch directory; an implementer gets write access to its own worktree and read access to the rest.
- Bound to state in the task: worktrees share the prime's `.git` (objects, refs, each worktree's git dir), so an implementer needs write access to it, and one implementer can still alter another worktree's branch through shared refs.
  A per-worktree write rule narrows the working files, not the git state.
  The note must say what the rule does and does not claim.
- Roles come from `agents.yaml`, so the rules can sit beside each role's other settings.

## Landlock area: refuse a tmux server that runs outside the area's domain

Imported from [issue #354](https://github.com/Knatte18/loomyard/issues/354).

### Seen

`docs/research/platform/landlock-area-2026-11-23.md` puts the Landlock domain on the hub's tmux server: `lym area exec -- tmux ...` restricts itself, then execs tmux, and every pane inherits.
The panes are children of the tmux server, not of lym, so the domain they get is the one the server was started in.

`ensureServerAndSessionLocked` in `internal/reedengine/lifecycle.go` returns early when the session is up and usable (`if up { if usable { return false, nil, nil } ...`).
So when a hub's tmux server already runs outside a domain, for example one started by `lym s`, an older lym or a VS Code terminal, a later start with the area on reuses it.
Every pane of that server is unrestricted, and nothing says so.
The same holds for a server that outlives an edit of the allow-list file.

### Idea

- `lym area start` refuses when the hub's tmux socket answers and the server is not the area's own, and names the way forward: stop the server, then start the area.
- Every verb that reaches the hub's server with the area on (`reed attach`, window open, strand spawn) checks first that the server is the area's, and refuses with the same way forward when it is not.
- The check cannot read a Landlock domain from `/proc` that the research knows of.
  Ask the server instead: the boot writes a marker only the area's wrapper can set (a server option or an environment variable that tmux holds), plus a self-check verb run in a pane that tries one denied write and reports.
- The research's recommendation list has no task for this; it belongs with "One domain per hub".
