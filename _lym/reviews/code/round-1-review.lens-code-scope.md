```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the board entry's goal points.

**Decisions (goal points of the board entry under `## Goal`; the record has no `Added after Discussion` entries):**
- **G1:** give the three callers (orch start's `relayStarter`, the anchor change's `StartRelay` and the dobby tick's `EnsureRelayWhileAway`) the same daemon start, `creelcli.StartHubDaemon`, when the process runs inside an area.
- **G2:** add a test that starts the relay through one of those callers on a hub whose daemon is down.

**Per change:**
- **C1:** `slackengine` `EnsureRelay` and `EnsureRelayWhileAway` take `startCreel`. The new `starter.startCreel` field, and the daemon start in `ensureThroughArea` while a button is on, are the shared mechanism (`internal/slackengine/start.go:74-75,151-166,314-323`). Traces to G1.
- **C2:** `internal/orchcli/start.go:653`, `internal/fabriccli/anchordeps.go:288` and `internal/beamcli/dobbydeps.go:1191` pass `creelcli.StartHubDaemon` for their hub. Traces to G1.
- **C3:** the `slackcli` wiring drops `startCreelForAreaRelay` and passes the closure (`internal/slackcli/wiring.go:165`). This is forced by C1: the signature change, and the step moving into the starter.
- **C4:** `ensureThroughArea` now reads the forwarding file before the status check and no longer reads it a second time (`start.go:315-318`, old `:164-167` removed). Forced by C1, since the daemon start needs the forwarding answer first.
- **C5:** `internal/slackcli/doc.go:54-55` and `internal/slackengine/doc.go:19-21`. Forced by C1 and C3, which make the old wording stale.
- **C6:** `export_test.go` `StarterWithArea` takes a `startCreel` seam, and `TestEnsureRelay`'s inside-an-area subtest becomes a table of three rows. Forced by C1. It is also the writer's stand-in for G2, but it does not build G2 as G2 asks.

**Per decision:**
- **G1:** built by C1 and C2, with C3–C5 forced edits.
- **G2:** built by none. No test drives a relay start through `relayStarter`, `StartRelay` or `ensureSlackRelay` on a hub whose daemon is down, and no test in the diff reaches `creelcli.StartHubDaemon`.

**Findings:**

1. **MEDIUM, scope.** The board entry's requested test is not built. The diff adds no test that starts the relay through one of the three callers on a hub whose daemon is down. The only new coverage is `TestEnsureRelay`'s rows, which call the starter directly with a stubbed `startCreel` closure.
   - **Location:** `internal/slackengine/relay_test.go:1236-1278`
   - **Evidence:**
     - `_lym/discussion/decision-record.md:14` ("with a test that starts the relay through one of them on a hub whose daemon is down").
     - The diff of `relay_test.go`, lines 41-97 of the slackengine piece, stubs `startCreel`.
     - `_lym/landing/summary.md:29-31` states the departure as the writer's own design decision. No `Added after Discussion` entry and no commit trailer licenses it (the commit `b8c23922a` message has no trailers).

The other changes either build G1 or are edits that G1's change forces, so there is no unrequested scope.

Tool calls: none. Every hunk, the record, the summary and the commit message were already in my inherited context.
