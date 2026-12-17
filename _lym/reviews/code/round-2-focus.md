---
round: 2
focus:
  - "An API-error stall can end a run as OutcomeAPIError after boundAPIErrorStall (internal/shuttleengine/apierrorretry.go), including for specs with no APIErrorRetries such as seatSpec in internal/seatengine/prompt.go. Follow that outcome through every producer that awaits a session (internal/shedadapters multillm.go mapOutcome and writerExit, burlerreview.go, burlerfix.go, bouncer.go; internal/burlerengine; internal/websterengine/runlevel.go): does each halt it as a transient stop, and does a rejected model still read as a plain failure?"
  - "In retryAPIError and boundAPIErrorStall (internal/shuttleengine/apierrorretry.go), trace the life of a stall: a re-send that revives the session followed much later by another API error, a re-send that fails quickly, a send that never delivers, and a new Wait over an already re-sent stall. Is each bounded, and is any healthy session ended?"
  - "Which time does the stall bound in internal/shuttleengine/apierrorretry.go count, compared with what observePause keeps out of the run deadline (pauses, machine sleep, usage-limit and gate waits)?"
  - "When is the usage limit read for an API-error turn end, relative to when the transcript marker can land (see the sessionShadow comment in internal/shuttleengine/waitshadow.go)? Can a usage-limited session still be re-sent or ended?"
  - "In the zero-retries path of retryAPIError, what happens to a run whose output files all exist, with and without a gate?"
  - "Do the comments in internal/shuttleengine (apierrorretry.go, engine.go, run.go, doc.go) and internal/sheddriver/agentshuttle.go, the passage on api-error ends in docs/overview.md, and _lym/landing/summary.md agree with what the diff now does?"
---

The entries follow the places the change's effects reach: the new end's callers, the stall bound's own state and timing, and the text that describes them.
