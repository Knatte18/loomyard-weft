---
round: 1
focus:
  - "internal/dobbyengine/runstall.go, severe.go: does the idle stall open after the quiet window and get chased beam.halt_chase_min of awake time later, with sleep and pauses removed in both spans and a zero quiet window sending none (D6)?"
  - "internal/dobbyengine/gatehold.go, loop.go, severe.go: does the tick run the gate and verify chase before the gate-hold notice, chase on the tick the bound is passed, and let the chase replace the notice only under true or full, falling back to the notice when a pause holds the chase or its send fails (D7)?"
  - "internal/dobbyengine/gatehold.go: does gate_hold_factor 0 turn off only the gate stall while the verify stall, bounded by beam.gate_hold_min since the marker's Started, stays on?"
  - "internal/dobbyengine/runstall.go, internal/beamcli/dobbydeps.go, internal/reportengine/timingspans.go, internal/reportcli/timing.go: is the row bound three times the phase median, with the 60-minute floor, the 180-minute fallback (thin phase, recipe outside the run selection, row no phase holds), the 30-day window and the 6-hour age, and are medians kept in the state record and retained when a computation fails (D8)? Is the seam wired in beamcli so dobbyengine's allowlist stays intact?"
  - "internal/battencli/dobbynotice.go: do the declared-wait readers (wait-reminder row, Beam-Await, raddle split approval in interactive mode, plan-ahead parked mark, runfsm Parked) match D5 and hold off the idle and overrun stalls, with the running verify marker read correctly?"
  - "internal/dobbyengine/severe.go, stopstall.go: do the new kinds follow D9 precedence (severe chase covers later stalls at its key, slow chase only slow ones), with D7's severe post one halt_chase_min after its chase under full and D6 and D8 never posted? Do the three existing kinds stay unchanged?"
  - "internal/dobbyengine/runstall_test.go, gatehold_test.go, internal/battencli/dobbynotice_test.go: does each test assert an independent literal rather than recompute the code's formula, and does gatehold_test.go's change loosen any assertion that exists at the review base?"
  - "Scope: does the diff touch anything beyond the three packages the decision record names (reportcli and reportengine edits, template.yaml, doc.go) without a licence in the answer key?"
---

Seed focus from the decision record's D6, D7 and D8 and the diff stat.
