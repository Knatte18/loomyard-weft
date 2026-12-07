---
round: 1
focus:
  - "internal/autonomyengine/release.go: do the depends_on candidates, the cycle drop over transitive waits, the order among tasks released in one pass and the project rule match D8, for every draft under the worktree?"
  - "internal/autonomyengine/release.go: what happens when a draft changes status or is parked between the read and the write, the board refuses a write, or a depends_on write succeeds and the release does not? Check the why and the released line on each path."
  - "internal/autonomyengine/held.go and internal/arbiterstop/heldround.go: does the hold fire on exactly D10's two items and no other, and do the held line, the refused-hold path and the record written before the hold leave any halt neither held nor reported, also across a restart or a failed post?"
  - "internal/autonomyengine/module.go, mailbox.go and relay.go: what becomes of orch notices and open questions for a held run, and does any site compare a level outside stopclass.Decide?"
  - "internal/dobbyengine/triage.go and triageagent.go: does the sweep gather and skip what D8 lists, and can a note be recorded as swept yet never reach a draft, for instance after a failed start or a dead agent?"
  - "internal/boardengine/triageguard.go and internal/beamcli: does admitting recipe motif and the new autonomy wiring grant any write beyond D8's bound at off or halts?"
  - "internal/dobbyengine/tidy.go and the beam tidy stencils: does the removal permission appear only where tidy-remove-note reads lym, within D7's bound, and does D9 change dead-code notes alone?"
  - "contracts/orchrole, contracts/stencils/beam and docs/overview.md: is any rule dropped or weakened beyond what the goal asks, and does the text match the code at off and halts as well as full?"
---

The weight is on the unattended writes the diff adds: releasing tasks, holding runs and removing notes.
