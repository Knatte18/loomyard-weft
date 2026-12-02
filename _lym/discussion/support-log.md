# Support log — recipe-config-by-recipe

## Interview

### Turn 1 — research (autonomous, no operator)

Read the entry, the board, `config-version-skew` and `lean-jacquard`, and `lym loom peers`; no `Decision for recipe-config-by-recipe:` note exists.
Three research subagents reported:

- Move machinery: `configengine.Spec.MovedKeys` is one module only; `configsync.moveOldKeys` runs it on worktree, local and hub base files from every reconcile; `configreg.MoveSettings` carries it to `run_settings` and profiles blocks per module; no cross-module move or module rename exists; a file of an unregistered module is never read.
- Readers: `tapestry` and `loom` are per-worktree; jacquard's recipe yaml is the one recipe naming `tapestry.*`, motif's the one naming `loom.discussion.*`; no recipe-to-module lookup exists.
- Stored values: `_bolt` holds `tapestry.plan.max_bounces: 2` and `loom.discussion.reviewer_fan`; worktrees hold `implementer: weaver` and local discussion bounces; no live board entry holds `run_settings`; `implement-row-name` left no record beyond this entry's text.

Checked myself: neither module has a `CategoryMachine` key; motif's rows are the Discussion rows alone; the PATTERN rule-text cap is 280 and the current `PATTERN-config-layers` line is 276.

### Turn 2 — design picks

Each question settled as an auto-pick; see the question ledger.

### Turn 3 — lens review

Every lens returned a report: interactions, existing-paths, bound-breaker, walkthrough, board-scope, leanness.

- interactions F1, existing-paths F1, walkthrough F1 (BLOCKING, merged): a reconcile prunes `loom`'s `discussion:` block in `loom`'s turn, before a `motif`-owned move. Fixed: D2 runs every cross-module table before any module's move or prune pass; acceptance adds `lym config reconcile --apply` and the local values.
- interactions F2, existing-paths F2, bound-breaker F3 (MEDIUM, merged): the flat `discussion_*` names had no owner. Fixed: D1 drops them from `loom`'s table and D2's table maps each to its `motif.discussion` path; acceptance adds a flat loom name.
- bound-breaker F1 (BLOCKING): an older build refuses a settings block naming an unregistered `jacquard` or `motif` module, so the record's "degradation, not a failure" claim was false. Fixed: Constraints states the failure and its bound; Open risks hands it to `config-version-skew` and the parent's ordering call.
- bound-breaker F2, existing-paths F3 (MEDIUM, merged): `PrepareRunSettings` at run seed and the profiles check refuse an old name an older build wrote after the walk. Fixed: D4 moves old names in memory on every settings-block read; D5's bound covers it; acceptance adds it.
- interactions F3, bound-breaker F4, walkthrough F2, existing-paths F4 (MEDIUM, merged): `ReinterpretJacquardBlocks` would copy `motif` into a `jacquard` recipe block. Fixed: D4 leaves `motif` out in either order; acceptance checks it.
- interactions F4, walkthrough F3 (LOW, merged): the stub wording contradicted itself and no module turn owned the old files. Fixed: D3 names the operator's reconcile as the one remover, and D2's pass, not a module turn, handles `tapestry` files.
- walkthrough F4 (LOW): the new modules' hub files were unmentioned. Fixed: Constraints states the walk's `SeedDefaults` seeds them.
- bound-breaker F5 (LOW): nothing triggers the reconcile for a stray file-layer value. Fixed: D5's bound lists the reconciles that move it.
- bound-breaker F6 (LOW): "new path wins" drops an older build's later write unsaid. Fixed: D2 says so.
- leanness F1 (LOW): plan-writer note repeated D4. Fixed: cut.
- leanness F2 (LOW): D2 rationale argued a rejected alternative. Fixed: cut the clause.
- leanness F3 (LOW): the no-live-run_settings fact said twice. Fixed: dropped from Open risks and D4.
- leanness F4 (MEDIUM), board-scope F1 (LOW), merged: the `lean-jacquard` path bullet is no risk. Fixed: dropped.
- leanness F5 (LOW): dated tuned-values bullet duplicated. Fixed: cut; the skew bullet keeps the examples.
- leanness F6 (LOW): Auto-mode assumptions restate decisions. Fixed in part: bullets now point at decision ids; the section is required.
- leanness F7 (LOW): no change asked. No action.
- leanness side note that only one fork was spawned: rejected, all six lenses were spawned in one message and all six reported.

## Rejected alternatives

- Refuse the old names at load with a way forward: the entry rules it out, since it stops every lym until each layer is moved by hand.
- Keep `tapestry` registered as an alias module read beside `jacquard`: two names for one setting forever, and a precedence rule between them.
- Remove the hub base `tapestry.yaml` once moved: an older build's strict load then fails on an absent base, the failure class of issue #362.
- Leave the old hub file's keys in place for older builds and copy them once: a later unset at the new path would be undone by the next copy, or the copy needs a once-marker that worktree files do not have.
- Top-level `motif.<key>` instead of `motif.discussion.<key>`: loses the segment name the review helpers key on and breaks the symmetry with `jacquard.plan.*`.
- Move `loom.raddle` to `motif` too: raddle is its own recipe with its own profile block; the entry names only `loom.discussion`.
- Refuse a stray old path at a default or worktree layer load: an older build on another machine writing the hub file would halt every run on the newer machine.
- Put the cross-module table on the old module so its own turn moves the block out before it prunes: `tapestry` is no longer a registered module and has no turn, so the two moves would need two mechanisms.
- Keep the old `tapestry` and `loom.discussion` blocks in `profiles.yaml` beside the new ones for older builds: two copies to keep equal, and a precedence rule between them; the older-build failure goes to `config-version-skew` instead.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 Key shape of `motif`: auto-pick `motif.discussion.*`, keeping the segment name.
- Q2 Mechanism: auto-pick a cross-module move table on the module spec, applied at the in-module table's sites.
- Q3 Old module's files: auto-pick remove emptied worktree and local files, stub the hub base file, operator's reconcile removes the stub.
- Q4 Stray old path at load: auto-pick warn at default and worktree layers, refuse at the local layer, as for any key the template lacks; reads of `run_settings` and profiles move old names in memory (after lens review).
- Q7 Where the cross-module pass runs: auto-pick ahead of every module's own move and prune in a reconcile (after lens review).
- Q5 Scope of `loom`: auto-pick move only `discussion`; `raddle`, `review`, `code`, `split` stay.
- Q6 Ordering against `config-version-skew`: open, for the parent at the split; recorded under Open risks.
