# Resume a StopFailure usage-limit stall at the limit's reset

`step-loop-idle-s-followup-bb9e53` · Task · enhancement, shuttle, claude · draft

Depends on: [`tenting-shim-only`](design-tenting-shim-only.md), [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md), [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md), [`run-machinery-core`](design-run-machinery-core.md), [`shuttle-run-no-skill-flag`](design-shuttle-run-no-skill-flag.md)

A session whose turn ends on the provider's usage limit reads as idle-stalled with cause api-error. Claude's event parser yields no held turn end from a StopFailure line, so Wait never starts its usage-limit wait for such a stall. The session then stands until the run deadline, and nothing gives it the resume line at the reset.
Start the usage-limit wait from the API-error session signal when the transcript shows a usage limit, so the stall is held until the reset and then re-sent once, as a held turn end's limit already is.
The ruling on finding F9 left this out of the stall-bound change because it widens that change into the usage-limit wait machinery.

The arbiter of run step-loop-idle-stalled-unbounded left this work outside the run when it ruled finding F9 of round 1 at Code-Bouncer: Accept the gap. A usage-limit stall stays out of the API-error stall bound, since no re-send or end before the limit's reset mends it, and the run deadline still bounds it. Keep the code as it is.
