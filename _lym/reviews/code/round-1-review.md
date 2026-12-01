---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/sessionname_test.go#TestSessionNameDrift_FollowsAGrowingTranscript
    summary: No step pins the different-file check or the shorter-file check, and the head comparison is pinned only where the file system reuses a freed inode number, because each reset step trips more than one check.
    fix: "In TestSessionNameDrift_FollowsAGrowingTranscript, add one step per reset check that only that check catches, each after a step that leaves a full 256-byte head and the scan at the end of the file. (1) Head comparison: rewrite the file in place with os.WriteFile, so the inode stays, to content longer than the kept offset whose first line is titleLine(\"renamed\") and whose bytes past the old offset hold no title, and expect drift true. (2) Size check: rewrite the file in place keeping its first 256 bytes unchanged but shorter than the kept offset and still longer than 256 bytes, with the last title before the cut differing from the scan's, and expect the drift the whole read gives. (3) Different file: write a new file beside the transcript whose first 256 bytes equal the current file's and which is longer than the kept offset, but whose bytes before that offset hold a different last title, os.Rename it over the transcript, and expect the drift the whole read gives. Unverified: that each new step fails once its check is removed; confirm by deleting each check in turn before keeping the step."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/sessionname_test.go#TestSessionNameDrift_FollowsAGrowingTranscript
    summary: Three behaviors the diff adds have no step that fails without them, namely the unterminated title kept out of the scan, the kept head growing while the transcript is under 256 bytes, and a Claude with no nameScans reading whole on every check.
    fix: "Add steps or rows covering each. (1) Terminated guard in latestTitle: append a parseable titleLine(\"other\") with no newline, then append trailing bytes that make the completed line undecodable plus \"\\n\", and expect the drift of the earlier terminated name. (2) Head growth: in a second sequence, start the transcript under 256 bytes, check, append past 256 bytes, check, then rewrite in place a byte between the first head's end and byte 256 so that a title read earlier changes, and expect the scan to restart. (3) Nil nameScans: call SessionNameDrift twice on a &Claude{} (the test is in package claudeengine) over a transcript whose already-read title is rewritten in place between the calls, and expect the second call to see the rewrite. Unverified: that each step fails once its behavior is removed."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/sessionname.go:159
    summary: latestTitle reads the kept head with a second ReadAt after decoding, so a truncation in between fails a readable check with a Warn, and an in-place rewrite in between, while the offset is under 256, stores a head that matches new content beside an offset and title from the old.
    fix: "In latestTitle, read the head before decoding: ReadAt up to transcriptHeadBytes from offset 0 into a buffer, accepting io.EOF with a short read, and after decoding keep buffer[:min(n, scan.offset)] as scan.head when it is longer than the kept head. Drop the ReadAt after decodeTranscriptLines."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/audit.go#decodeTranscriptLines
    summary: The reason for bufio.Reader.ReadString over bufio.Scanner stays on forEachTranscriptLine's doc comment, while the ReadString call now lives in decodeTranscriptLines, whose doc does not carry it.
    fix: "Move the paragraph opening \"bufio.Reader.ReadString is deliberate\" from forEachTranscriptLine's doc comment (audit.go:190-192) to the end of decodeTranscriptLines' doc comment, unchanged in content."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:11
    summary: The change description says an unchanged transcript costs an open and a stat, but latestTitle also reads up to 256 head bytes in continuesIn, seeks, and reads once to EOF.
    fix: "In _lym/landing/summary.md, replace \"an unchanged transcript costs an open and a stat\" with \"an unchanged transcript costs an open, a stat, a read of its first 256 bytes and a read that finds no new bytes\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:39
    summary: The blast radius reed names less than the diff can break, since the diff rewrites forEachTranscriptLine's line decoding, which the transcript audits at audit.go:117, 310 and 399 run outside the watchdog.
    fix: "In _lym/landing/summary.md, change the line to \"**Blast radius:** shuttle\"."
---

### [MEDIUM] Reset checks are not each pinned by a test step

**Location:** `internal/shuttleengine/claudeengine/sessionname_test.go:137-138`

**Issue:** `continuesIn` (`sessionname.go:171-180`) restarts the scan on a different file, a shorter file, or a changed head.
The "replaced file" step changes both the inode and the head, so removing `os.SameFile` leaves it green.
The "shrunk file" step leaves a 56-byte file under a 256-byte kept head, so the head `ReadAt` returns `io.EOF` and resets the scan whether or not the size check exists.
The head comparison fails a step only when `os.Remove` and `os.WriteFile` hand the new file the old inode number, which no file system guarantees.
This answers the focus question on whether each guard has a step that fails without it.

### [LOW] Three added behaviors have no covering step

**Location:** `internal/shuttleengine/claudeengine/sessionname_test.go:72`

**Issue:** Removing the `if terminated` guard at `sessionname.go:151` leaves every step green, since the "terminated last name stays read" step re-reads the completed line and gets the same title.
The fixture starts near 420 bytes, so the head-growth branch at `sessionname.go:159-165` only ever takes the head once, whole.
No test drives `SessionNameDrift` on a `Claude` without `nameScans`, the fallback the field comment, `latestTitle`'s doc and the change description all state.

### [LOW] Head captured by a second read after decoding

**Location:** `internal/shuttleengine/claudeengine/sessionname.go:159`

**Issue:** The decode at `sessionname.go:146` and the head `ReadAt` at `:161` are two separate reads.
A file truncated between them makes the check fail and warn once, though the transcript is readable.
A same-inode rewrite between them, while the offset is under 256, stores a head that later checks match, keeping a stale title.
The window is narrow and a new transcript passes 256 bytes within its first lines, so the impact is small.

### [LOW] ReadString rationale left on the wrapper

**Location:** `internal/shuttleengine/claudeengine/audit.go:190-192`

**Issue:** The doc paragraph explaining why `bufio.Reader.ReadString` is used and `bufio.Scanner` is not now sits on `forEachTranscriptLine`, which no longer calls either.
`decodeTranscriptLines` holds the call and loses the warning about `Scanner`'s 64 KiB token cap.

### [LOW] Change description understates the cost of an unchanged check

**Location:** `_lym/landing/summary.md:11`

**Issue:** For an unchanged transcript, `latestTitle` opens and stats the file, `continuesIn` reads up to 256 bytes with `ReadAt`, then `Seek` and `decodeTranscriptLines` read once to `io.EOF` (`sessionname.go:126-180`).
The description names only the open and the stat.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:39`

**Issue:** The diff moves `forEachTranscriptLine`'s decoding into `decodeTranscriptLines` (`audit.go:193-232`).
The transcript audits at `audit.go:117`, `:310` and `:399` run through it and do not run in the watchdog, so a defect there breaks shuttle's audits, not only reed's name repair.
The `two-way` door holds: the scans live in memory, and the diff changes no record, board or config format.

## Rejected

- Code-correctness's note that a same-inode rewrite keeping the head and growing past the offset is not detected: the board entry asks to read only what was appended, and Claude Code appends to its transcripts, so this is the design's accepted limit, not a defect.

## Ground truths behind the verdict

- The production path builds the namers once per watched session through `shuttleengines.SessionNamers` → `NewForWorktree` → `NewFromConfig` (`internal/reedcli/watchdog.go:369`, `internal/shuttleengines/shuttleengines.go:246-256`), so `nameScans` lives across ticks and the board entry's aim is met.
- No production path builds a `Claude` without a constructor.
- Overlapping calls on one path each store a scan consistent with their own read, and `head` is never mutated in place, so concurrency leaves no wrong scan; each watched session's engine runs one goroutine.
- `forEachTranscriptLine`'s behavior is unchanged, and `audit_streaming_test.go` still pins its unterminated last line.
- The board entry asks for a performance change, not a bug fix, so the range's commits need no `Root-Cause:` trailer; neither carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
- `docs/research/hub-services-cpu-profile.md` declares itself a measurement report not kept current, so its whole-read statement and figures are exempt, and no repository rule requires a doc to land with this change.
- The directive declares no PATTERN changes.
