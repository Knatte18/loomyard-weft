---
round: 3
focus:
  - "Code-run account lookup: in internal/shuttleengine/tentaccount.go#codeRunTentAccount, does a code run resolve LYM_STRAND_NAME to the live strand's GUID through reedengine.LoadState on <anchor>/.lym, then find the run by findRunByStrand with that GUID, and match an opened session's strand.json by StrandGUID rather than StrandName? Check whether findRunningRunByStrandName in internal/shuttleengine/rundir.go is gone or still reachable. Check what happens with no reed state, no matching strand, or an unreadable state. Check whether a stale running run.json under the same strand name with another GUID can still be chosen."
  - "Docs and tests for that lookup: do the doc comments on codeRunTentAccount, CodeRunConfinement in internal/shuttleengine/tenter.go, and the paragraph in internal/shuttleengine/doc.go describe the GUID lookup and not a name match? Does TestTentAccount in internal/shuttleengine/tenter_test.go hold a row where a newer running record under the same strand name but another GUID is not chosen, and does the opened-session code-run row match by GUID?"
---

Round 3 should settle whether the ruled GUID-based code-run lookup landed, along with its docs and test rows.
