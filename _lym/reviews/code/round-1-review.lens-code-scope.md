```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff's changes to the board entry's goal points. The record has no `Added after Discussion` entries.

**Goal points**
- G1: drop the two push sentences from both `edit-directive.md` files and say that lym pushes the commits.
- G2: refuse `git push` in a run's sessions through a `shellguard` row that reuses the reading in `publish.go`; the refusal says lym pushes by itself.
- G3: leave the orch and the operator's own shell as they are.
- G4: install no git hook.
- G5: find any run role whose stencil needs a push, and give it a lym push that runs the check.

**Changes, each traced**
1. Both `edit-directive.md` files: G1. The `internal/editdirective/doc.go` edit is forced by it.
2. `push.go`, `SwitchDenyPush`, and the switch maps, inputs and tests of both engines: G2.
3. `gitSubcommandIn` split out of `gitCommitCommandIn`, and the push alternative moved out of `publish.go` with its steer, comments and test rows: G2 (the reuse it asks for). `DenyPublish` sessions keep the push refusal through the new row, since neither launch spec sets `AllowPush` (`internal/landingshed/prsession.go:160`, `internal/samplerengine/spec.go:88`).
4. `guardSwitches` in place of three positional bools, and the test call sites: forced by G2, which adds a fourth switch.
5. `AllowPush` on `Spec`, and `orchSpec` setting it with its test: G3.
6. `lym shuttle run` setting `AllowPush`: **none**, see S1.
7. Row on by default, so also in sessions outside a run (`lym shuttle agent`, intake, triage, tidy): a wider reach than G2's "sessions of a run". I raise no finding. G3 exempts only the orch and the operator's own shell, and the operator agent's stencil already says "Never push a branch" (`contracts/stencils/operatoragent/operatoragent-template-start.md:48`).
8. Driver guide's remote branch delete moved to `lym fabric cleanup --remote`, and the first `PATTERN-fabric-boundary.md` hunk: G5. The guide was the one role text with a raw push, and an existing lym verb replaces it.
9. `burler-cluster-fan.md` and `burler-fix-self-check.md`: forced by G2, since the row refuses a push between throwaway repositories too.
10. `landing-template-ahead-align.md` and `landing-template-fixer.md`: forced by G1, since the passage they referred to no longer permits a push.
11. `norecoverydeny_test.go`, `PATTERN-refusal-way-forward.md` and the help text in `internal/loomcli/pusher.go`: forced by G2, since the row's `Forms` entry feeds that scan.
12. `docs/overview.md`, `shellguard/doc.go`, `claudeengine/doc.go` and the second `PATTERN-fabric-boundary.md` hunk: forced by G2. The sentence there on `lym shuttle run` belongs to change 6.

**Goal points, each built**
- G1: change 1.
- G2: changes 2, 3 and 4.
- G3: change 5 for the orch. The operator's shell is untouched.
- G4: no change installs a git hook.
- G5: change 8. The PR reviewer already has lym push its commits (`contracts/stencils/landing/landing-template-pr-review.md:42`).

**Findings**

S1
- Severity: MEDIUM
- Class: scope
- Location: `internal/shuttlecli/run.go:166`
- Summary: `lym shuttle run` sets `AllowPush` for every session it starts, an exemption the board entry does not license.
- Evidence:
  - G3 exempts only the orch and the operator's own shell. A session started by `lym shuttle run` is an agent, not the operator's shell.
  - The verb is also started by agents. `contracts/specs/rewrite-coordinator-spec.md:43` has a coordinator agent start each lead with it through its shell tool, so every lead may push raw. I did not establish whether a coordinator runs as part of a loom run.
  - I saw no caller check in the `RunE` body I read (`internal/shuttlecli/run.go:97-205`), so a guarded agent could start an unguarded session. I did not read the verb's pre-run.
  - The reason in the comment at `run.go:162`, that lym may never push that worktree's commits, is the writer's own and is not in the entry.
- Fix direction: drop `AllowPush` there, along with its mentions in `pattern/PATTERN-fabric-boundary.md` and `internal/shuttleengine/spec.go`. Otherwise set it only when the caller is not an agent's session.

**Tool calls**
- One Bash call: read `contracts/specs/rewrite-coordinator-spec.md` lines 1-75 and searched for the callers of `operatoragent.SessionSpec`, `HandWrittenPrompt` and `AllowPush`. My context held only one grep line of that spec and did not show which verb starts the operator agent.

I created no throwaway repository.
