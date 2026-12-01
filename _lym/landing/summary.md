# Read only a transcript's appended bytes when checking a session's name

The reed watchdog's name repair asks the Claude engine every few seconds, for each live strand,
whether the session's latest recorded name differs from the one it should carry.
Each check read the whole transcript to find its last `custom-title` line,
so a transcript of 194 MB was read in full every time (`docs/research/hub-services-cpu-profile.md`, `reed watchdog`).
A check now resumes where the previous one stopped.

## What changes

- `SessionNameDrift` keeps one scan per transcript path in the engine:
  the byte offset just past the last newline-terminated line read, and the latest name the lines up to there record.
  The next check seeks to that offset and decodes only what follows.
  An unchanged transcript of whole lines, longer than 256 bytes, costs an open, a stat,
  a read of its first 256 bytes and a read that finds no new bytes.
- A last line with no newline yet still counts toward the answer, but is not kept in the scan.
  The next check reads it again, so a line caught mid-write is never half-recorded.
- A transcript is read from its start when it is a different file (`os.SameFile`),
  when it is shorter than the kept offset, or when the kept head (up to 256 leading bytes) no longer matches.
- The line decoding moves from `forEachTranscriptLine` into `decodeTranscriptLines` (`audit.go`),
  which takes any reader and also reports the bytes of whole lines it consumed.
  `forEachTranscriptLine` calls it, and its other callers see the same behavior.
- `Claude` gains a `nameScans` field, set by `New` and `NewFromConfig`.
  A `Claude` built without a constructor reads each transcript whole on every check.

## Design decisions

- The scan lives in the engine rather than the watchdog, which keeps the transcript layout and line format
  inside the Claude engine. The watchdog keeps its namers across checks, so the scans persist.
- A rewrite in place that keeps the file and its head, and leaves it no shorter than the kept offset, is not detected:
  bytes already read are not read again. This relies on transcripts only being appended to.
- Scans are never evicted. Each holds a path, a file stat, an offset, a name and at most 256 bytes.
- Locating the transcript (`sessionProjectDir`) still runs on every check.

## Tests

`TestSessionNameDrift_FollowsAGrowingTranscript` drives one engine through a transcript's life:
appended names and other lines, an unterminated last name and its completion, decodable or not,
an in-place change to bytes already read, and a rewritten head, a replaced file and a shortened file.
Further tests cover a head that grows with a short transcript, and a `Claude` built without a constructor.

## To check by hand

- Each of the scan's reset checks (different file, shorter file, changed head) has its own step
  in `TestSessionNameDrift_FollowsAGrowingTranscript` (`internal/shuttleengine/claudeengine/sessionname_test.go`).
  Confirm that each step depends on its check alone, by removing the check and seeing the step fail.
  The head step rewrites the existing file, so it does not rely on the file system reusing a freed inode number.
- Two paths in `latestTitle` (`sessionname.go`) have no test, since each needs the file to change during one check:
  restarting a transcript rewritten between its comparison and its head read,
  and dropping a scan whose head is too short for the bytes it read.
- The bytes read and CPU used by the running watchdog were not measured after the change.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
