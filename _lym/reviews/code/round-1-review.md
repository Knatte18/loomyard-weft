---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/shuttleengine/codexengine/codexengine.go#readyHome
    summary: "A Codex launch over an agent cache that cannot be resolved, such as a link to itself, fails in Prepare with an unmarked error and no way forward, so the run never reaches the start's refusal and does not halt for the operator"
    fix: "In readyHome, replace the switch after filepath.EvalSymlinks(agentCache) with a plain append of the resolved path when the error is nil, and leave the root out on any error. The start's resolution then checks the same path and refuses it, marked RefusalOperatorApproval. Remove the errors import if nothing else in codexengine.go uses it, and keep the doc comment's line that the cache is added once it exists."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: consistency
    location: internal/tenting/agentpolicy/grants.yaml:156
    summary: "The agent-cache grant's comment says GOTOOLCHAIN=auto runs a toolchain go downloads into the module cache there, while the go row's tent block sets GOTOOLCHAIN=local in every tented start of a Go hub"
    fix: "In lym's copy, replace the comment line that opens GOTOOLCHAIN=auto with one saying that a Go hub's tented start sets GOTOOLCHAIN=local, so go downloads no toolchain there, and end the line before it with a full stop. Change comments only, so TestAgentPolicy_MatchesTenterLymAgentTestData still holds the two copies equal."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: internal/tenting/agentpolicy_hub_linux_test.go#confineTaskStart
    summary: "The hub tests now skip on any missing tenter layer, proc and terminal included, where they skipped on namespaces or landlock alone, and no Loosened-Check trailer names them"
    fix: "On a new commit of this round (no amend), add one Loosened-Check trailer for each of TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree, TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore, TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount, TestAgentPolicy_ATaskSessionRunsTheRmWrapperClaudeCodeWrites and TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser, each saying it skips on any missing layer and naming the cause: the shipped policy sets required: true, and tenter v0.16.0 cli/command.go:573 refuses a start that lacks any layer. Leave the skip as it is."
    origin: handler
  - id: F4
    severity: NIT
    class: consistency
    location: internal/shuttleengine/doc.go:73
    summary: "The sentence on the agent cache opens So is, right after a sentence saying a policy names those directories read-only, so it reads as if the agent cache were read-only too"
    fix: "Replace the line with: The hub's agent cache, one directory per hub under `~/.cache/lym-agent/`, is created when absent too."
    origin: handler
---

The diff builds every decision of the record and every card of the plan, and no change in it is unrequested.
No finding blocks.
I ran no build or test: the verify gate covers them, and the directive names no changed test as left unrun.
`_lym/landing/summary.md` does not exist, so no change description was checked.

### [LOW] A broken agent cache fails a Codex launch without the operator mark

**Location:** `internal/shuttleengine/codexengine/codexengine.go`, `readyHome`.
**Issue:** `createGoCachesAhead` only logs the failed check.
`readyHome` then returns any `EvalSymlinks` error other than not-exist, before `checkTenterStart` runs.
A Claude launch on the same hub gets D4's refusal, which halts the run.
Only a host process can make the per-hub path such a link.

### [LOW] The policy comment describes a toolchain download that no longer happens

**Location:** `internal/tenting/agentpolicy/grants.yaml:156`.
**Issue:** The comment comes from tenter's fixture.
The operator reads this copy before approving it, and `GOTOOLCHAIN=local` in the `go` row's tent block makes the sentence false here.

### [LOW] The widened skip of the hub tests has no trailer

**Location:** `internal/tenting/agentpolicy_hub_linux_test.go`, `confineTaskStart`.
**Issue:** The removed `skipUnenforced` skipped on `namespaces` or `landlock`.
The new skip fires on every layer tenter requires.
Commit 8825d49ae carries a `Loosened-Check:` trailer for the smoke broker test alone.

### [NIT] The package doc reads as if the agent cache were read-only

**Location:** `internal/shuttleengine/doc.go:73`.
**Issue:** "So is the hub's agent cache" follows "A policy names those read-only, and tenter refuses a start without them."
The shipped policy grants the cache read, write and exec.

## Focus verdicts

- **Cache link safety:** a revival resolves again, and a Codex line built by `Prepare` or `OpenLaunch` starts no pane when the resolution refuses. Codex gets the root for a confined launch in a hub once it exists. F1 is the one gap.
- **Callers of the start resolution:** the three run sites carry the operator mark. The operator's own `lym claude` launch reports the refusal and belongs to no run. No approve or check path calls `ForAgent`.
- **Tent settings precedence:** `LineWithEnv` drops each tent name from the caller's list. `Argv` lets a caller entry win, and no current caller passes a tent name. An untented start gets none.
- **PATH:** the shim stays first, a revival takes nothing of the reviving process, and an empty resolved `PATH` leaves a launch on the pane's `"$PATH"` and removes a code run's.
- **Refusal texts:** both patterns match tenter v0.16.0's lines.
- **Policy and npm probe:** the two policy copies differ in comments only, and the probe covers each fnm install.
- **Loosened check and tests:** F3. The two opaque-error rows follow the parent's entry of 2026-12-19.
- **Docs and comments:** F2 and F4. No statement about the machine-wide Go caches is left over.

## Rejected

- An `etc/npmrc` that is a directory gets the credential way forward (code-correctness, NIT): nothing makes a directory of that name, and the start is still refused, naming the path.
- The policy header leaves out that lym creates the tent setting directories (code-affected-set, NIT): the sentence that the tools create their caches inside the cache stays true.
