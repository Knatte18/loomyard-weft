---
round: 1
focus:
  - "Coverage of an in-process pass's network calls: trace everything RunPassInProcess reaches (verdict reads, catch-up, hand-over, re-adopt, reconcile, teardown, landing, board and Bolt writes, githubclient requests) and settle which git or GitHub calls still go out without the pass's carried gate, for instance through gitrepo.New, a non-Context gitexec function, a request without the pass's context, or context.Background() as in hubCodeTipDeps."
  - "The callers that still use the process-wide pauserecord.Admit or Network (several fabricengine lock paths, gitexec/hostgate.go): settle which of them an in-process pass can reach, and whether a call there can wait at a carried gate, or go out unmarked, while a lock other processes wait on is held."
  - "Cancel of a held pass: follow the error returned by a wait that the pass's context ends (NetworkContext, AdmitContext, gitexec, githubclient, gitrepo) through each caller, and settle whether it is classified correctly (unreachable origin, owed push, skip, retry) and whether locks and markers are released."
  - "Context lifetime and capture order: settle whether every seam that reads c.networkContext() does so after gateNetworkCalls has set the gate, or lazily, including the values wireCatchUpSeams and armAt capture, and every entry path of an in-process pass."
  - "Gate sharing and admissions: settle whether the carried gate's admission count, slug and markers behave correctly against the dobby's ungated calls and concurrent passes, and whether the gate built by PassGate has the exemptions a run's own process would have (strand, ExemptAll, Defer)."
  - "Loosened checks and tests: settle whether the edits to tierpurity_test.go bannedTokens and gitrepoboundary_test.go, and the removal of RunWithin, still ban and count everything they did before, and whether tests cover the changed pass wiring rather than only pauserecord itself."
---

Seed focus for round 1, drawn from the decision record's Idea section and the committed diff. No findings are asserted.
