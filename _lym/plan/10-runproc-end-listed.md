# Card 10 — runproc-end-listed

**Create:**
- `plan:internal/runproc#DecodeRecord` -> `func DecodeRecord(data []byte) (Record, error)`
- `plan:internal/runproc#EndListed` -> `func EndListed(records []Record, callerPID int, admit func(pid int) bool) ([]Ended, error)`
- `plan:internal/runproc#ender.endListed` -> `func (e ender) endListed(records []Record, callerPID int, admit func(pid int) bool) ([]Ended, error)`

**Edit:**
- `internal/runproc#TestEnd`

**Extends:**
- `internal/runproc/doc.go`
- `//pattern/PATTERN-child-processes.md`

**Intent:** An end verb over records a caller read itself, for `lym area stop` (D3), which must read a hub's run records through `areaengine.OpenBeneath` and signal only the pids it admits.

`DecodeRecord` decodes one record file's bytes as `List` does (unknown keys tolerated), so a caller that read the file through a descriptor gets the same `Record`.
`EndListed` ends the listed records with `End`'s sequence (TERM, then KILL after the grace, signalling only while the record's start time still matches, sparing `callerPID` and its ancestors), skipping every record whose pid `admit` refuses.
It removes no record file, since it read none; the next `List` prunes records whose process is gone.
`runproc` stays a leaf: it imports nothing new, and `TestLeafInvariant_AllowlistOnly` keeps holding.
Bound: `EndListed` signals only pids the caller lists and admits, with `End`'s start-time match, so a stale or forged record names no other process.

`PATTERN-child-processes`' Run process owner rule names the run's end verbs; its rule line and bullet list gain `EndListed` beside `End`, `EndSparing`, `EndRole`, `EndRecord` and `EndSubject`, for a caller that reads records through a descriptor.
(Card 26 makes D17's other changes to the same background.)

`TestEnd`, tier0, gains one row under 0.05 seconds: over its scripted process table, `endListed` of three records whose admit refuses one signals only the two admitted pids, and spares the caller.

**ImpactSummary:** Two new exported runproc functions and one ender method beside the existing end verbs; no existing caller changes.
