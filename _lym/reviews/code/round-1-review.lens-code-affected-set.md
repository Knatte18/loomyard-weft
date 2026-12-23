```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what each change in the diff forces outside its own lines.

**List: per change, the set found**

1. Rename `ReadStrandHookActivity` → `ReadStrandSessionWrites`
   - Only production caller, `internal/battencli/dobbyreads.go:597`: covered.
   - `internal/shuttleengine/activity_test.go`: covered.
   - `internal/shuttleengine/doc.go:290`: renamed, but the edit dropped a space (finding 1).
   - No reference to the old name is left in code, `docs/`, `pattern/` or stencils.

2. New run-directory file `session-beat` (`SessionBeatFileName`)
   - Writer: the status line command from `Prepare` only. `OpenLaunch` and the operator's session pass no beat, which is right because neither is a run read by strand.
   - Reader: `ReadStrandSessionWrites` only.
   - `readRunActivity` (`activity.go:299`) and `ReadNewestRunEnd` do not read it, as the constant's doc says.
   - Orphan sweep (`rundir.go`): it uses the directory's own mtime, which a touch of an existing file does not move. Not affected.
   - `os.RemoveAll` cleanups take the file along. Not affected.
   - `fswatch` users: none of the calls I listed names the shuttle run directory, so the beat should wake nothing. I judged this from the call lines, not from each caller's `dir`.
   - PATTERN-lym-files already lists "shuttle run directories" as a cache: covered.
   - PATTERN-engine-parity: the beat is not one of the manifest's compared channels. Not affected.

3. Status line command shape (`touch … ;` prefix)
   - Exact assertion in `accountenv_test.go:259`: updated.
   - `hookcmd_integration_test.go`: updated.
   - `settings_test.go:1013-1022` and `accountreserve_test.go:323,381,401` describe or use contains-style checks, so the prefix does not break them.
   - `command_test.go:693,705` covers `OpenLaunch`, whose command is unchanged.
   - `docs/reference/claude-accounts.md:368-382` describes the account record and cache only, and stays true.
   - The `claudeengine` package doc and the `Prepare` doc: updated.

4. Behaviour of `DriverRecords.Session`, `DriverLive` and `HaltQuiet`
   - `battenshed/doc.go`, `dobbyreads.go`, `dobbyreadrules.go` and `dobbyengine/passes.go:75`: updated.
   - `dobbyengine/doc.go:93-97` says "live driver records", which stays true.
   - `innerrun_halted_test.go:316`: left stale (finding 2).
   - `noticeDriverAlive` and `driverAtWork` read strands and locks, never these records. Not affected.

5. The one-minute refresh now also feeds liveness
   - `statusLineRefreshSeconds` (`statusline.go:33-35`): its doc is not updated (finding 3).
   - `sampleSpacing` (`sessionledger.go:25-27`): same finding.

6. Rule documents, stencils and commits
   - No PATTERN change is declared and none is needed.
   - The diff touches no stencil.
   - The commit carries no `Pattern-Departure:` trailer, and I found no departure that needs one.

**Findings**

1. NIT, consistency, `internal/shuttleengine/doc.go:290`
   - Summary: the rename dropped the space after the comma, so the line reads `ReadStrandSessionWrites,ReadSessionStates`.
   - Fix: restore the space.
   - Evidence: `internal/shuttleengine/doc.go:290`.

2. NIT, consistency, `internal/battenshed/innerrun_halted_test.go:316`
   - Summary: the `sessionAt` field comment still says it "dates a hook write of a driver session". The session reading now also counts the timer-written beat, and the diff reworded the same claim everywhere else.
   - Fix: say "dates a write of a driver session".
   - Evidence: `innerrun_halted_test.go:316`, against `innerrun_haltquiet.go:27-33`.

3. LOW, consistency, `internal/shuttleengine/claudeengine/statusline.go:33`
   - Summary: the constant's doc gives account sampling as the only reason for the refresh interval. The interval now also has to stay under the 90-second `shedverbs.DriverBeatStale`. Neither the constant nor a test records that bound, so raising `sampleSpacing` for sampling reasons would silently reopen the gap.
   - Existing guard: `accountenv_test.go:262` pins 60 seconds but gives no reason.
   - Fix: state in the constant's doc that the interval also paces the session beat, which readers treat as stale after a bounded age. The comment rules forbid naming the other package.
   - Evidence: `statusline.go:33-35`, `sessionledger.go:25-27`, `loopwait.go:39-41`.

**Tool calls (2)**

1. Read `docs/reference/claude-accounts.md:362-385`, the `fswatch.Watch` callers, and doc mentions of run-directory files. My context had only grep hits for the first and nothing for the other two.
2. Searched the other tests that assert the status line, searched for remaining "hooks write" wording, and read `settings_test.go:995-1030`. My context lacked those assertions.

I created no throwaway repository.
