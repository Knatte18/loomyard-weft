## Goal

```markdown
## What was seen (operator, 2026-12-07)

The trial of the closed area on the sandbox hub `lyt` stopped at its first step.
Inside the area the pane's bash is denied `~/.bashrc`, and `lym claude login B` exits with Claude's print-mode error,
although lym passes no `--print`.
The operator judged that the area is not thought through: much of what lym runs needs things outside the area.
Fixing one denial at a time would find the next only at the next manual step.

Operator decision (2026-12-07): survey the whole trial first, then hold one design round with the operator,
then make one combined fix.

## Work

- Walk every step of a hub's life inside a closed area, each as a tmux-tier test written for this study:
  attach to the prime, the pane's shell and its rc files, `lym claude login <account>`, `lym beam start`,
  one darn run on a fixture task, its landing, a push to a local bare remote, a Slack post against a local stand-in,
  and a gate call to a local farm.
- Run each step once inside the area, with Landlock in a mode that logs a denial and lets the step go on where it can,
  or else by stepping past each denial in turn.
  Run the whole walk 2 times, 2 walks in all; no other runs.
- Log every denied access: path or resource, the right asked for, the process that asked, and the step it broke.
- Log every need outside the area that a step has even when nothing is denied:
  binaries on PATH, the user's home and its dotfiles, `/dev/tty` and other devices, sockets, the session bus,
  git and ssh config, Claude's config and account folders, network endpoints, and the processes the supervisor starts.
- Read `internal/areaengine/ruleset.go` and the supervisor's code, and say for each need whether the area should grant it,
  whether the supervisor outside should do the work for the area, or whether lym should stop needing it.

## Report

The report under `docs/research/` holds the table of every denial and outside need, grouped by step,
with the choice above for each, and names the design questions the operator must answer.
It changes no code outside its test files and report.
Tasks `area-shell-bashrc` and `area-claude-login-print` wait in draft for the fix that follows the design round.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): Walk runner

Decision: The writer runs each walk itself from its worktree with lym gate test --tier 3 --host local ./internal/areacli -- -run TestAreaSurveyWalk

Rationale: The entry names no runner; a local call keeps the farm out

### Added after Discussion (parent, 2026-12-07): Walk tier

Decision: The walk test is tier3, run by hand only, never by a gate

Rationale: Under strace it is far over the package budget, writes study data, and launches the real claude binary; the operator approved this survey, which covers running it

### Added after Discussion (parent, 2026-12-07): Real claude at login

Decision: The login step launches the real claude binary in both walks and stops at its login screen; no login is completed and no model turn runs

Rationale: Only the real binary shows why Claude reads stdin as no terminal in the area; stopping at the login screen bills nothing

### Added after Discussion (parent, 2026-12-07): Shakedown calls

Decision: Up to 6 shakedown calls with the area off, no Landlock and no strace, to debug the rig; they are not reported as walk data. Then exactly 2 walks in the area; a walk that dies from a rig bug still counts

Rationale: The entry caps the walks at 2 and a new rig needs debugging; 6 is the narrower bound

### Added after Discussion (parent, 2026-12-07): Slack step

Decision: The relay gets HTTPS_PROXY pointing at a local CONNECT proxy the test runs, which records the host and port asked for and refuses; no message reaches Slack

Rationale: The Slack base URL is fixed and the entry allows no production change

### Added after Discussion (parent, 2026-12-07): No further walk call

Decision: Write the report from walks 1 and 2 now. Name as not observed: the darn run, its landing and push inside the area, and the writer's verbs in a narrowed session, with the cause (fresh rig user: machine.lock denial, no machine id, prime not claimed). Propose the prior host-side lym beam start and stop as the setup for a later driver-profile trial.

Rationale: The run has already run long; full autonomy takes the narrower reading; a further walk is new trial work for the driver profile, not this research run.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - third-walk-against-two-walk-cap (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-9aa0d1 -->
- Ruled by parent on 2026-12-07, on finding F2: Accept the disclosed third, partial walk as it stands: the report states it and keeps its records out of the tables, so no result rests on it.
<!-- /lym:ruling parent-9aa0d1 -->

<!-- lym:ruling arbiter-r1-f22262 -->
- Ruled by arbiter on 2026-12-07, on finding F2, at round 1 at Code-Bouncer of run area-outside-needs-survey: Accepted as a gap: the third, partial walk was a runner restart nobody intended, it was stopped at darn-run, the report says it happened and keeps its records out of the tables, and no change to the diff can undo it; the report and the code stay as they are.
<!-- /lym:ruling arbiter-r1-f22262 -->

<!-- lym:ruling arbiter-r2-e59353 -->
- Ruled by arbiter on 2026-12-07, on finding F1, at round 2 at Code-Bouncer of run area-outside-needs-survey: Keep the gap as accepted by rulings parent-9aa0d1 and arbiter-r1-f22262. The third, partial walk was a runner restart nobody intended and was stopped at darn-run. The report says it happened and keeps its records out of the tables, so the report and the code stay as they are.
<!-- /lym:ruling arbiter-r2-e59353 -->
