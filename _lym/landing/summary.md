# Read PATTERN rules from a heddle-rendered PATTERN.local.md

A repository can now keep its PATTERN rules out of git.
Heddle renders them into `PATTERN.local.md` at each worktree's anchor and git excludes the file, so nothing in the repository shows the rules or travels to colleagues.
Before this, only the committed `PATTERN.md` and `pattern/` existed, and they showed in the repository that it is developed with agents.
When a repository holds both forms, both are read.

## What changes

- `internal/pattern` reads the local form beside the committed one.
  `PATTERN.local.md` is one file: an overview of entry lines, then each entry's background under a heading that is its ID.
  An entry's background link points at that heading, so it opens with `#`.
  The local file is read at the anchor alone, and only its overview part is inlined.
  `ReadRules` returns the committed overview first, then the local entries.
  `ParseLocalEntry`, `RenderLocal` and `CommittedEntries` hold the local form's shape and turn a committed PATTERN into it.
- `internal/heddleengine` gains a `pattern-file` target.
  Each store entry aimed at it is one PATTERN entry, under the lower-cased ID as its slug and aimed at no other target.
  Its text is an optional `## <topic>` line, the one-line entry bullet, and the background.
  The target renders into `PATTERN.local.md`, and a store whose PATTERN overview would pass `MaxOverviewBytes` is refused.
- `lym heddle import-pattern` copies a worktree's committed `PATTERN.md` entries, with topics and backgrounds, into the store.
  It changes no repository file; removing `PATTERN.md` and `pattern/` stays a commit of the operator's own.
- The PATTERN changes a change declares reach the local form when it lands.
  `landingshed` finalize calls the new `Deps.ApplyLocalPattern` after the change has landed on the branch it merges into.
  `loomcli` applies the changes declared in the PATTERN changes section of the discussion record through `heddlecli.ChangeStoreAndRender`, which saves the store, renders every live worktree and starts the sync.
  A failure changes no verdict: finalize logs it and returns a one-line notice naming `lym heddle set` and `lym heddle remove` as the way forward.
  The landing of a multi-member change writes nothing, since each member's own landing wrote its changes.
- Agent-facing directives, the discussion and plan-checks specs, `docs/overview.md` and `pattern/PATTERN-heddle-instructions.md` are reworded where they assumed a committed `pattern/` alone.

Closes: no issue.

## Design decisions

- **One rendered file, not a local directory.**
  The background of every entry lives in the file itself, so one render and one git exclude cover the form.
- **The committed form wins where both define an ID.**
  That text travels with the code, is reviewed with it and reverts with it.
  `ReadRules` leaves out a local entry whose ID the committed overview holds.
- **The overview growth checks read the committed form alone.**
  A task branch never holds the local file.
- **A local entry lands without a commit.**
  A committed entry lands as a commit on the branch; an entry that `PATTERN.local.md` holds and `PATTERN.md` lacks is written by finalize into the store.
  A changed entry keeps its topic and background, and an added one starts with neither.
- **A repository with a committed PATTERN passes over entries the store does not hold.**
  Those belong to the committed form and land through the branch.
  A repository with no committed form and a store that holds PATTERN entries gets a new entry added after them.
- **A declared change is idempotent.**
  `ApplyPatternChanges` reports whether the store changed, so a re-stepped landing saves and renders nothing the second time.

## To check by hand

- A PATTERN write onto a slug that a non-PATTERN heddle entry already holds: `ImportPatternEntries` refuses the whole import, and `ApplyPatternChanges` refuses an add and passes over a removal or any change in a repository with a committed form (`internal/heddleengine/patterntarget.go`).
  Check that each path reports the slug and gives the way forward, since these paths take over or skip an entry another target holds.
- Run `lym heddle import-pattern` in a worktree with a committed `PATTERN.md`, then confirm `PATTERN.local.md` renders at every worktree's anchor and `git status` does not list it.
- Land a change that declares a PATTERN change in a repository with a local form, and confirm the entry reaches the store.
  This path ran only against test seams.

## Merge danger

**Door:** one-way
**Blast radius:** pattern
