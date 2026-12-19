# battencli: rewrite the integration tests as broad flows over shared hubs

`internal/battencli`'s git-backed integration tests are rewritten as a few broad flow tests.
Each flow copies one hub template and walks a whole flow through it, asserting at each step.
Before, most narrow tests copied a hub, created a pair or tore one down for itself, and those git processes are what made the package one of the costliest to test.
Now steps share one copy, and a pair one step's teardown consumes is not rebuilt for the next step.
The package's in-memory tests, which start no git, are unchanged.

## What changes

- `createflow_integration_test.go`: one serial flow over a plain hub.
  It covers the stale-stamp reconcile, every refusal a run makes before it writes, the account checks, and the remedy of a half-made pair on a prefixed hub.
  The remedy's resumed create is the run's create.
  The run then stands Seed-Child stuck on a closed run setting, seeds the child once the setting is fixed, runs the command rows, lands and tears down.
  The start admission's rows close the flow.
- `pairflow_integration_test.go`: every seam, refusal and command row over one task pair.
  It ends with a resumed run that tears the pair down and the re-entered teardown halves over the gone pair.
- `runshedflow_integration_test.go`: one child through running, blocked, paused, awaiting and done, over a pair anchored at a subdirectory.
  It ends with a teardown that archives the child's committed records.
- `teardownflow_integration_test.go`: one pair's removal halted by an unreachable origin, then by a refused branch deletion, then resumed to the end.
  It also covers the bench pairs going before the task pair (refused, then done, on one copy), the push seams on one copy, and the review pair as before.
- `cancelflow`, `readoptflow`, `dobbyflow`, `catchupflow` and `beamflow`: one hub copy per flow where each row or test used to copy its own.
  The dobby's parked-slot readings run in two rounds over three template pairs instead of adding five pairs.
  The beam landing prerequisites reuse the pairs the beam's fork steps made.
- `passgate_integration_test.go`: its rows share one hub.
- `flowrig_integration_test.go` holds the shared templates and helpers.
  The one-pair templates fold into `taskHub`, the two- and three-pair ones into `threePairHub`, and the lone-beam one into `beamTemplate`, so the test binary builds fewer templates.

`pattern/PATTERN-pair-remote.md` names the flow step that now covers the records-prime refusal.
The git-call study's preamble and its index entry record the rewrite.

## Design decisions

- Only the git-backed tests are rewritten. The in-memory tests spawn no git and stay as the cheap rows of each behaviour.
- A step that changes the shared hub restores it before the next step, or runs last.
  The dirty prime, the leftover branch, the planted child seed, the removed origin record, the command layers, the park mark and the pause entries are all restored this way.
- Corruption rows of the catch-up (an empty loose object) keep a hub copy each, since an empty object poisons the store every worktree of the hub shares.
- Behaviours no longer asserted as before:
  - The four-row run ran a darn task to show that no row after Seed-Child reads the recipe. The flow now runs one tapestry task, so only that recipe is walked.
  - The teardown re-entry used to run Shutdown and Remove directly over a present pair first. Now the resumed run's teardown row makes that first pass, and the direct halves run only as the re-entry.
  - The "remote branch only" and "local and remote branch" states of a half-finished removal came from two pairs. One pair now reproduces the state the refused deletion leaves, and the flow recreates the local branch when it is missing, so the run exercises one of the two.
  - The sub-beam of the landing checks used to be created marked. It is now the beam's forked sub-project, marked afterwards with `fabricengine.MarkBeam`.

## To check

- None of the new flows has run yet; the first full run of the package's integration tests shows whether each step's shared-hub ordering holds.
- The run-shed flow pins outputs such as `child blocked → paused at …` and `child paused → awaiting at …`, built the same way as the old pinned ones. Confirm they match what the row prints.
- The aim is a halving of the package's git processes per integration run. Compare the package's git count in the cost report after a full run with the previous baseline.
- In the teardown flow, check which of the two half-finished removal states the run reproduced.

## Merge danger

**Door:** two-way
**Blast radius:** tests
