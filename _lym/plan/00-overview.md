---
format: 5
approved: true
language: go
---

# Plan: Run tented merge steps and Master's reset on the host on the own branch

A tented merge task's `lym fabric` merge steps and Master's `lym webster reset --to report-head` stop writing the code store from inside the tent.
They reach the host instead, as two new gated kinds of the strand broker, `fabric-merge` and `webster-reset`, which `lym loom broker-run` runs in the caller's worktree.
There they run through new `fabricengine` verbs that act on the pair's own branch, read from the slug and named with its old tip:
ref moves and commits by plumbing outside any confinement, and index and worktree writes under a second tenter policy, the host-git policy.
Every other `lym fabric` code-store write refuses inside a tent, keyed on the session's `LYM_CODE_STORE`.
A tented `MergeTree` writes into a private object directory, and a tented beam read takes no fetch.

## Card Index

1 — lymdirs-host-dirs — name the host-private `lym-host` and host-git policy `tenter-git` directories
2 — gitexec-wrapped-run — start a local git child through a wrapper program, keeping lym's hooks, overrides and tenter freeze, and a switch that stops reflog creation
3 — gitrepo-own-branch-plumbing — confined and git-dir handles, ref compare-and-swap, read-tree, stage into an index copy, merge-tree stages, try-locks
4 — gitrepo-tented-merge-tree — a tented merge-tree writes into a private object directory
5 — tenting-host-git-policy — ship the host-git policy and its constructor beside `ForAgent`, refusing while missing or unapproved
6 — fabriccore-own-branch-rules — own branch from the slug, merge-record checks, the reset floor and the host runs' refusals as tier0 rules
7 — fabricengine-host-git-verbs — own-branch commit, resets and stage, no-follow file access, destructive primitives in `destroy.go`
8 — fabricengine-host-merge-steps — the merge steps' plumbing-and-confined forms with the record checked against host reads
9 — broker-gated-args — carry a gated start's step, paths and batch through shuttle's broker and the client
10 — strandbroker-host-kinds — admit `fabric-merge` and `webster-reset` by the caller's identity name, and change `PATTERN-strand-broker`
11 — tent-code-store-env — set `LYM_CODE_STORE` and `LYM_WORKTREE` at each tented start and revival
12 — webster-reset-host-run — Master's report-head reset as a host run with its leased push, and `PATTERN-tent-exits`
13 — broker-run-host-kinds — the host runner runs both kinds and logs each operation
14 — fabriccli-in-tent-code-store — route the merge steps and refuse the other code-store writes inside a tent, and the shed guide's escalation line
15 — beam-parent-tips-in-tent — no fetch in a tented beam's parent-tips read
16 — creel-daemon-stage-sweep — creel's daemon removes leftover stage directories at its start
17 — tented-merge-task-e2e — the tier-2 end-to-end test of a tented merge task and Master's reset

## Shared Decisions

- **The floor.** D7's ref-moving reset re-reads "D6's floor", which is not among the D6 steps this part takes.
  Per the decision record's added entry "ResetMoving takes its floor from the caller", `HostGit.ResetMoving` takes the floor from its caller (card 7, rule in card 6).
  The `webster-reset` run passes none, so the origin-tip containment does not refuse its rewind; it keeps its own origin check and ancestor check (card 12).
  `tent-git-shim-broker`'s handler supplies D6's floor.
- **`gitexec` joins the scope.** The record's package list omits `internal/gitexec`, yet D7 runs every host git "through `internal/gitrepo` methods over `internal/gitexec`" with lym's hooks and overrides, which only `gitexec` applies;
  card 2 adds the one wrapped-run entry the confined handle needs, under tenter's freeze per the record's added entry "Wrapped host-git runs stay under the freeze".
- **No-follow access sits below the packages that need it.** D7's no-follow rule covers locks and transcripts too, so card 7 puts the primitives in `internal/fsx` and the lock forms in `internal/lock`, and card 12 gives `claudeengine` a no-follow audit.
- **`destroy.go` stays on its ratchet.** `PATTERN-file-length` lets the listed `destroy.go` only shrink, while `PATTERN-fabric-boundary` keeps every destructive primitive there.
  Card 7 moves the gate's read-only resolvers to `destroygate.go` in the same card that adds the primitives, so the file shrinks, and lowers its entry; no later card adds to `destroy.go`, and card 8 swaps the merge reset's runner through the registry in `init` instead.
- **One policy, one handle pair.** `HostGit` holds the confined handle for every read and write of the worktree and its index, and the common-dir handle for every ref update and commit object; the records side of a merge runs as today (D11), but for the files a host run opens without following a link, the linked git files it refuses first, the reflogs the runner creates none of (card 13) and the merge-source fetch, which a host merge-in runs on the common dir alone (card 8).
- **The new tenting code** goes in `internal/tenting/hostgit.go`, since `tenting.go` stands at 986 of the 1000-line cap.
- **Shared tenter test steps** live in `internal/testkit/lymbin` (card 7), the one kit that may build lym and start it, used by the tier1 tests of cards 7, 8 and 12 and the tier2 test of card 17; approval runs on a pseudo-terminal from `ptykit`, so the tier1 tests need no tmux.
- **Per-hub directories are hashed from the hub path.** D7 names `lym-host`'s and `tenter-git`'s per-hub directories "by the hub's anchor hash as reed's per-anchor directories are":
  the hub's anchor is the hub's own path, which every worktree of the hub resolves to the same value, so `standalonestate.Hash8(hubPath)` names them as reed's `Hash8(anchorPath)` names a worktree's (cards 1, 5, 7).
- **The per-operation log line is the host runner's.** Per the record's added entry "The host runner logs each operation", `lym loom broker-run` writes the one line naming caller, operation and outcome (card 13);
  the daemon only spawns that detached runner and never sees the outcome.
- **A tented `MergeTree`'s private object directory** comes from `lymtemp.MkdirTemp`, not a bare directory in TMPDIR: `PATTERN-lym-files`' Temp root rule makes `lymtemp` the only temp maker, and inside a tent its run directory sits beside the session directory under the same `lym_temp` grant (card 4).
- **Tier0 budget.** The new and widened tier0 tests add about 1.3 seconds to one tier0 run: card 5 0.3, card 6 0.1, card 9 0.1, card 10 0.1, card 11 0.2, card 14 0.5; within the plan's 60 seconds.

## PATTERN changes

- `PATTERN-tent-exits` — changes: Reaching outside from a tent: network only via tenter's proxy, routes holding credentials; no lym credential readable but one an older lym writes mid-session; Slack within creel's daily budget, no mail to untented strands; no GitHub write but the host's `webster-reset` push. (test)
- `PATTERN-lym-files` — changes: Placing a file, temp dir, lock or link: tracked under `_lym`; cache under `.lym`; machine-wide and session-unreachable worktree state under the user state dir; named only by `lymdirs`; temp via `lymtemp` bar host stage dirs in `lym-host`; locks via `lock`, links via `fslink`. (test)
- `PATTERN-strand-broker` — changes: No request carries a key, a command line, an argv or an environment, or caller text bar what its kind states: fabric-merge's step and merge-stage's paths, checked against facts read on the host. None starts an orchestrator.
