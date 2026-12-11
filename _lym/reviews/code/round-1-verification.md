---
round: 1
entries:
  - key: park-lift-releases-beam-shape-parts-before-beam
    status: closed
    finding: F1
    reason: "c2cd899cc adds RaddleStoreEntry.HeldForBeam (held_for_beam,omitempty), sets it in writeRaddleStore when ProjectEntry is set and ReleaseParts is false, and releaseUnparkedRaddleParts skips such a part while after holds no task with slug entry.Project and Beam true (SetOwners sets Task.Beam in ownerplan.go:76 for beam create); the new subtest LiftingAParkHoldsABeamShapesPartsUntilTheProjectIsABeam asserts the part stays draft, and boardengine/doc.go, the FileRaddle doc and loomshed/doc.go are corrected (c6bee18da completes sibling comments)"
---
