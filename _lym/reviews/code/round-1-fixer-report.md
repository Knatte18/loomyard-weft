---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer-report

F2 is `decision`-class and stays with the parent; no ruling on it reached this round.

## Changes

- **F1** (`8de754085`): the reflection stencil's Step 3 now says a tent refusal of `lym selfreport create` is not retried, and the issue goes as a board note through `lym board upsert` with `"kind":"note"`, for the operator to file from a host shell.
  Step 4 ends the turn without a report only for a create failure other than the tent refusal, and the report records each board note's slug.
  The unverified part held: the orch runs tented too (`docs/overview.md:757`, "every such session, the orch's included"), so `contracts/orchrole/orch-role.md:179`, `contracts/orchrole/role-findings.md:8` and `contracts/stencils/autonomy/autonomy-kind-run-notice.md:21` got the same board-note fallback.
- **F5** (`2b82ca531`): `intakeClose` runs the intake strand's `checkListed` before the tent refusal.
  No row added: `TestIntakeClose` builds only `intakeCaller{tented: ...}`, with no strand fixture, which is the condition the fix named.
- **F7** (`bbd7bcb2d`): the board skill's Intake section states that inside a tent `close` refuses before any GitHub call, and `import` writes the board, leaves the comment and close to a host shell and carries the `close` payload in its error.
- **F3, F4, F6, F8** (`f765bf635`, one group through `_lym/landing/summary.md`):
  - F3: deleted the four lines at `docs/overview.md:768-771`.
  - F4: summary line 6 names the refused verbs as proposed, and the overview sentence is dropped.
  - F6: `landUnderLock` calls `tentedHalt` as soon as `pullRequestLanding` returns with `landing.merge` set, before `parentPushBlocks` and the landing gate.
    The check in `mergeOnGitHub` and its doc sentence are dropped, since its only caller runs under `landing.merge` and now never reaches it tented.
    The unverified part held: the tented rows of `TestFinalize_PullRequest` keep their `wantCalls`, and the gate passed.
    The summary's design-decision bullet now places that check before the landing gate.
  - F8: the blast radius reads `github`; `lym loom validate-description` accepts it.
- `_lym/landing/summary.md` is edited but not committed, since `_lym` belongs to the loop.

Gate: `lym gate test ./internal/landingshed ./internal/boardcli ./contracts/stencils ./contracts/orchrole` passed, with 1424 passed and 0 failed.
`lym loom lint-comments` and `lym loom validate-description` pass.
No test was added or changed, so nothing was red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, F3 leaves `docs/tenter-network.md` with no doc link: deferred.
  The deleted overview line was the only link, and the entry leaves the overview rows to another part, so the link belongs to that part's overview row.
- fix-proposal, LOW, F4's summary title still claims every GitHub write and line 6's "landing through GitHub" misses the tented close of a recorded pull request: fixed.
  The title now reads "Ship the tenter network policy; refuse four GitHub writers in a tent", and line 6 names "Finalize's push and pull-request writes".

## Disputed

None.

## Deferred

- Self-check finding on F3, no doc links to `docs/tenter-network.md`: the overview is the place for that link, and the board entry leaves the overview rows to another part.
  To close it, the part that takes the overview rows adds the link.

## Rulings

None.
