# Read only a transcript's appended bytes when checking a session's name

The watchdog's name repair asks the Claude engine, every 10 to 60 s for each live session, whether the session's latest recorded name differs from the one it should carry.
Each check read the session's whole transcript to find its last `custom-title` line,
so a long-lived session with a transcript of hundreds of MB was read in full on every tick (`docs/research/hub-services-cpu-profile.md`, `reed watchdog`).

## What changes

- `SessionNameDrift` now reads through a per-engine store of scans, one per transcript path.
  A scan keeps the byte offset just past the last newline-terminated line read, and the latest name those lines record.
  The next check seeks to that offset and decodes only the appended bytes; an unchanged transcript costs an open and a stat.
- A last line with no newline yet still counts toward the answer, as before, but is not folded into the scan:
  the next check reads it again once it is whole, so a line caught mid-write is never half-recorded.
- A transcript is read from its start when it is a different file (by `os.SameFile`), when it is shorter than the kept offset,
  or when its first 256 bytes differ from those the scan kept.
  The head check catches a rewrite under the same path where the file system hands the new file the old inode number.
- `decodeTranscriptLines` in `audit.go` holds the line decoding `forEachTranscriptLine` used,
  over any reader and reporting the bytes of whole lines it consumed; `forEachTranscriptLine` now calls it, unchanged in behavior.
- `Claude` gains a `nameScans` field, set by `New` and `NewFromConfig`.
  A `Claude` built without a constructor has none and reads each transcript whole on every check, as before.

## Design decisions

- The scan is kept in the engine, not in the watchdog: the watchdog builds its namers once and keeps them for its life,
  and the transcript layout and line format stay inside the Claude engine.
- Scans are never evicted. Each holds a path, an offset, a name and at most 256 bytes, one per session the watchdog has checked.
- Locating the transcript (`sessionProjectDir`) still runs on every check; it reads small config and registry files, not transcripts.

## Tests

`TestSessionNameDrift_FollowsAGrowingTranscript` drives one engine through a transcript's life:
appended names and other lines, an unterminated last name and its completion,
an in-place change to bytes already read (not seen, which pins that they are not read again),
a file replaced under the same path and a file shortened in place (both read from the start).

## Merge danger

**Door:** two-way
**Blast radius:** reed
