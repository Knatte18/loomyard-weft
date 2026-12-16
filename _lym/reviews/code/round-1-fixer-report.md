---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the slug cut and the core test as proposed. The proposed suffix rule is narrower and wider than written: it applies only to a slug origin's ledger does not hold, and it also keeps a branch whose suffix entry another machine owns without a run status."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commits `421f0ef20` and `4b7bb3a17`, the second from the self-check.

- F1: `OriginOnlyBranches` cuts the slug after its last `/`.
  `runNeed` leaves out a branch of no ledger entry whose name ends in the slug of an entry that stands or is owned elsewhere.
- F2: an origin board tip with no ledger file is an error, so every origin-only branch is kept.
- F3: a run standing here gives a skipped entry with a reason, and `candidates` passes it over.
  Help, package doc, `PATTERN-fabric-boundary`, comments and the change description say so.
- F5: an entry with `remote_pending` carries no `archive_tag`.
- F6: the change description says a moved branch's reason reaches the log and not the entry.
- F7: the scenario first sweeps while origin's board holds no board file.
  The fixture starts that way, which the finding left unverified: the step passes without removing a file.
- F8: the runs and the branch's need are read again under the teardown lock.
  It has no test that claims a run between the listing and the lock.
- F9: a slug origin's ledger holds and the local one lacks is left out.
  An absent local file is a ledger with no entry, and any other read failure is an error.
- F10, F11: flag help and `RemoteKeptReason` comment reworded.

## Red checks

Each change was broken, the test run and seen failing, and the code restored; the tree matched its commit afterwards.

- `TestCleanupSweep/ListsTheBranchesOnlyOriginHoldsThatNoRunNeeds`: without the slug cut, the slug read `team/left`.
- `TestCleanupSweep/ABranchOnlyOriginHoldsIsHandedOverWithNoLocalStep`: with the tag restored, the entry carried it.
- `TestCommand_CleanupRemoveScenario/CleanupRemoteSweepsAWeftBranchOnlyOriginHolds`:
  - without the empty-ledger error, every branch was deleted with no board file;
  - without the skipped case, `adopted` had no skipped entry;
  - without the local-board rule, `unseen` was listed and deleted;
  - without the suffix rule, `bob-adopted` was listed and deleted;
  - with the suffix rule guarded on `!running`, `done-adopted` was left out;
  - without the suffix rule's owner check, `bob-elsewhere` was deleted.

## Self-check

- fix-code-correctness, MEDIUM, suffix rule hides a branch whose slug the ledger holds: fixed.
- fix-code-consistency, MEDIUM, texts promise a skipped entry the code does not always give: fixed.
- fix-code-consistency, LOW, `ArchiveError` and `Cleanup` comments stale after the re-read: fixed.
- fix-proposal, MEDIUM, F1 suffix rule with no boundary applies to held slugs: fixed.
  A branch of no entry is still left out when its name ends in a standing slug, which is the price of unknown prefixes.
- fix-proposal, LOW, another machine's slashless prefix on an entry with no run status: fixed by the owner check.
- fix-proposal, LOW, a lagging local board hides a branch with no hint: fixed-differently.
  The help now names the omission; no per-branch hint was added, since F9 asks for the branch to be left out.
- fix-proposal, LOW, a board with no board file gives no way forward: fixed-differently.
  The reason now ends in a way forward; an absent file still keeps every branch, as F2 requires.

## Disputed

## Deferred

## Rulings
