---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/forecast.go, accountroom.go, launchroom.go: does the admission check forecast each window to the session's expected end or its reset, with the five-hour target and seven-day limit as the diff's commit message states, and does a window past its reset or a zero-usage account still admit?"
  - "internal/shuttleengine/claudeengine/pickorder.go, accountreserve.go: when no account has room, does the launch wait as a refused launch does today, with no path that starts the agent, and does a key with fewer than three spans fall back to the forecast alone?"
  - "internal/shedrun/usagehistory.go, internal/shedadapters/sessionusage.go: is a span recorded only for a session ended done, keyed by recipe, profile, row and role; is the median taken over the newest spans; are a missing, corrupt or concurrently written history file handled without failing a launch?"
  - "internal/hubgeom/usagegeom.go, internal/lymdirs/dirs.go, pattern/PATTERN-lym-files.md: does the new history path land in the files pattern and the directory registry consistently, and does every caller of the changed wait-for-room signature (battencli, gatecli, loomcli, shuttleengine/run.go) pass the new input correctly?"
  - "Test economy in usagehistory_test.go, forecast_test.go, launchroom_test.go, accountroom_test.go, sessionusage_test.go: tautological expected values, overlap between tests, and whether the critical no-start-without-room behavior has a test that would catch its break."
  - "docs/reference/claude-accounts.md and the doc.go changes: do they state what the code does, and do they avoid naming the tooling that wrote the change?"
---

The decision record holds only the board entry under `## Goal`, so the entry's Idea is the measuring stick.
The Idea asks for a per-agent estimate from earlier runs of the row, recipe and profile, admission on room before the limit, waiting when none has room, and the fallback to today's forecast for too few runs.
Run no lym gate call and no go test; go build and go vet only on packages you name, never ./... .
