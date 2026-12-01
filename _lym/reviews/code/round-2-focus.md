---
round: 2
focus:
  - "internal/shuttleengine/claudeengine/sessionname_test.go, the SessionNameDrift tests, against continuesIn in sessionname.go: for each restart check (different file, shorter file, changed head), is there a step that fails when that check alone is removed, without relying on the file system reusing an inode number?"
  - "The same tests against latestTitle in sessionname.go: does a step fail when each of these is removed: keeping an unterminated title out of the scan, growing the kept head while the transcript is under 256 bytes, and reading whole on every check for a Claude with no nameScans?"
  - "latestTitle and continuesIn in internal/shuttleengine/claudeengine/sessionname.go: can a truncation or same-inode rewrite between any two reads of one check, or a head too short to show a rewrite, leave a stale title, a head that disagrees with the offset and title, or a failed check on a readable transcript?"
  - "decodeTranscriptLines and forEachTranscriptLine in internal/shuttleengine/claudeengine/audit.go: do the audits that go through forEachTranscriptLine behave as before, and does each doc comment describe the code its function holds?"
  - "_lym/landing/summary.md: does the diff bear out the stated cost of a check on an unchanged transcript, and does the Blast radius word cover everything the diff can break, the transcript audits included?"
---
