## Goal

```markdown
## What was seen

lym's area builds tenter's ruleset from the hub's geometry plus `area-<hub key>.grants.yaml` in the user's lym config dir (`internal/areaengine/doc.go`).
The grants file is machine-local, so a hub's confinement does not follow it to another machine.

## How lym runs tenter (built in c8d19684a)

- The layered switch `shuttle.tenting`, off by default, decides whether lym confines; a `tenter` on PATH never turns it on.
- While it is on, every LLM session a shuttle runner starts, the orch's included, runs inside the standalone `tenter` on PATH,
  and so do `lym claude run` and `lym claude login`.
  With the switch on and no `tenter` found, each warns and starts unconfined.
- Each local gate tier command and build step runs inside tenter too, with `TENTER_CONFIG_DIR` set to `_tenter-gate/` in the hub's Bolt checkout;
  farm runs are not wrapped.
- lym's programs that run no LLM and no agent-written code, such as the dobby and creel's daemon, run outside it, and lym never wraps itself.
- Sessions get no `TENTER_CONFIG_DIR` yet, so tenter falls back to its own default; setting it is this task's work.
- The approval, `tenter approve`, refuses to run confined, so an agent can never approve its own config.

## The layout (operator, 2026-12-09 and 2026-12-10)

tenter's side, owned by the tenter hub:

- tenter reads its config from the directory `TENTER_CONFIG_DIR` names.
- Without the variable, tenter takes `_tenter/` at the git root of the directory it is started from,
  or in that directory itself outside a repository.
- tenter mounts the config directory read-only inside the confinement;
  config is edited outside tenter, and tenter's approval of a changed policy catches config that arrives by a pull.
- One directory applies; tenter never merges several.

lym's side, this task:

- Every agent of the hub, the orch included, reads the same config (operator, 2026-12-10):
  lym sets `TENTER_CONFIG_DIR` at every agent start to the one `_tenter/` directory in the hub's Bolt checkout.
  No worktree, task or role gets a directory of its own.
- The gate's tenter wrapping and its `_tenter-gate/` stay as c8d19684a built them; this task leaves the gate alone.
- `_tenter/` lies outside every worktree, so no git work in a task worktree touches it,
  and it follows the hub to other machines through Bolt's git.
- Because lym always sets the variable, an agent started at an anchor below the worktree root gets the same config,
  and a `_tenter/` in the code repository is ignored under lym.
- What is machine-specific, such as worktree, Bolt and git common dir paths, lym passes at each agent start, never through the directory.
  What is the same for the hub moves from the local grants file into `_tenter/`.
  A value passed at a start only fills a placeholder `_tenter/` declares, and tenter validates it;
  it never adds a grant of its own.
- lym's config module stays lym's own; tenter never loads it.

## Who changes `_tenter/` (operator, 2026-12-09)

- lym and every agent it runs, the orch included, may read `_tenter/` and never write it.
  An agent may help the operator work out what the config should hold, as a draft in `.scratch/` or in chat.
- The operator makes every edit by hand, from their own terminal outside tenter, and commits it to Bolt.
  lym gets no verb that writes `_tenter/`, and no lym program, dobby included, writes it.
- The order is: edit, commit, approve; every later agent start reads the approved config.
- A changed config is never approved unattended:
  tenter refuses to start on a config whose hash the operator has not approved from outside tenter,
  and lym reports that refusal as a stop that waits for the operator.
  This approval is the lock that matters, since an agent that can write Bolt's git could commit a change to `_tenter/` without touching its files.
- The approval shows the diff against the last approved content and the commits that changed `_tenter/` since,
  and stores the approved content, not only its hash.
- The approval store is per machine and lies outside every write grant of every confinement.
- A Bolt pull that brings in a change to `_tenter/` is detected, and lym stops cleanly with the approval as the way forward.

## Bolt's git inside the confinement (operator, 2026-12-09)

An agent that can write Bolt's `.git/hooks` or `.git/config` can plant code that runs unconfined
when the operator commits `_tenter/` from a host shell, or when lym's own unconfined programs run git in Bolt.

- Bolt's `.git/hooks` and `.git/config` are read-only inside every agent's confinement.
- The approval reads the files in `_tenter/` directly, never through git.

## A kernel that cannot enforce the config (operator, 2026-12-09)

The user of the tool is responsible for working safely; lym offers what is needed and never decides for them.

- tenter reports what it can enforce on the running kernel, such as a missing Landlock, too low an ABI or no mount namespace.
  On stock Ubuntu, AppArmor blocks unprivileged user namespaces, so the network namespace can be missing.
- The approval binds the config's hash together with tenter's enforcement report.
  An agent start whose report matches the approved one goes on unconfined where enforcement is missing,
  and lym warns once per start, on its status bar and by mail to the orch, naming what is not enforced.
  A layer that was enforced at approval and is missing now needs a new approval before the start goes on.
- The seccomp filter never drops: a start that cannot install it refuses.
- `required: true` in `_tenter/` makes tenter refuse to start on any missing layer instead,
  and lym reports the refusal as a stop that waits for the operator.
  The flag exists for those who want it; the operator does not expect to turn it on.

## Restart running sessions when the switch changes (operator, 2026-12-10)

Today a change of `shuttle.tenting` applies only to LLM sessions started after it.

- When `shuttle.tenting` turns on, lym stops each running LLM session that runs without tenter, the orch included,
  and starts it again under tenter with `--resume <session id>`.
- When it turns off, lym does the same the other way.
- A session in the middle of a turn is restarted only once the turn ends.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-10): Keep the session restart on a tenting switch change in this run

Decision: Build the restart of running LLM sessions, the orch's included, with --resume when shuttle.tenting changes, waiting for each turn to end, in this run as the record's section states; do not move it to a note.

Rationale: The operator stated the section on 2026-12-10 and the decision record holds it; the run's solid profile covers its size and risk, and the hub has capacity to favour completeness over a split.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - bolt-pull-tenter-change-not-detected (class scope, severity MEDIUM, open in rounds 1, 2)
  - hub-wide-grants-move-to-tenter-unaddressed (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-9cd3e7 -->
- Ruled by arbiter on 2026-12-10, on finding F8, at round 1 at Code-Bouncer of run tenter-config-dir-in-bolt: The move of hub-wide config into _tenter/ is the operator's hand edit of _tenter/, which lym never writes; the closed area keeps building its rules from its own machine-local area-<hub key>.grants.yaml, and this run adds no areaengine change.
  Follow-up work outside the run, filed as the board note tenter-config-di-followup-9cd3e7 (Decide whether the closed area reads its hub-wide grants from Bolt).
<!-- /lym:ruling arbiter-r1-9cd3e7 -->

<!-- lym:ruling arbiter-r2-63f707 -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 2 at Code-Bouncer of run tenter-config-dir-in-bolt: The move of hub-wide config into _tenter/ is the operator's hand edit of _tenter/, which lym never writes, as the board entry's "Who changes _tenter/" section settles; the closed area keeps building its rules from its machine-local area-<hub key>.grants.yaml and this run adds no internal/areaengine change, as ruling arbiter-r1-9cd3e7 states.
<!-- /lym:ruling arbiter-r2-63f707 -->

<!-- lym:ruling arbiter-r2-606710 -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 2 at Code-Bouncer of run tenter-config-dir-in-bolt: The gap is accepted for this run; a Bolt pull that changes _tenter/ is caught at the next launch's or restart's tenter check, which refuses and stops with tenter approve as the way forward, and running sessions keep the policy approved at their start; detection at the pull itself is left to follow-up work.
  Follow-up work outside the run, filed as the board note tenter-config-di-followup-606710 (Detect a _tenter/ change at the Bolt pull).
<!-- /lym:ruling arbiter-r2-606710 -->
