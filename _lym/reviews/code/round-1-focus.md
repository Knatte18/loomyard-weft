---
round: 1
focus:
  - "Callers of `gateslot.Config.MeasureCall` beyond `internal/loomcli/darnwiring.go`: does any other caller, or any other stencil or spec naming `measure_call`, still assume a non-empty call on a hub with no tier?"
  - "`contracts/stencils/darn/darn-fragment-make-change-gated.md` rendered both ways: do the `{{- if .measure_call}}` / `{{- else}}` trim markers leave item 3 well-formed, with correct list indentation, and is every sentence that applied on all hubs kept before the branch?"
  - "Stencil wording against the amended board entry: does the diff drop, weaken or reorder any rule of item 3 on a hub that does declare tiers, such as the `tier3` leave rule, the `{args}` re-run rule or the `IsTestProject` rule?"
  - "`contracts/stencils/markers_test.go`: with `measure_call` now only inside the branch, does the marker extraction still see it as a marker the engine fills, and does `DarnTable` still fill it in every case?"
  - "`Config.MeasureCall` in `internal/gateslot/tiers.go`: is the empty-`Tiers` early return placed after the right refusals, so an undeclared key still fails and a hub with no tier but a card-scope or `{args}`-less gate is judged as intended?"
  - "`TestDarnSpec_Refusals` row dropped and the `Loosened-Check:` trailer: does the trailer name a measured cause, and does another test still hold the refusal behaviour that remains?"
  - "Test economy in `internal/darnengine/spec_test.go`: do the new row and constants duplicate coverage, or assert static stencil prose beyond what the rendering-by-config row needs?"
  - "The optional refusal in `lym gate test --gate darn-write` on a hub with no tier: the change description leaves it out; check that the answer key makes it optional and that the reason given matches the code."
  - "Change description claims and `## Merge danger`: does `two-way` / `darn` hold against the diff, which changes what a gate-config helper returns and a prompt stencil?"
---

Seed focus from reading the decision record's Goal, the commit message and the diff of the one commit in the range.
