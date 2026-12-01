```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions (amended board entry under `## Goal`; the record has no `Added after Discussion` entries)**
- G1: the watchdog's name repair reads each live transcript whole on every 10 to 60 s check, and should stop doing so (`decision-record.md:4-5`).
- G2: the fix idea is to keep the offset and latest name per session and read only what was appended, or to skip an unchanged transcript (`decision-record.md:7`).
- G3: the evidence is `docs/research/hub-services-cpu-profile.md` (`decision-record.md:9`). It is a reference and asks for no change.

**Per change**
- C1, `sessionname.go`: `transcriptNameScans`, `transcriptNameScan`, `latestTitle`, `continuesIn`, `load`/`store`, the `transcriptHeadBytes` head check, `SessionNameDrift` calling `latestTitle`, and the package-comment paragraph. Traces to G1 and G2.
  - It keeps the offset and the latest name, and reads only appended bytes.
  - The scans are keyed by transcript path. The path is `<sessionID>.jsonl` (`sessionname.go:46`), so this is per session as G2 asks.
  - The head, inode and size checks are how the offset scheme stays correct, and fall inside G2.
- C2, `claudeengine.go`: the `nameScans` field, its comment, and its setting in `New` and `NewFromConfig`. Traces to G2: it is where the per-session state lives across checks. `NewForWorktree` gets it through `NewFromConfig`, which is the watchdog's path (`shuttleengines.go:70,249`).
- C3, `audit.go`: `decodeTranscriptLines` is extracted, with its consumed count and terminated flag, and `forEachTranscriptLine` now delegates to it. This is forced by C1: resuming at an offset needs the count of bytes in whole lines and needs the unterminated last line kept out of the scan. Its behaviour for the other callers is unchanged (`audit.go:200`).
- C4, `sessionname_test.go`: `TestSessionNameDrift_FollowsAGrowingTranscript`. Forced by C1, as the test of the behaviour it adds.

**Per decision**
- G1 is built by C1 and C2, with C3 forced.
- G2 is built by C1 and C2. Its alternative, skipping an unchanged size and time, is an "or" option: taking the offset route meets it.
- G3 needs no change. The research doc is a dated measurement report ("not kept current", `hub-services-cpu-profile.md:3`), so leaving it unchanged is no gap for this lens.

**Findings**

None. Every change traces to G1 or G2, or is forced by a change that does, and every goal point that asks for a change has one building it.

**Tool calls:** none.
