# Name the next step when a beam is left without its orch

Making a self-driven beam from an orch session takes three commands: create, adopt and beam start.
The adopt starts only the dobby there, and neither it nor the create said that the orch was still down.
Both verbs now name `beam start <beam>` in their envelope when they leave the beam without its orch.

## Adopt

- After a bring-up without the orch, the adopt reads whether each subject's orch is live.
  A beam whose orch is down gets the command in its `way_forward`.
  The prime gets `beam start root` in a new field, `prime_beam_way_forward`.
- An orch that already runs gets no such line, so an adopt of root from the prime's own orch stays quiet.
- A liveness read that fails names its cause and the command.
  Running the command over a live orch leaves that orch running.
- A beam held by its own landing gets no bring-up at all.
  Its `way_forward` now also names `beam start <beam>`, which starts the orch alone while the landing runs.

## Beam create

- A new beam is root-driven, and `beam start` refuses such a beam.
  The envelope therefore names the adopt first, once the run has brought the beam up, and then `beam start <beam>`.
- A re-run over a self-driven beam whose run is live and whose orch is down names `beam start <beam>`.
  A pair not yet marked as a beam gets no such line, since the run's Beam-Up row still starts its orch.

## Design decisions

- The text is added to the existing `way_forward` fields, and no verb starts anything it did not start before.
- A one-step way to create a self-driven beam is not part of this change.
- Some sentences of the two help pages were shortened, since both pages sat just under the 2000-byte limit.

## Merge danger

**Door:** two-way
**Blast radius:** adopt
