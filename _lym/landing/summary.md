# Per-task settings up the project chain; account row at worktree creation

Per-task beam settings now inherit up the board's project tree instead of up the worktree parents,
a task worktree's Claude account is resolved and checked when the worktree is made,
and the board shows which account each entry runs under.

## What changes

### One lookup up the board's project chain

- `hubgeom.TaskSettingChain` builds its chain from the board's project links, nearest first:
  the entry, its project, that project's project up to the root, then the prime.
  `hubgeom.TaskSettingChainFromBoard` builds the same chain from entries a caller already read,
  so the dobby's plan-ahead judgment builds each chain from the one board reading its tick holds.
- `dobbyengine.TaskSettingChain` is now a list of places (`TaskSettingPlace`).
  How each place is read:
  - A task, note or plain project reads its worktree's own files on this machine first, for every key but `beam.account`.
    It then reads its entry's values: `run_settings` `beam.<key>`, or the `account` field for `beam.account`.
  - A beam, open or done, reads its worktree's own files when the worktree is on this machine, and is passed over otherwise.
    Its entry's values are never read.
  - The prime reads its worktree's files, and the template decides when no place sets the key.
- For `beam.account`, a beam not on this machine stops the lookup with `dobbyengine.AccountBeamAbsentError`.
  The error names the beam, and its way forward is to set `account` on the task's own entry or make the beam's worktree here.
  `dobbyengine.IsAccountBeamAbsent` lets a read-only caller show the value as unresolved and go on.
- A slug the board lacks keeps the walk through `hubgeom.ParentOf`.
  A loop among project links, or a link to a slug the board lacks, ends the walk at the prime.
  A task moved to another project reads the new project's chain, while `ParentOf` still lands it on its recorded parent.
- `LookupPlanAhead` loses its separate `run_settings` argument, since the task's entry is the chain's first place.
  `LookupAccount` loses its task argument, since the place kind says whether worktree files may set the account.
  `LookupWithSource` returns the index of the place that set the value.
- A plain project's entry may carry `run_settings` with the `beam` module's per-task keys, except `account`.
  Any other module or key is refused, naming the keys it may hold.
  A beam project still refuses `run_settings`.

### The account row at worktree creation

- `battencli.ResolveWorktreeAccount` replaces `PickWorktreeAccount`.
  Batten's Worktree-Create row and `lym adopt` call it where they add a pair.
  It resolves `beam.account` through the chain above and writes the worktree's row, whatever the number of registered accounts.
  - A refusal now stops the Worktree-Create row, or the adopt, instead of being logged at Warn.
    The refused cases are a number the hub does not register, a number whose directory holds no login,
    and a chain that reaches a beam not on this machine.
  - A new worktree drops any row its slug still holds before resolving afresh from the entry's current value.
  - A row re-entered over a complete pair, as a rebuild is, keeps the row it holds.
- The pair teardown drops the removed pair's row.
- `shuttleengine.AccountKeeper` gains `HeldAccount`, a read-only view of a worktree's row, which the Claude engine implements.

### The board's account display

- The README shows each task's and note's own account as an `account:` line in its entry cell.
  A plain project shows its own account in its facts line.
  The Settings table gains an Account column with the root's and each beam's value.
- `lym board list --text` gains an account column with each entry's resolved value, marked `(inherited)` when a place above sets it.
  For a task whose worktree on this machine holds a row, it adds `, runs on <n>` when the row's account differs or the row says `auto`.
  A beam stop reads `account unresolved (beam <slug> not on this machine)`.

### Docs

- `docs/reference/claude-accounts.md` is rewritten around the numbered directories, the three values and registration per hub.
  It also covers inheritance up the project chain, rows, the `auto` pick, the fixed-account wait and the limit rule.
- The README names the `account` field, and the glossary gains an `account` line.
- `PATTERN-config-layers` and its background describe the project chain.
  The background drops "No board field carries a per-task beam setting".

## Design decisions

- An adopt whose new pair's account does not resolve stops the adopt and names the refusal's way forward.
  A re-run then finds the pair present, and the worktree's first launch resolves its row and refuses the same way.
- A fresh worktree drops its slug's old row before resolving.
  A resolution refused after the add then leaves no stale row for the resumed row to keep.
- The listing's account column is resolved only for `lym board list --text` run from a worktree of the hub.
  `find --text` and a run under `--board-path` show no account column.
- The plain project's `run_settings` test runs inside the board CLI's existing tier-1 `TestCLI` fixture.
  The upsert verb needs that fixture's seeded repository.

## Tests

- `TestTaskSettingChain` (hubgeom, tier 1) pins the chain over a real hub for these cases:
  - a task under a plain project under a beam;
  - a task with no worktree;
  - a done beam not on this machine;
  - a project loop, a dangling project link, a moved task and its recorded parent;
  - a slug the board lacks, and the prime alone.
  It also pins the pass-over for `beam.autonomy` and the stop naming the beam for `beam.account`.
- `TestLookupTaskSettings_BoardEntryPlaces` and `TestLookupAccount` (dobbyengine, tier 0) pin which place decides.
  - A plain project's `run_settings` reach its member task, and a nearer place wins.
  - A task's worktree file wins over its entry, and `beam.plan_ahead` on an entry is read with no worktree.
  - A moved task reads its new project's value, and an absent beam is passed over.
  - An entry's account sets `beam.account`, and an absent beam stops it with its way forward.
- `TestResolveWorktreeAccount_WritesOrRefusesTheRow` (battencli, tier 1) pins the creation side:
  - a missing `~/.claude-account1` stops the create naming the directory;
  - the prime set to 1 gives a row `1` on `1`, and a rebuild keeps it;
  - a new worktree over a surviving row writes from the current value;
  - an entry naming an unregistered number stops the create naming `lym config claude --layer machine`.
- `TestWire_CreateWorktreeResolvesTheNewWorktreesAccount` pins where the create row resolves, and that a refusal fails it.
- `TestListedAccount_Text` and `TestRenderToDisk_ShowsTheAccounts` (boardengine, tier 0) pin the listing cell and the README's account display.
  `ProjectRunSettings` in boardcli's `TestCLI` pins a plain project's `run_settings`.

## Merge danger

**Door:** one-way
**Blast radius:** board
