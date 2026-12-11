---
round: 2
focus:
  - "internal/autonomyengine/release.go (offerDrafts, planOffers): can a task raddle filed still be draft and be offered, directly or through its project? Trace a beam-shape row in internal/loomshed/raddlefile.go (finish) halted at CreateBeam or ReleaseParts, and a parked part whose park is later lifted. Then check that the claims in _lym/landing/summary.md about draft offers match what the code does."
  - "internal/boardengine/raddlefile.go (FileRaddle) releases parts in the board write, while the steps warning built around internal/loomcli/raddlewiring.go:249 and outsidesteps.go is sent after the save. Can a run start before its parent reads the warning, and do the comment, the warning text and the package docs agree with that behaviour and with any ruling in the record's Rulings section?"
  - "internal/boardengine/raddlefile.go (unparkedParts): a part under a park is filed draft, while the task entry asks for every task to be filed released. Is that exception settled by a ruling in the record's Rulings section, and do the docs and the change description state it consistently?"
  - "internal/loomshed/raddlefile.go (finish): on a resume of a beam-shape row after a halt at a later step, is ReleaseParts called again, and can that release a part someone set back to draft? Check any state kept in internal/loomshed/raddlestate.go and what the retry rows in internal/loomshed/raddlefile_test.go assert."
  - "internal/shedrecipe/entries_raddle.go (the requireSeam list): is every RaddleFile seam that finish calls, ReleaseParts included, refused when nil at construction, and is each filled wherever a seam set is built, including test fixtures and the intentionallyNil table in internal/battencli/wire_seams_test.go?"
---
