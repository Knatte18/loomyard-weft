## Goal

```markdown
## Decision

The operator chose, 2026-12-10: tenter stays a standalone binary, installed on its own, and lym starts it around each agent session it spawns.
Only agents run inside tenter; the orch, the dobby and the gates run as today.
When no `tenter` is on PATH, lym launches the agent without it.

## Why

Mounting tenter as `lym tenter` lets lym reach tenter's processes:
lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) change how `lym tenter` behaves compared with `tenter`,
and lym's package initialisers, such as `internal/logger` opening `LYM_LOG_FILE`, run in tenter's role processes before the restriction.
A separate binary removes both.

## Change

- Remove the `lym tenter` mount and its section in `pattern/PATTERN-cli-cobra.md`.
- Lym looks for `tenter` on PATH and starts each agent session through it, with the agent's worktree as its area.
- With no `tenter` on PATH, lym starts the agent as today.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-10): Every LLM and every gate test run under tenter

Decision: Every LLM session lym starts runs under tenter, the orch and webster included, not only run agents. A gate's test run also runs under tenter, in a confinement with no network. lym's own programs that run no LLM and no code an agent wrote, such as the dobby and creel's daemon, run as today. With no tenter on PATH, everything starts as today.

Rationale: Code an agent wrote must never run unconfined: a test can read secrets and send them out if lym gate test runs it outside tenter. The orch is an LLM that reads agents' text, so an agent could steer an unconfined orch with bypass permissions.

### Added after Discussion (operator, 2026-12-10): A tenting switch chooses tenter, not PATH

Decision: A config key named tenting, off by default, chooses whether lym starts LLM sessions and gate test runs under tenter. It lives in a config module with layers, so a hub turns it on for all its sessions and a single task's worktree turns it on for that task alone, through its local layer. With tenting on and no tenter on PATH, lym starts the session without tenter and warns. With tenting off, everything starts as today, whether or not tenter is installed. Restarting running sessions when the switch changes is not part of this task.

Rationale: The operator wants confinement to be a choice, not a side effect of what is installed, and wants to try it on single test runs inside lym before a whole hub.

### Added after Discussion (parent, 2026-12-10): The gate under tenter: config dir, missing dir, scope, process tags, operator session

Decision: 1. The gate starts tenter with TENTER_CONFIG_DIR set to _tenter-gate/ in the hub's Bolt checkout, named by one constant; never a directory inside a worktree, where an agent could edit its own gate's grants. 2. With tenting on and no gate config dir, the gate runs the tier without tenter and warns once per call, as a missing tenter binary does; lym never writes the dir. 3. Wrap every shell the gate starts locally: each tier command and the hub's build step, in gate test and the red-first checkout, through gaterun.NewShellChild. Farm runs stay as they are. 4. Accepted as a risk: under tenter the per-run LYM_GATE_CHILD_ tag is not kept, so the process cap and the leftover sweep do not see the tier's processes; tenter ends the PID namespace when the tier's shell ends. Record it in the change description. 5. Yes: with tenting on, the operator's own session from lym claude also starts under tenter. Every wrap follows the tenting switch from the decision 'A tenting switch chooses tenter, not PATH', never the presence of tenter on PATH alone.

Rationale: A gate config inside the worktree is writable by the agent whose code it confines. The operator's rule for a missing binary is to warn and go on, and the same holds for a missing config dir. Code an agent wrote must not run unconfined locally, while the farm already isolates its runs. The operator wants every LLM under tenter.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - gate-no-network-unenforced-undocumented (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7a481b -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 1 at Code-Bouncer of run tenter-wraps-each-agent: Option (b). shuttle.tenting is on when any config layer that sets it sets it true, so a worktree's tracked or local layer can turn it on but never turn off a true set lower down. Do it in shuttleengine.LoadConfig: read each layer's file through configengine.LayerFile and OR their tenting values into cfg.Tenting. Shuttle sessions, gatecli.gateConfinement and claudecli.operatorLaunchInTenter all load through it. Keep the key CategoryNone so the local layer can still turn it on. Add a test where the default layer sets true, the local layer sets false, and the load reads true. State the on-only rule in the Tenting doc comment, the template.yaml comment, the gatecli tenting.go comment and the change description, replacing the description's line that a worktree may turn it off.
<!-- /lym:ruling arbiter-r1-7a481b -->

<!-- lym:ruling arbiter-r1-6e45ba -->
- Ruled by arbiter on 2026-12-10, on finding F3, at round 1 at Code-Bouncer of run tenter-wraps-each-agent: Option (a). The gate's tenter policy belongs to the operator. State in internal/gatecli/doc.go's Confinement section, the shuttle template.yaml tenting comment and the docs/overview.md gate paragraph that _tenter-gate/grants.yaml must grant no network access, so a gate's test run has no network. lym does not check the policy.
<!-- /lym:ruling arbiter-r1-6e45ba -->

<!-- lym:ruling parent-7bb209 -->
- Ruled by parent on 2026-12-10, on finding F2: Option (a): keep tenting CategoryNone, open both ways per layer. The operator holds that whoever runs the tool is responsible for working safely, and tenting is off by default; the change description names the openness.
<!-- /lym:ruling parent-7bb209 -->

<!-- lym:ruling parent-d77001 -->
- Ruled by parent on 2026-12-10, on finding F3: Option (a): the gate policy is the operator's. State in internal/gatecli/doc.go's Confinement section, the shuttle template.yaml tenting comment and the docs/overview.md gate paragraph that _tenter-gate/grants.yaml must allow no network access; lym does not check it.
<!-- /lym:ruling parent-d77001 -->
