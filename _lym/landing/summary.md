# Carry no operator instructions into a resumed session's prompt

A start of a shuttle run carries over the operator instructions typed into the newest unfinished run of its role, appending them to its prompt as one block.
The block was skipped only when the runner's own interrupted-session resume took the start.
A caller that names the session to resume through `Spec.ResumeSessionID`, as the orch start, the PR-Review session and the sampler session do, got the block appended to the resumed session's prompt.

A stop marks the run stopped, which counts as unfinished, so restarting the orch with a stop and a start resumed the same session and handed it every instruction the operator had typed over its life again, all already handled and already in its context.

## Change

- `Runner.start` appends the carry-over block, and sends the carry-over notice, only when the launched spec resumes no session.
  A spec that names the session to resume and an interrupted-session resume are handled alike;
  a resume that fails and falls back to a fresh session still carries the block, as before.
- `TestStart_CarriesOverOperatorInstructions` gains a row whose spec resumes a session: the prompt stays as given, no notice is sent, and the run record keeps the carried instructions.
  The row fails on the code before this change, where the block and notice reach the resumed session.
- The package doc and the `CarriedInstructions` docs say a resumed run records the instructions without its prompt carrying them.

## Design decisions

- The resumed run's record still keeps the carried instructions, as an interrupted-session resume already did.
  A later start of the role that cannot resume, and so launches fresh, then still carries every instruction of the chain into its prompt instead of losing those typed before the last resume.
  The orch start's fresh-launch warning counts them from that record.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
