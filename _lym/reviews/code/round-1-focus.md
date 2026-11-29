---
round: 1
focus:
  - "internal/dobbyengine/pauselift.go, nextPauseEpisode and handedBackByPause: walk every branch (no previous episode, a stretch keeping an earlier lift's hand-back, a stop equal to Before, a stop first seen while covered, several stops under one stretch, a HandBack already stored in the dobby state record). Does each end with a hand-back exactly where the amended board entry asks for one, and do the doc comments and package doc match that?"
  - "The mark's path from childSpawnError (internal/battencli/wire.go) to batten's persisted status: trace every caller and every layer between them (battenshed's InnerRun, retries, error re-wrapping, outcome conversion, a halt through WriteFailedStop, a later rewrite of the same failed status). Does RefusalPause reach the refusal field and survive until the dobby reads it, on both the start and the resume child spawn, and does a test hold the path through to RunView.PauseRefusal in internal/battencli/dobbyreads.go?"
  - "internal/loomcli/ownercheck.go, refuseRestart: can refuseCovered return an error for any reason other than a live covering pause, and if so what does the kind `paused` then cause downstream? Also, is every route by which a covering pause refuses or halts a batten step either marked or rightly left unmarked, including the case summary.md lists under `To check by hand`?"
  - "The new status field `refusal`: check every writer of shedengine.Status for whether it clears or carries the field, as the doc comments claim. Check every reader, copier or renderer of the status, and the specs and docs that enumerate its fields or the envelope refusal kinds, against the repository's own rules for what lands in the same diff."
  - "_lym/landing/summary.md, `Merge danger`: test the Door and Blast radius calls against the diff, including the new status field and envelope kind as formats another binary reads (how does an older binary read or rewrite a status carrying `refusal`?) and which modules beyond the dobby the diff can break. Check the other claims in that file against the diff too."
---

Seed pass: no round has been judged.
The entries aim at the hand-back state machine, the path the mark travels to the dobby, and the record-format change.
