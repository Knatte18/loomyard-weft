---
round: 2
focus:
  - "Slot wait of the plan check (internal/loomcli/wiring.go, internal/loomcli/parkwait.go, internal/planglyph/index.go): for each engine's keep-warm cap, a zero cap included (internal/shuttleengine/codexengine/codexengine.go), what duration reaches gateslot's Pool.Acquire, and does a free slot get taken?"
  - "Reach of the longer wait: which index does each plan check use, the validate verbs and the run's own plan gates alike (internal/loomcli/wiring.go, internal/shedrecipe/entries_gate.go), and does _lym/landing/summary.md say what the code does?"
  - "Total time one verb call can block on slots, join-parts in particular (internal/loomcli/joinparts.go, loomshed.JoinParts calling ValidatePart once per part): is it bounded as PATTERN-daemon-wakeups requires of a wait an agent blocks on, and do gates that live for a whole run still get a usable wait on each load?"
  - "Text that sends an agent to validate-plan (contracts/stencils/loom/loom-fragment-self-check-plan.md, loom-template-part-writer.md, loom-template-parts-chair.md): does the Bash call it asks for outlast the slot wait plus the type load, does any include used there actually render, and does the writer learn to read findings in a passing envelope?"
  - "Cost baseline record (internal/gateslot/baseline.go, internal/gateslot/doc.go, internal/gatecli/doc.go): after a landing lowers only some of the judged counts, does each count's named source match the landing that measured that count, and do the docs list the keys the record holds?"
  - "Cost finding text (internal/gatecli/ratchet.go riseOrigins, internal/gateslot/budgetrecord.go originsText): with baselines from two machines, several tiers and rises where only some have a landing figure, is each sentence true, and does following its instructions yield a figure that compares with the finding's?"
---

The entries cover the areas where the first round found gating findings, with the adjacent texts.
