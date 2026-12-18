## Goal

```markdown
tenter v0.10.0's runNamespacesProbe (cli/namespace_linux.go) mounts its own binary by the path /proc/self/exe gives. Once an install renames a new lym over the running binary, that path reads "<path> (deleted)" and cannot be mounted. A start under way then reports an enforced namespaces layer as missing.
lym now starts tenter again for the check starts and the git runner (internal/tenting StartThroughReplacement). A session's own start in a pane, launched or revived through Confinement.Argv in internal/claudecli/machine.go, can still be refused in that window.
Either make the probe independent of the binary's path in the tenter module, for example by mounting through /proc/self/exe or an fd to the open binary, or route pane starts through the same retry. Arbiter ruling on F1 of task tenting-approved-policy-refused.

The arbiter of run tenting-approved-policy-refused left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: The gap is accepted. Starting tenter again in the starts lym waits on, when its binary was replaced during the start, meets the Goal's "fix that cause" for the brokered commit within this repository. The probe's dependence on the binary's path, which also exposes pane launches and revivals, is left to the follow-up.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): The probe fix goes to the tenter hub

Decision: Take the Goal's first fix: runNamespacesProbe in the tenter module stops depending on the binary's path. That change belongs to the tenter hub (ten), which the orch hands it to; this run edits no tenter worktree and adds no pane-start retry or stderr pipe. The run makes no code change here and ends with a stop report naming the tenter fix; the go.mod bump to the fixed tenter release is a later task of this board.

Rationale: The narrower reading: (b) would edit another hub's repository from this run, and (c) changes the stderr of every interactive session for a cause whose sound fix is in tenter.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
