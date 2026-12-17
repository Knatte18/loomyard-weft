---
round: 3
focus:
  - "In internal/shuttleengine/apierrorretry.go (boundAPIErrorStall, retryAPIError): when a re-sent turn ends on a new API error inside the stall bound, when is the usage limit read relative to the tick that reads the turn end's line, and can the run end OutcomeAPIError before the transcript entry that Claude.TurnEndUsageLimited reads has been written (see the sessionShadow comment in internal/shuttleengine/waitshadow.go)? Check also that Spec.APIErrorRetries' doc and the comments at the read agree with the code."
  - "In the same switch of boundAPIErrorStall: for any wait or hold before that read, does every path still end or keep the run as the change states - a quick failure after a re-send, a usage-limited re-sent turn, a paused or slept interval subtracted from the stall time, and a new Wait restoring the stall from RunState.APIErrorResend - and does a test in TestWait_APIErrorRetry pin each behavior the code claims?"
---
