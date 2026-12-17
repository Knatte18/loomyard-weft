# tenter namespaces probe survives a replaced binary

`tenting-approved-followup-6eea60` · Task · enhancement, shuttle · draft

Depends on: [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md), [`run-machinery-core`](design-run-machinery-core.md), [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md), [`step-loop-idle-s-followup-bb9e53`](design-step-loop-idle-s-followup-bb9e53.md)

tenter v0.10.0's runNamespacesProbe (cli/namespace_linux.go) mounts its own binary by the path /proc/self/exe gives. Once an install renames a new lym over the running binary, that path reads "<path> (deleted)" and cannot be mounted. A start under way then reports an enforced namespaces layer as missing.
lym now starts tenter again for the check starts and the git runner (internal/tenting StartThroughReplacement). A session's own start in a pane, launched or revived through Confinement.Argv in internal/claudecli/machine.go, can still be refused in that window.
Either make the probe independent of the binary's path in the tenter module, for example by mounting through /proc/self/exe or an fd to the open binary, or route pane starts through the same retry. Arbiter ruling on F1 of task tenting-approved-policy-refused.

The arbiter of run tenting-approved-policy-refused left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: The gap is accepted. Starting tenter again in the starts lym waits on, when its binary was replaced during the start, meets the Goal's "fix that cause" for the brokered commit within this repository. The probe's dependence on the binary's path, which also exposes pane launches and revivals, is left to the follow-up.
