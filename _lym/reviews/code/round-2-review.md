---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The fixer's rebuttal of the proposed gate holds: a dirty board whose pull rule lets the hub-wide step run would have renamed against an uncommitted list that already holds the letter. accountLettersForRename (internal/hubreconcile/accountletters.go:66) now pairs the list with Bolt.FileUncommitted on the board's claude.yaml, which counts edits, staged changes, untracked files and deletions (gitrepo WorktreeChangedFiles). Both rename sites, reconcileWorktree (walk.go:436) and carryMovedRunSettings (walk.go:495), pass holdNumbers through. On a clean file the list read equals the committed one, so a skipped hub-wide step, a pair call and an offline walk rename only to letters the committed list holds. TopLevelValue with Dirs{Board} reads only the default and machine layers, so no never-tracked board layer can widen the list past the check."
  - id: F2
    status: resolved
    answer: boardAccounts now decodes run_settings, and the test asserts with reflect.DeepEqual that with-settings keeps drift.scope full after the second walk's carry renamed only its account field. Dropping rewritten.RunSettings in RewriteEntrySettings would leave it nil and fail that assertion.
  - id: F3
    status: resolved
    answer: The account bullet in internal/dobbyengine/doc.go now follows the line that closes the LookupAutonomy bullet.
  - id: F4
    status: resolved
    answer: "_lym/landing/summary.md now reads **Blast radius:** accounts."
---

No new findings.
This round is incremental, so a new finding would have to be BLOCKING and sit on a changed hunk, and none qualifies.

## What this round settled

- **Letter written only from the committed list.**
  Every path that renames a legacy number reads the list and the uncommitted state of the board's `claude.yaml` together:
  the walk's worktree reconciles, the pair call (through `reconcileWorktree`) and the entry carry.
  The hub-wide step does not rename: `addRenamedAccountLetters` only widens the list, and that write is committed with the hub-wide commit.
  It therefore lands before the carry and the worktree reconciles read the now-clean file.
- **No hold for good.**
  A held number reports its step as skipped, so the stamp stays stale and the next walk retries.
  The hub-wide step adds every missing letter on each walk it runs.
  A hold therefore lasts only while that step is skipped or the operator leaves `claude.yaml` uncommitted;
  `lym config` commits its own edits, so the second case needs a hand edit.
  `default` is renamed to `auto` while numbers are held, which the integration test asserts on the board entry and the prime's `beam.yaml`.
- **Docs match the code.**
  `internal/hubreconcile/doc.go`, the `reconcileWorktree`, `walkHub` and `carryMovedRunSettings` doc comments,
  and the `PATTERN-config-layers` background each state both hold conditions: a letter the list lacks, and an uncommitted `claude.yaml`.
- **Tests.**
  `TestEnsure_RenamesLegacyAccountValuesToListedLetters` holds an uncommitted `[A, B, C]` over a committed `[A]`.
  It asserts that the prime keeps `account: 3` through a walk with the remote unreachable, a pair call and a walk whose hub-wide step runs.
  A worktree rename to a letter only the uncommitted file lists would fail it.
  The `carry_test.go` fixture gains a bare `.git` so the new uncommitted check has a repository to read; it starts no git process.
- The changed packages build, and no reference to `RewriteRunSettings` is left.
