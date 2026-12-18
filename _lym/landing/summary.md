# Intake caps a flood of untrusted issues

Intake leaves an issue from an untrusted account open on GitHub and off the board until the operator vets it.
Nothing capped how many such issues one intake handled.
A flood of them made every timed intake slow, filled the agent's prompt with their numbers, and cost GitHub API calls each interval.
This change names waiting issues by count and first numbers, and starts no agent above a threshold.

## What changes

- `internal/intakeagent/waiting.go` adds `FloodThreshold` (20 untrusted open issues) and `WaitingNamedFirst` (5).
  `WaitingSummary` names up to five issues as `#3, #7`, and more as `21 issues, the first #1, #2, #3, #4, #5`.
- `lym board intake start` counts every untrusted open issue no board entry records, issues it was told to leave out included.
  Above the threshold it starts no agent, trusted issues included.
  It prints `"flood":true` with `"issues":[]`, only the first five numbers under `"waiting"`, and a `"waiting_summary"`.
  Below it, the output gains `"waiting_summary"` beside the full `"waiting"` list, including on a refusal after the listing.
- The intake agent's prompt names trusted issues one by one and the waiting ones as one bullet by count and first numbers.
  Its report no longer carries a `waiting` line per issue.
- The `[dobby intake]` line and the autonomy module's mail name waiting issues through `WaitingSummary`.
- The autonomy module's intake timer mails the orch one line for a flood, then stays quiet while the flood lasts.
  A new `Flood` flag in the module's intake memory records that the flood was named.
  A listing without a flood, and a start refusal after a listing, clear the flag, so a later flood is named again.
  A flooded listing returns without starting an agent, so the timer keeps listing each interval.
- `hubissues.ReadOpenIssues` no longer fetches the comments of an issue an untrusted account opened.
  That issue reads untrusted whatever its comments say, so a flood costs only the listing's pages.
- `contracts/orchrole/role-intake.md`, the intake stencils and `docs/overview.md` describe the flood line, the count and first numbers,
  and that the orch tells the operator the summary and that intake takes nothing in until enough issues are vetted or closed.

## Design decisions

- The threshold counts untrusted issues already named as waiting, so a flood does not slip under it once the orch has been told of its members.
- A flood starts no agent at all, trusted issues included.
  Starting the agent for the trusted issues alone would cost the listing and the run every interval while the flood stood.
- The threshold and the count of first numbers are constants, not config keys.

## To check by hand

- `docs/overview.md` claims that where a line names waiting issues it gives count and first numbers once there are more than a few,
  and that a flood's listing prints only the first of them.
  Check the claim against the paths that still print or name every number:
  `"waiting"` below the threshold holds up to twenty numbers.
- The intake agent's prompt names waiting issues by count and first numbers.
  Check that no other part of the prompt or the stencil still lists each waiting issue.
- Not run: a flood against a live GitHub repository.
  The behaviour is covered by the unit tests only.

## Merge danger

**Door:** two-way
**Blast radius:** intake
