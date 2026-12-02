```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state.

**Pairs checked**
- D1 × D2 (directory resolving to `~/.claude`: D1 keeps the unset, D2 refuses to register it): held
- D1 × D3 (a legacy number read as its positional letter, which counts as listed): held at load
- D1 walk × D3 (the walk writes a letter, then the hub's list must carry it): **broken** (F-B)
- D1 × D9 (a resume of a run recorded on `default`): held, D9 relaunches it on a freshly resolved account
- D1 × D12 (an orch launched on legacy number 2 under setting `B`): held under a letter
- D2 × D5 (register and unregister against the machine-start reconcile of launchers): held
- D2 × D6 (rows and usage records naming `default` read as absent): held
- D2/D3 × D9 (the auto candidate set after the upgrade): **broken** (F-A)
- D3 × D12 (the `auto` usability check "of one of the hub's letters" after the upgrade): **broken** (F-A)
- D3 × D11/D13 (`set &lt;letter&gt;` pins only a listed letter): held
- D4 × D7 × D10 (operator sessions carry `--kind operator` and a launch id, and count only once active): held
- D6 × D9 (the usage-limit switch records the block, then picks with that account excluded): held
- D7 × D8 (no sample without `--launch`; a rise counted only between samples that both hold an active launch): held
- D7 × D10 (the reservation id is the first launch's `--launch` id; its first status line call removes the reservation): held, also when D9 picks afresh after a lapse
- D8 × D10 (reservations added to the burn, admission in one lock hold): held
- D8 per-hub Machine keys × D10 machine-wide ledger (two hubs on different targets): held, accepted in Rejected alternatives
- D9 × D11 (the usage-limit relaunch reads the resolved setting, and a pinned letter waits): held
- D9 × D14 (the pick record written by the launch and the usage-limit relaunch feeds the board cell): held
- D11 × D13 (`set` in the prime writes the previous tasks' account into an unset task_account): held
- D12 × D13 (a detached relaunch, and the beam-up check under a letter or `auto`): held
- D15 × D3 (letters this hub maps to each number): held
- Criteria D1, D3, D6, D8, D9, D10, D11, D12 and D13 against their decisions: held
- Constraints (config-layers, lym-files, provider seam, child processes, daemon wakeups) against the decisions: held

**Findings**

F-A — BLOCKING, design, `_lym/discussion/decision-record.md:68` (D3), with D9 at line 166 and D12 at line 220
- Summary: after the upgrade, `auto` silently narrows to account 1 on a machine whose hub sets no legacy number.
  - D3 defaults claude.account_letters to `[A]`, and the D1 walk adds only letters it writes.
  - D2 retires claude.registered_accounts without seeding the hub's letter list from it.
  - D9's candidates and D12's `auto` check are "the hub's letters". So on Neve, where the prime and the scribe hub run `auto` (board entry: "With `beam.account: auto`"), account 2 is no candidate.
  - Every `auto` run and orch moves to account 1. D10 then holds dobby's starts when account 1 is spent, and D12 relaunches an `auto` orch on account 2 onto account 1 at every beam-up.
  - This contradicts D3's rationale ("makes Neve's existing `1` and `2` into `A` and `B` with no machine file write") and D9's purpose of spreading sessions over the accounts.
- Fix: decide how the hub's letter list is seeded at the upgrade. Either the walk adds the positional letter of every number the hub's retired claude.registered_accounts or the machine registry held, or the default list is the positional letters of the registered numbers. Add the case to the D3 or D1 criterion.
- Evidence: decision-record.md:68, :77, :166, :220; `accountconfig.go:78` (today's candidates are every registered number); board entry body ("With `beam.account: auto`").

F-B — MEDIUM, consistency, `_lym/discussion/decision-record.md:41` (D1)
- Summary: D1 has the walk add a letter missing from the hub's list "in the same commit", which cannot hold for a beam.yaml rename.
  - The hub's list sits in the hub's tracked default claude config in the Bolt checkout. A worktree's beam.yaml rename is committed with that worktree's own reconcile, in another checkout.
  - If the worktree's commit lands and the Bolt write fails or comes later, D3 refuses the now-lettered value, since a letter written as a letter that the list lacks is refused.
- Fix: in D1, order the list's commit before the renames that write the letter, or state that the walk writes the letter into the hub's list in the Bolt commit before any worktree's or entry's rename. Name the order in the D1 tier1 criterion.
- Evidence: decision-record.md:39–41, :68, :72; `hubreconcile/walk.go:346` and `:406` (`reconcileWorktree` commits the worktree's renamed values in that worktree); `walk.go:450` (`carryMovedRunSettings` writes the board).

Tool calls: none.
