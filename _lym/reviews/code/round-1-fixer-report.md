---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the head-comparison step and turned the existing replaced-file and shrunk-file steps into the different-file and size-check steps, instead of adding two beside them, since the old two would have repeated the same behaviours."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Moved the paragraph and dropped its closing clause \"which would be a regression rather than a fix\", whose referent stayed on the doc comment it left."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence is false for a transcript under 256 bytes or ending in an unterminated line, so it now states its scope: whole lines, longer than 256 bytes."
  - id: F6
    disposition: fixed
---

## What changed

- F1, F2 (`sessionname_test.go`): a step for each scan reset check, two steps for the unterminated-title guard, and one test each for head growth and a `Claude` built without a constructor.
- F3 (`sessionname.go`): `latestTitle` reads the head before it decodes lines, only while the kept head is under 256 bytes.
- F4 (`audit.go`): the `ReadString` rationale is on `decodeTranscriptLines`.
- F5, F6 (`_lym/landing/summary.md`): the cost sentence and `**Blast radius:** shuttle`; the `Tests` section follows the new tests. `lym loom validate-description` passes.

The package's tests pass through the gate on the final code.

Red checks, each by breaking the code and then restoring it:

- Head comparison removed: "file with a rewritten head is read from its start" and the head-growth test's last assertion failed (final code).
- Size check removed: "shrunk file is read from its start" failed.
- `os.SameFile` removed: "replaced file is read from its start" failed.
- `terminated` guard removed: "name of a line that ends undecodable is not kept" failed.
- Head growth removed: `TestSessionNameDrift_ChecksTheWholeHeadOfATranscriptThatStartedShort` failed on "a transcript grown past the head was read again from before its end" (final code).
- Nil guard in `load` removed: `TestSessionNameDrift_WithoutAConstructorReadsTheWholeTranscript` panicked.

The self-check's scan-dropping guard masked the first head-growth assertion, so that test gained the resume assertion.
Its first fixture failed on unbroken code too; the head-growth and head-comparison results above are from the corrected fixture.

Not covered by a test: the restart of a transcript rewritten between its comparison and its head read, and the drop of a scan with a short head.
Both need the file to change in the middle of one check, and `latestTitle` has no seam for that.

## Self-check

- fix-code-correctness, LOW, stale head when rewritten between `continuesIn` and the head read: fixed.
- fix-consistency, LOW, file header still said each check reads only appended bytes: fixed.
- fix-affected-set, LOW, cost sentence wrong for a transcript under 256 bytes: fixed.
- fix-proposal, LOW, a head shorter than the read part lets a rewrite through: fixed (such a scan is not kept).
- fix-proposal, LOW, cost sentence wrong for unterminated and short transcripts: fixed (same edit as the affected-set finding).
- fix-proposal, LOW, moved paragraph's closing clause lost its referent: fixed.

## Disputed

## Deferred

## Rulings
