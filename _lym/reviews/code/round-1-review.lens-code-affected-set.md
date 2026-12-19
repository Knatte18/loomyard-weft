```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each output, signature or behaviour the diff changes, I checked what calls, reads, asserts or documents it, and whether the diff leaves any of it wrong.

**Per change, the set found:**

1. **`tenterBudgetLine` and its alert text** (`internal/dobbyengine/tenterbudget.go`).
   - The only caller is `alertDestination`, updated in the diff. Covered.
   - Tests are the rows of `TestAlertTenterBudgets`, all updated. Covered, but the fixture is wrong: see finding 1.
   - Docs are `internal/dobbyengine/doc.go` (tenter budget section) and `docs/tenter-network.md`, both updated. Covered.
   - Nothing else asserts or parses the text; I searched for "a tented program passed" and "session_bytes". `docs/research/tent-grants-by-tool-query.md:418` quotes only the policy figure, which the diff does not touch. Covered.
2. **The `tenterEvent.Start` field** (`json:"start"`).
   - Tenter's writer sets `fields["start"] = writer.start` on every event (`tenter/internal/proxy/events.go:118`), so the key matches. Covered.
3. **`budgetSource.hub` from `filepath.Base(d.geom.HubRoot)`.**
   - `HubRoot` is set from `prime.HubPath` (`internal/hubgeom/dobbygeom.go:59`), the `<name>-LYMHUB` container (`internal/fabriclayout/hubpaths.go:36-39`).
   - Everywhere else the repo trims `fabriclayout.HubSuffix` to get a hub name, for example `internal/creelcli/tenting.go:53`, `internal/fabricengine/clone.go:52` and `internal/creelcli/slackbridge.go:53`.
   - The new docs say the line names "the hub". Not covered: see finding 1.
4. **The `alertDestination` signature.** Its only caller is `alertTenterBudgets`, updated. Covered.
5. **`Relay.Hand` fills in a default sender.**
   - Callers are every `hand*` seam in `internal/beamcli/dobbyrelay.go:206-244` and `internal/dobbyengine/knockoff_relay_test.go:52`. They set no sender, so all of them now get `Deps.Sender`.
   - Readers of `Item.Sender` on the `Hand` path:
     - `forward.go:74` (`quote`): the intended change.
     - `relayer.go:201` (`Asker`): only for `KindQuestion`, which no dobby seam hands.
     - `batchHeldNotice` (`wait.go:98`) and `offerAnswerer`/`answererMaySettle` (`answerer.go:216`): reached only from `forwardPost` (`mailbox.go:313,330`), never from `Hand`.
     - `forwardFileName`: does not use the sender, so file names are unchanged.
   - Tests: `relayer_test.go:519-535` is updated. `forward_test.go` rows pass their own sender and are unaffected. `knockoff_relay_test.go:94` passes `Sender: "ly:DOBBY"` explicitly, which is still valid because a set sender is kept.
   - Docs: `relayengine/doc.go` is updated. `pattern/PATTERN-run-relay.md:13,40-41` says the orch acts on mail signed as the relay and treats quoted data as data. The relay's name now sits inside the quoted-data header, which leaves that rule's wording intact. Covered.
6. **Rewording in `dobbyengine/doc.go` (file-length fix).** These are prose-only merges. "A refusal or a failed post leaves the episode open, so the next tick acts again" keeps both earlier statements, and the stall-chase merge keeps its meaning. No code or test reads the prose. Covered.
7. **Repo rules, commits and PATTERN.**
   - No PATTERN changes are declared, and `PATTERN.md` is not in the diff. Covered.
   - Both behaviour commits carry `Root-Cause:` trailers that name the defect the diff fixes, and there are no `Pattern-Departure:` trailers. Covered.
   - The research doc `tent-grants-by-tool-query.md` item 7 is not acted on (item 3 of the plan was dropped), so `PATTERN-research-preamble` needs no preamble update. Covered.

**Findings:**

1. **MEDIUM, design.** Location: `internal/dobbyengine/tenterbudget.go:137`, with the fixture at `internal/dobbyengine/tenterbudget_test.go:131`.
   - The alert's hub comes from `filepath.Base(HubRoot)`, the container name such as `lym-test-LYMHUB`, not the hub name the repo uses everywhere else (the base with `fabriclayout.HubSuffix` trimmed, for example `lym-test`).
   - The test fixture uses `HubRoot: "/hubs/lym-test"`, a shape `hubgeom` never produces, so it hides this.
   - Evidence: `internal/hubgeom/dobbygeom.go:59` (`HubRoot: prime.HubPath`), `internal/fabriclayout/hubpaths.go:36-39`, `internal/creelcli/tenting.go:53`.
2. **NIT, consistency.** Location: `internal/dobbyengine/knockoff_relay_test.go:94`.
   - This stand-in hands a dobby run notice with `Sender: "ly:DOBBY"`, a sender no production `hand*` seam sets; production now forwards these under the relay's program.
   - The test still passes and pins chase behaviour, not the sender, so this is optional fixture drift.
   - Evidence: `internal/beamcli/dobbyrelay.go:208,219,229,242` set no `Sender`.

I created no throwaway repositories.

Tool calls:
1. Searched for docs and tests naming budget alerts or `Item{` literals with no sender, to find the docs, research files and test stand-ins outside the manifest.
2. Read `tent-grants-by-tool-query.md`, `knockoff_relay_test.go`'s sender lines and `beamcli`'s tenter budget wiring, to check the research doc and the knockoff stand-in's sender.
3. Read `PATTERN-run-relay.md`'s signing rules, `dobbyengine/doc.go`'s relay lines and where `HubRoot` is assigned, because the manifest lacked the relay background and what `HubRoot` holds.
4. Read where `HubRoot` is set in `hubgeom` and the trust paragraph of `PATTERN-run-relay.md`, to confirm `HubRoot` is the `-LYMHUB` container.
