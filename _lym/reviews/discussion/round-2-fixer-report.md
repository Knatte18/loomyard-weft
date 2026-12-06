---
dispositions:
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Round 2 fixer-report: discussion

## Changes

- **F18 (fixed).** All changes are in `_lym/discussion/decision-record.md`.
  - **D3, settling the original.** When creel settles the module's forward unanswered, the module settles the original unanswered and mails the orch one information line through D4.
    That ends the asker's hold at every level.
    The old sentences, which waited for a knock-off line, are gone.
  - **D3, the chase line.** The "no chase line reaches the module" clause is replaced.
    The dobby's `[dobby chase]` line about the original now reaches the module through the Orch seam.
    The module takes it as no new item for a question it has forwarded or handed to an answerer, and writes one log line.
  - **D3 and Scope In, the unverified fact.** I checked it: no creel verb lets a program settle unanswered a question it holds.
    The only program settle is the Slack relay's `machine-settle` (`internal/creelengine/machinemail.go`, `internal/creelcli/goclient.go`).
    So D3's creel change now names a new verb for that settle, which D4's existing "settles the original unanswered" also uses.
    Scope In lists the verb.
  - **Acceptance.** The tier1 `internal/autonomyengine` D3/D4 bullet ends its turn-end sentence with a full stop.
    It now pins the settle at `halts` through the forward's unanswered settle, and pins that a `[dobby chase]` line for a forwarded question adds no item.
- **F19 (fixed).** All changes are in D6.
  - **The landed source.** Landed now reads from the dobby's landing count.
    Each landing the dobby counts is listed in its state record as one to prune (new), on the model of `LandedSinceDescribe`.
    `clearDoneRuns` clears a landed run only once its landing is counted (`internal/dobbyengine/donerun.go`), so the listed slug outlives the run's status.
  - **Unverified fact.** The fix named the kept directory as an alternative source and left unverified whether it stays readable after the clear.
    I took the option that needs no such fact: prune at the count, and state which notes stay.
  - **Notes that stay.** D6 now names the landings that are never listed and whose notes stay: a baselined landing, and a run cleared before the change.
  - **Acceptance.** The D6 tier1 bullet adds both cases: a note is removed after its run's clear once the landing was counted, and a baselined landing's note stays.
- **Self-check (fixed).** The self-check's accepted findings changed:
  - D3: the module settles on any unanswered settle of its forward, `holder-gone` included, and polls creel's log by forward id each tick;
  - D6: the claim is narrowed to this machine's landings, and a slug stays listed until its prune succeeds;
  - Scope In: it lists the new `internal/dobbyengine` state list;
  - Acceptance: the D3/D4 bullet adds a `holder-gone` case.

## Self-check

- fix-consistency, LOW: Scope In did not list the new `internal/dobbyengine` state list.
  Fixed as proposed: Scope In gains a line for it.
- fix-proposal, MEDIUM: a forward settled `holder-gone` left the original open with no bound.
  Fixed as proposed: D3 now acts on any unanswered settle of the forward, and the acceptance bullet adds the `holder-gone` case.
- fix-way-forward, MEDIUM: a lost `CREEL` notice left the original open, and the notice body is prose.
  Fixed as proposed: each tick the module reads creel's log by forward id, which journals the `unanswered` event with its reason (`internal/creelengine/verbs.go`, `Log`).
  The notice only prompts that read sooner.
- fix-way-forward, LOW: a failed prune dropped the slug.
  Fixed as proposed: at `full` the slug stays listed until its prune succeeds, and below `full` it is dropped unpruned.
- fix-claims, MEDIUM: the clear waits only for a landing counted as this machine's.
  Fixed as proposed: D6 narrows the claim, and names a Land entry with no machine or another machine's among the landings never listed (`battencli.DobbyLandings`).

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
