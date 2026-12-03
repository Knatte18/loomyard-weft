```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (the code-scope lens).

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry. The record has no `Added after Discussion` entries.
- **G1:** a pattern check caps a production Go file under `internal/` and `cmd/` at 1000 lines.
- **G2:** the files over the cap today are listed with their current length and may only shrink.
- **G3:** a new file, or one under the cap, may not pass the cap.
- **G4:** a listed file that shrinks under the cap leaves the list.
- **G5:** the task adds the check alone and splits no file.

**Changes, each mapped to a decision.**
- **C1:** the guard in `cmd/lym/filelength_test.go` (002-cmd-lym.diff lines 24–134). It holds `fileLengthCap`, `fileLengthRoots`, the `fileLengthRatchet` map, `lineCount`, `fileLengthFailures` and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
  - It traces to G1, G2, G3 and G4.
  - The ratchet's 41 entries match the `git ls-files` + `wc -l` measurement exactly, so each is at its current length (G2).
  - The rule that a listed file shrinking below its entry fails until the entry is lowered goes further than the entry's wording. It is not a finding: it keeps the entry's "listed with their current length" true as files shrink, and it makes "may only shrink" hold against regrowth.
- **C2:** `TestFileLength_FailuresNameTheFix` (002-cmd-lym.diff lines 136–162). This is forced by C1: it is the test of the guard's failure rules.
- **C3:** the `PATTERN-file-length` index line in `PATTERN.md` (001-root.diff line 9) and `pattern/PATTERN-file-length.md` (003-pattern.diff).
  - It traces to G1, since the entry asks for a "pattern check".
  - It is also forced by C1 under the repository's rules: a tested rule is a `PATTERN.md` entry with a background file.

**Each decision and the changes that build it.**
- G1: C1 and C3.
- G2: C1, with the ratchet map at the measured lengths.
- G3: C1, through the unlisted-file failure past the cap.
- G4: C1, through the "within the cap; remove its ratchet entry" and "no such production Go file" failures.
- G5: built. The diff touches only `cmd/lym/filelength_test.go`, `PATTERN.md` and `pattern/PATTERN-file-length.md`, and splits no production file. The commit log for 840ea8a05 and 03c67d8b7 shows no other change.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

**Tool calls:** none. My context already held the diff pieces, the decision record, the commit log and the ratchet measurement.

**Throwaway repositories created:** none.
