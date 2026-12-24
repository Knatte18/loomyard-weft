---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/push.go:33
    summary: "A git push on a line after a closed heredoc passes the push row, so an agent that commits with a heredoc message and pushes in the same call sends its commits with no secret check."
    fix: "In internal/shellguard/push.go, append to pushCommandPattern the alternative commitCommandPattern in internal/shellguard/llmcredit.go already has: `|(` + afterClosedHeredocsPattern() + commandWordPrefixPattern + gitSubcommandIn(shellScopes[0], \"push\") + wordEndPattern + `)`. Extend the variable's comment to say it also matches a push at the top level after closed heredocs. Add two rows to the push rows of TestRows_PatternsDenyAndAllow in internal/shellguard/rows_integration_test.go: a git commit -F - with a quoted EOF heredoc message followed by git push on the line after the closing EOF, denied; and a heredoc body that holds the line git push with no command after it, allowed. Unverified: the longer pattern was not run by this review, so the two rows are its proof."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/shuttlecli/run.go:166
    summary: "lym shuttle run sets AllowPush whoever calls it, so a run's own agent, itself refused git push, can start an agent session that may push raw; the board entry exempts only the orch and the operator's own shell."
    fix: "Set AllowPush in internal/shuttlecli/run.go only when the caller is no task session. Add a field for the caller's strand name to shuttleCLI in internal/shuttlecli/cli.go, filled from os.Getenv(agentname.StrandNameEnv) where the parent command's pre-run wires the runner. Allow the push when the name is empty, does not parse, carries no slug, or has the orch role, the test refuseRunSession in internal/claudecli/cli.go makes with agentname.Parse and agentname.RoleOrch; otherwise leave AllowPush false. Rewrite the comment above the spec to give that rule, and say in the verb's Long help that a session started outside a task session may run git push, which passes no check for secret files. Correct the texts that name the exemption without the condition: the push sentence in pattern/PATTERN-fabric-boundary.md and the AllowPush comment in internal/shuttleengine/spec.go. Assert Spec.AllowPush in the existing table of internal/shuttlecli/cli_test.go that checks engine.LastSpec.HandWrittenPrompt, with a row for a task session's strand name set through the new field, since that table's rows run in parallel and cannot use t.Setenv."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/shed/shed-template-driver-guide.md:28
    summary: "The guide sends the driver to lym fabric cleanup --remote, whose kept reason for a branch with unlanded commits says to delete it by hand with a git push the driver's guard refuses."
    fix: "In contracts/stencils/shed/shed-template-driver-guide.md, extend the line under the stranded remote code branch bullet: after `otherwise escalate`, add that a delete by hand the report names for a kept branch is the operator's step, so the driver puts it in the escalation and does not run it. Do not spell the git push command there, since the scan in cmd/lym/norecoverydeny_test.go fails a stencil that names it outside a prohibition. Leave the reason in internal/fabricengine/destroy.go as it is, since the operator reads it too."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/shellguard/push.go:7
    summary: "The refusal and both edit directives tell every guarded session that lym pushes its commits by itself, which is false for a session committing on the prime's code branch, such as an operator's agent there."
    fix: "Say whose commits lym pushes. In steerPushDeny in internal/shellguard/push.go, write that lym pushes a run's commits by itself after it checks them for secret files, so commit and leave the push to lym, and that a commit outside a run is left unpushed and named to the operator. Keep the text free of quotes and backslashes, which the package's init check refuses. Make the same change to the sentence `Commit, and never `git push`: lym pushes your commits by itself, and a shell guard refuses the command.` in contracts/stencils/engine/claude/edit-directive.md and contracts/stencils/engine/codex/edit-directive.md, keeping `never` directly before `git push`, which the scan in cmd/lym/norecoverydeny_test.go needs."
---

The diff makes the change the board entry asks for: both edit directives drop the push permission, a `push` row refuses the command on both engines, the orch keeps its push, and no git hook is installed.
No finding is blocking.
I ran no gate or test; F1 rests on a pattern run by the code-correctness fork and on my reading of the code.

### [MEDIUM] A push after a closed heredoc passes the guard

**Location:** internal/shellguard/push.go:33
**Issue:** `pushCommandPattern` is built from `commandRowPattern` alone, and `commandPositionPattern`'s comment says it "sees nothing after a heredoc operator's line".
So `git commit -F - <<'EOF'`, a message, `EOF` and then `git push` on the next line is let through.
The fork ran the equivalent pattern with GNU grep against such a payload and it did not match, while the same push on the operator's own line did.
This is an ordinary way to commit and push in one call, not an evasion, and the row's comment does not list it among the forms that pass.
`commitCommandPattern` in `internal/shellguard/llmcredit.go` already closes the same gap for `git commit`.

### [MEDIUM] `lym shuttle run` hands a run's agent a session that may push

**Location:** internal/shuttlecli/run.go:166
**Issue:** The verb sets `AllowPush: true` unconditionally, and neither its pre-run nor its body checks who calls it.
`contracts/specs/rewrite-coordinator-spec.md` has a coordinating agent start its leads with this verb through its shell tool, and `docs/overview.md:1113` calls that coordinator a sampler task's agent.
The sampler's own session gets the push row, but each lead it starts does not.
The entry's aim is to take the push from a run's agents, and it leaves only the orch and the operator's own shell as they are.
The operator's use of the verb in a worktree lym never pushes is a fair reason for the exemption there, so the fix keeps it for that caller.
This also covers the affected-set fork's note that the verb's help does not mention the exemption.

### [LOW] The cleanup report names a command the driver may not run

**Location:** contracts/stencils/shed/shed-template-driver-guide.md:28
**Issue:** For a branch with unlanded commits, `checkUnlandedRemoteTip` (`internal/fabricengine/destroy.go:683`) returns a reason ending "if the work is disposable, delete it by hand with: git push %s --delete %s".
`remoteWarpKeptReason` puts that reason in the report the guide now tells the driver to read.
The guide says to escalate in that case, so the driver reads two instructions that disagree, and its guard refuses the second.

### [LOW] "lym pushes your commits by itself" does not hold everywhere the guard runs

**Location:** internal/shellguard/push.go:7
**Issue:** The row is installed in every launch that does not set `AllowPush`, which includes the operator's own agent (`internal/operatoragent/spec.go`), whose prompt also renders the edit directive and lets it commit when the operator says so.
The pair push leaves the prime's code branch unpushed (`internal/fabriccore/failedpush.go`, `CodeDivergedWayForward`), and `internal/runpusher/doc.go` describes the prime's code branch as a target only for landings.
An agent that commits there is told the push will happen, and nobody learns that the commit stays local.

## Focus questions settled

- **Who carries `AllowPush`:** only `orchSpec` and `lym shuttle run`.
  The orch's fresh start and its resume both build through `orchSpec` (`internal/orchcli/start.go:894`, `:911`), and the relaunch, crash-resume and re-prompt paths copy the spec whole, so a resumed orch keeps the exemption.
  None of the other launch specs I read needs a push.
- **The `lym shuttle run` exemption:** F2.
- **Roles that need a push:** the driver guide's remote delete was the only raw push step I found in the stencils, specs and plugin skills.
  `lym fabric cleanup --remote` replaces it.
  The pull request reviewer's commits are pushed by lym (`landing-template-pr-review.md:42`), and the push in `contracts/orchrole/role-beams.md:184` is the orch's own.
- **Driver guide:** the recovery works as written for a branch whose work is landed or that carries no commits of its own.
  The driver passes the role guard for `--apply`, and the verb keeps the default branch, checked-out branches, open pull request heads and unlanded work.
  A branch it keeps is escalated, with the snag in F3.
  `PATTERN-fabric-boundary` agrees with the guide that the raw exception is local only.
- **`pushCommandPattern` and `gitSubcommandIn`:** the amend and LLM-credit rows get the same pattern text as before.
  The publish row lost only its push alternative, and both sessions with that row get the push row too.
  The gap is F1.
- **Claims that lym pushes by itself:** F4.
  A review fork's push between throwaway repositories is refused, and its instructions now name `git fetch`.
- **Tests:** by reading, the changed tests would fail if the push row were missing, installed for an exempt launch or unannounced.
  I found no loosened assertion: the higher entry counts match the added row.
  Nothing pins the `lym shuttle run` exemption, which F2's fix covers.

## Rejected

- `internal/burlerengine/cluster.go` still admits a fork's push between throwaway repositories: the audit is a second check after the guard, and the guard refuses the push first, so the two do not conflict.
- The guide no longer asks for a `branch_pushed` entry before the remote delete: the verb now holds the limits, and it refuses unlanded work and leases the delete on the tip it read.
- The row also reaches sessions outside a run, such as intake and triage: the entry exempts only the orch and the operator's own shell, and I found no push step in those roles' stencils.
- `git -C push status` is falsely denied: the old publish pattern did the same, and the case is contrived.
