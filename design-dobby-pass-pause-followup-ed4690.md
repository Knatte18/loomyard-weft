# Carry an in-process pass's gate to its Land pull, review fetch, bench archive pushes and gone-pair reconcile

`dobby-pass-pause-followup-ed4690` · Task · enhancement, dobby, batten, landing · draft

Depends on: [`dobby-pass-pause-gate`](design-dobby-pass-pause-gate.md), [`dobby-pass-panic-containment`](design-dobby-pass-panic-containment.md), [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md), [`dobby-pass-gate-remaining-calls`](design-dobby-pass-gate-remaining-calls.md)

The change description's Not covered section lists some network calls of an in-process pass that a pause still neither holds nor marks, and that dobby-pass-gate-remaining-calls does not name.
They are the Land row's pull through Fabric.Pull, which takes the process's admission in lockWeftForReplay; the default-branch fetch of a review's pair; the bench pairs' archive pushes at teardown; and the origin reconcile of a run whose pair is gone.
The dobby-pass-pause-gate run accepted these as a gap, because its board entry names only the carried-gate mechanism and its gitexec, githubclient, gitrepo and fabricengine callers.
Carry the pass's networkContext() into each path. For Fabric.Pull, that means an admission through the options' context with pauserecord.AdmitContext, and handles built with gitrepo.NewContext.
Before starting, check each call's path again, because only the Land pull was checked against the code.

The arbiter of run dobby-pass-pause-gate left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the narrowing as a gap and keep the code as it is. The board task dobby-pass-gate-remaining-calls already carries the pass's board sync, records push, owner pre-flight pull, machine registration and pre-wiring claim, so this run does no further work on F1.
