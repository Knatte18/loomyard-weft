---
round: 2
focus:
  - "internal/boardengine/raddlefile.go releaseUnparkedRaddleParts: when a park is lifted after a beam-shape filing (FileRaddle with ReleaseParts false, as internal/loomshed/raddlefile.go calls it for the beam shape) and before step 4's CreateBeam, does the function still release a filed part while its project is not yet a beam? Check whatever marks a part as held for its beam: where it is written (writeRaddleStore), where it is read, and that step 4's ReleaseRaddleParts still releases the parts once the beam exists."
  - "internal/boardengine/raddlefile.go releaseUnparkedRaddleParts: does the release now pick only the parts the filing itself left draft because of a park? Or does it still release a filed part that was released at filing, set back to draft by hand, parked and then unparked? If a new record is written to the raddle store (internal/boardengine/raddlestore.go), check that the write respects the store's done-marker contract (store.json written last, replay.go storeSetAsideReason)."
  - "Prose about the park release in internal/boardengine/doc.go (around the park-release paragraph near lines 315-318), the FileRaddle doc comment in internal/boardengine/raddlefile.go, and internal/loomshed/doc.go (around lines 193-195): does it state correctly when the beam shape releases its filed parts? And does it state how the release behaves when a park lift and a filing meet only in a cross-machine replay (internal/boardengine/replay.go, the save near line 613)?"
---

All three entries look at the park-lift release that this change adds. The round-2 reviewer should read the current diff and settle each question from the code itself.
