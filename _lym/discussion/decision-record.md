## Goal

Drop the tent's code-store write grants and refuse a tent that can still write it

Takes: From `tent-git-host-runs` and `tent-git-shim-broker`: every in-tent code-store write already routed to the host or refused, the shim directory and its `lymdirs` name, and the host-git policy's `tenter-git` config directory. A tenter version whose `cli/testdata/lym-agent/grants.yaml` holds D8's grant change: the parent asks the tenter hub's orch for it before this part starts, since a darn run has no Weave row for Open risk D8 to wait on.
Delivers: D8: `internal/tenting/agentpolicy/grants.yaml` without `git-objects`, `git-refs` and `git-logs`, with `git_shim_dir` granted `[read, exec]` and its header and git grants' comment rewritten, and the `go.mod` bump to the matching tenter version. D9: `tentGuards` probing the code store's `objects`, `refs` and `logs`, the shim directory and the host-git policy's config directory, and a tented prime launch or revival refused before tenter starts. D11: the `closed-area` board note naming Bolt's common dir grants. `PATTERN-tent-git-writes` (new) and the git request section of `PATTERN-strand-broker`, the split's docs as a whole.
Exports: The `git_shim_dir` placeholder (filled by the tented start in `shuttleengine`, which `tent-git-shim-broker` builds). The prime refusal (caller: the tented launch and revival in `shuttleengine`, in this part).

## Scope

The part changes these packages:

- internal/tenting (about 180 changed lines)
- internal/tenting/agentpolicy (about 30 changed lines)
- . (about 4 changed lines)
- internal/shuttleengine (about 200 changed lines)
- pattern (about 320 changed lines)

## Decisions

### D8 — The grants

`internal/tenting/agentpolicy/grants.yaml` drops the `git-objects`, `git-refs` and `git-logs` grants, so the code store's common dir is read-only inside the tent;
the worktree's own admin dir keeps `[read, write]`, so the index and HEAD stay the session's.
It gains the `git_shim_dir` placeholder and its `[read, exec]` grant, and its header's list of what a session can still reach drops the code store's refs and objects and keeps the records store's.
The policy must parse to the same policy as tenter's `cli/testdata/lym-agent/grants.yaml` at the tenter version `go.mod` requires (`TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting/agentpolicy_test.go`),
so the change lands with a `go.mod` bump to a tenter version whose test data holds the same change.
In the prime, `tenting` fills `git_dir` with the checkout's git dir, which there is the common dir itself,
so the `git-dir` grant writes the code store's `objects`, `refs` and `logs`, and the dropped grants close them in linked worktrees alone.
Under tenter's `namespaces` layer the policy's `git-commondir` pin, `missing: refuse`, refuses a tented prime start today, since a prime's git dir holds no `commondir`
(tenter README, Read-only paths; not run against a prime);
without that layer the pin mounts nothing; on either host D9 refuses a tented prime launch before tenter starts.
The operator copies the new policy into `_tenter/` and approves it with `lym tenter approve` from a host shell; no lym program writes `_tenter/`.

Rationale: the grant is the backstop the entry asks for; Landlock refuses a write under a `[read]` grant whatever program makes it.

### D9 — The start check

The tent check run at each launch, revival and code-run confinement, `tentGuards` in `internal/shuttleengine/tenterreach.go`, probes the code store's `objects`, `refs` and `logs`, the shim directory and the host-git policy's config directory (D7) for writing.
A tent that can write any of them refuses the start, naming the way forward: copy the shipped agent policy into `_tenter/` and run `lym tenter approve` from a host shell,
since the agent policy's grants are what reach them.
A tented launch or revival in the prime is refused before tenter starts, whatever the host's layers, since there the `git-dir` grant covers the common dir (D8) and re-approving clears nothing:
the refusal says the prime's git dir is the code store's common dir and names the way forward, the prime's work from a host shell or with `shuttle.tenting` off.
On a host whose kernel cannot enforce the tent, where tenter's check reports its `not enforced` line, neither the probes nor the prime refusal refuse a start
(operator, 2026-12-13: lym runs as normal on a machine without Landlock).

Rationale: an approved policy older than this change would leave the backstop silently missing.
Tenting is off by default and on only for the trial hub `lyt`, so a refusal until the operator re-approves stops no hub that runs today.

### D11 — The records store's writes

The run files a board note in the project `closed-area`, titled to route a tented session's records and board git writes through the broker,
naming Bolt's common dir's `objects`, `refs` and `logs` grants as the gap D8 leaves.

Rationale: in-tent lym writes that store daily, so closing it routes lym's own verbs, a design of its own.

### Added after Discussion (parent, 2026-12-14): Wait for T2 before the tenter v0.6.0 bump

Decision: Option B: this run lands after tent-prime-claude-settings-read (T2), which brings tenter v0.5.1 with f13f2ab's hub_dir placeholder and grant and its fill in tenting. This run takes none of T2's change; once T2 lands it merges main and bumps go.mod v0.5.1 -> v0.6.0 on top. The run is held until T2 lands.

Rationale: Narrower reading: A and C widen this run's scope with T2's hub_dir change, which the record and entry do not name; T2 is already writing code.

## Constraints

- `PATTERN-strand-broker`: the broker places the caller by credentials and identity record, never by a name it sends; D5's git request and D10's `fabric-merge` kind carry caller text, which the entry's change in `## PATTERN changes` states.
- `PATTERN-gitrepo-client-boundary`: the host runs git only through `gitexec` and `gitrepo`; lym never runs `git add -f`, which is why D4 refuses `add -f`.
  The shim is lym code that passes the agent's own git through and runs the commit hooks inside the tent, an exception the entry's change in `## PATTERN changes` states.
- `PATTERN-tent-exits`: the github route allows no `git-receive-pack`, so a push from a tent fails today; D4's refusal of `push` changes no exit.
  D10's `webster-reset` has the host push the caller's own branch on a tent's request, the one push a tent requests and the one that can rewind origin's branch, which the entry's change in `## PATTERN changes` states.
- `PATTERN-lym-files`: `lym-host` lies under lym's per-user state directory, and D7's per-stage directories there are an exception to temp via `lymtemp`, which the entry's change in `## PATTERN changes` states.
- `PATTERN-refusal-way-forward`: every shim, broker and `lym fabric` refusal names its way forward.
- `PATTERN-fabric-boundary`: running git on the code store stays in `internal/fabricengine`, in-process:
  the broker's handler and the gated runs call its general verbs on a pair's own branch, with the destructive primitives in `destroy.go`;
  the daemon touches no records store, and fabric gains no knowledge of creel.
- tenter at the pinned version (`v0.3.1-0.20261213122609-6fcfd55c1e04`): a grant's access is a Landlock allow-list of `read`, `write`, `exec`, `ioctl` and `connect`, so dropping a grant takes its writes away; `read_only` mounts need the namespaces layer, so D8 drops grants rather than mounting, and the host-git policy's pins (D7) hold only on a host with that layer.
- git 2.53.0 on the host: a linked worktree keeps HEAD, the index and its own reflog in its admin dir under `<common>/worktrees/<name>`, and writes the common dir's `objects`, `refs` and `logs` on a commit, a stage of new content and a ref-moving reset (the shipped policy's comment on its git grants states the same).

## Auto-mode assumptions

- Code runs get the grants without the shim (D1).
- `stash` is refused in the code store, since `refs/stash` is shared by every worktree of the store (D4).
- `fetch` and `pull` are refused in the code store (D4).
- The shim runs the gating commit hooks inside the tent (D4).
- `commit -a` is a brokered stage, then the hooks, then the commit (D4).
- The prime refuses every brokered operation, having no recorded branch and the common dir as its git dir (D6).
- The host's worktree-touching git runs under a tenter confinement (D7).
- Merge-task steps and Master's report-head reset run on the host as new gated kinds (D10).
- A tented `lym fabric add`, from the orch or a darn writer's bench, refuses rather than reaching the host (D10).
- A tented `MergeTree` writes into a private object directory rather than reaching the host (D10).
- One host-git policy serves every brokered operation, a reset's write on the code store's objects included (D7).
- Ref moves and commits run by plumbing outside the host-git confinement, which confines only index and worktree writes (D7, D10).
- The host-git policy's config directory sits in lym's per-user state directory, and the stage's index copy in the host-private directory `lym-host` under it, which the tent reads and does not write (D7).
- The start check refuses an old approved policy rather than warning (D9).
- The records store goes to a note (D11).

## Open risks

- D8's tenter change is tagged: tenter v0.6.0 (4ba5a78, holding 07fcf84) drops `git-objects`, `git-refs` and `git-logs` from `cli/testdata/lym-agent/grants.yaml`;
  `git_shim_dir` with `[read, exec]` is in since v0.5.0. The run bumps `go.mod` to v0.6.0.
- D9 refuses every tented start on `lyt` from this landing until the operator re-approves `_tenter/`, while `area-trial-lyt` runs its steps;
  the parent decides whether to time the landing with the trial.
- D9 leaves no tented session in the prime: it refuses a tented prime launch before tenter starts.
  If the `lyt` trial runs a prime session inside a tent, the parent decides whether it runs untented before the landing.
- D7's host-git policy may need a matching copy in tenter's test data, as D8's agent policy has; unverified whether tenter's test data must hold a second lym policy.
  If it must, the same tenter request carries it.

## Acceptance criteria

- The tier-1 `TestAgentPolicy_MatchesTenterLymAgentTestData` passes at the bumped tenter version, and a tier-1 test of the shipped policy finds no grant writing the code store's `objects`, `refs` or `logs` and the shim directory granted read and exec only (D8).
- The tier-0 test of the tent check refuses a tent that can write the code store's `refs`, the shim directory or the host-git policy's config directory, with the message naming `_tenter/` and `lym tenter approve`, and refuses a tented launch in the prime before tenter starts, naming the prime's git dir as the code store's common dir and the host shell or `shuttle.tenting` off (D9).
- The tier-0 test of the tent check lets a start go on, unrefused, where tenter's check reports `not enforced` (D9).
- The tier-1 tenter-driven test of the start's grants: under the shipped policy, the real git called by its full path inside a tented start fails to write a ref of the code store, and a write to the worktree's own index succeeds (D8).
- Review: the `closed-area` note D11 names exists on the board, naming Bolt's common dir grants (D11).
- Review: `internal/tenting/agentpolicy/grants.yaml`'s header and its git grants' comment state the code store read-only inside a tent and the records store still writable (D8).
- Review: `pattern/PATTERN-strand-broker.md` gains a section for the git request, its closed operations and the caller text it carries, the `fabric-merge` kind's paths included, and `pattern/PATTERN-tent-git-writes.md` (new) states D1 to D10's rules with the tests that hold them, the `lym claude run` bound included (D1, D3, D4, D5, D6, D7, D9, D10).

## PATTERN changes

- `PATTERN-tent-git-writes` — adds: Writing the code store's git from a tent: only a typed op from lym's git shim via the strand broker, run on the host in the caller's worktree on its own branch above its pushed tip, or a gated lym run; the tent holds no write grant on the store's objects, refs or logs. (test)
- `PATTERN-strand-broker` — changes: Reaching reed's tmux server or code-store git from a tent: via creel's broker, for the caller its pane's identity record names; no keys or command line, caller text only in typed git and merge fields; a tent reaching a tmux socket or writing its guard directories is refused. (test)

## Rulings

<!-- lym:ruling arbiter-r1-849c26 -->
- Ruled by arbiter on 2026-12-14, on finding F4, at round 1 at Code-Bouncer of run tent-git-grants-drop: Option (a): accept that a host without Landlock is still refused, through the pre-existing userStateDir guard; D9's own probes and the prime refusal already step aside there, as the operator decision asks. The fixer rewords the comment of the TestTentReach row ALaunchThatCanWriteTheCodeStoresRefsWithoutLandlockStarts to say it pins only the lift of D9's probes, not a start a real host without Landlock makes. Making such a host start untented stays with the existing board note tenting-na-without-landlock.
<!-- /lym:ruling arbiter-r1-849c26 -->
