---
round: 1
entries:
  - key: retro-bypasses-intake-guard
    status: closed
    finding: F1
    reason: "9b6acad3d adds intakeagent.IsStrand and BoardListing and retrocli.openBoard sets cfg.IntakeListing via hubgeom.IntakeRecordPath for an intake strand; boardcli uses the same helpers; 1b0929bdf pins it; no import cycle, build and vet are clean."
  - key: shuttle-standins-above-shuttleengine
    status: closed
    finding: F2
    reason: "9b6acad3d replaces the Shuttle interface with a concrete intakeagent.Shuttle over a shuttleengine.Runner and ReedOps, and both test files build a real runner over the shuttlefake kit; shuttleFake and recordShuttle no longer exist."
---
