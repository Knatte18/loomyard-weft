```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out, by building a concrete failing case for each.

**Findings**

1. **MEDIUM** — `06-strandbroker-rules.md` (`Worktree.DriverGUID`) and `07-strandbroker-handler.md` (step 4, `facts`).
   - **Summary:** The F1 `loom-resume` rule depends on a driver GUID that strandbroker has no way to read.
   - **Evidence:** Card 6 defines `DriverGUID` as the GUID of the run's driver strand "as loom's `DriverRow` reads it". `DriverRow` is reached through `c.driverDirectory` on `loomCLI` (`resume.go:115`). Card 7's `facts` lives in `strandbroker` and says only "the GUID of each run's driver strand", with no source.
   - **Breakage:** Card 8's `internal/loomcli` imports `strandbroker` (it uses `RunnerVerb`, `ReadRunRequest` and the rest). `strandbroker` calling loomcli's lookup would therefore be an import cycle. With no named source, `DriverGUID` ends up empty, so `Decide` refuses every `loom-resume` and the ruled behaviour never works.
   - **Needed:** The card must name a source strandbroker can import, or pass the lookup in through `Deps`.

2. **LOW** — `06-strandbroker-rules.md` (`Place`), the F10 change.
   - **Summary:** A caller whose own record has a stale pid gets the wrong way forward.
   - **Evidence:** Place now ignores records whose pane matches but whose pid differs. A caller whose only record carries a stale pid is then refused as "a pane no record binds". That message sends them to the "started before identity records were kept, start it again" way forward, although their record exists.
   - **Needed:** The refusal text for the none-match case should cover a stale binding.

3. **LOW** — `04-creel-broker-verbs.md` (`serveBroker`), the F2 change.
   - **Summary:** The new broker path drops steps the old path ran.
   - **Evidence:** `serve` runs `d.recordHub()` after `resolve` (`server.go:294`). The new `serveBroker` path, which never calls `resolve`, does not say it calls it. The card also leaves `Response.Sender` empty without checking that the creelcli client (card 9) does not need it.
   - **Needed:** The card should state both points.

**Checked, no finding**
- F12 (end of an unbound strand with an empty binding). `recordPaneLocked` re-checks the pane's liveness and pid, so a stale binding in the action kills nothing.
- F8 (run-wide end).
- F9 (`ReplayStrand`) against `Decide`'s live-pane test. The two use the same liveness criterion.

**Further tool calls:** none. My context already held every file I used.

**Throwaway repositories created:** none.
