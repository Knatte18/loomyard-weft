# Move orch rules into the orch role and cut the board policy

Each orch and heddle rule now stands once in the shipped text, in the place the placement rules in `internal/heddleengine` give it.
The repository and operator heddle entries are applied after this lands, since writing them earlier would drop the shipped rules from the orch until the new `lym` is installed.

## Orch rules

- The rules that hold for every hub move into the orch role under `contracts/orchrole`:
  - `orch-role.md`: the `land_notice` exception for "when X lands, do Y", keeping adopted runs paused, project membership read from `lym board get`, the fast lane, bench worktrees through `lym fabric add`, never hand-editing a file lym manages, and running `lym loom decision add`, `lym loom circling` and `lym loom resume` in the background.
  - `role-run-calls.md`: settling at a review's hard cap under full autonomy, where `circling accept` is refused over an open BLOCKING entry.
  - `role-findings.md`: the repository's orch rules hold only what holds for that repository alone.
- The `orch-role.md` motif line now points at the board policy's threshold, replacing "tapestry-sized".
- `lym orch rules --from` writes the entry `repo-orch-rules`; `orchRulesSlug` in `internal/orchcli/rules.go` is renamed to match.
  A hub that still has an `orch-rules` entry keeps it rendering.
  The next write removes that entry, and the new one takes its render order and its `when` condition, so the rules never render twice.
  A blank file clears either entry.
  `internal/orchcli/rules_test.go` covers the takeover of order and condition, and the clearing of a legacy entry.
  The help text and `doc.go` name the new slug and the takeover.

## Board policy

`internal/heddleengine/board-policy.md` is cut and reordered into notes, tasks, recipes, profiles, benches and measurements, entries a run holds, and the board session.
Each rule appears once.
The orch's exceptions under halts and full autonomy are dropped, since the autonomy stencils under `contracts/stencils/autonomy/` give them, as is what the `ly:board` skill already says.
The reference to "its autonomy file" now points at the autonomy mail.

- The motif threshold replaces "tapestry-sized work":
  propose a motif only when the work is expected to split into three or more tasks, or its design needs a Discussion with the operator;
  otherwise darn, with profile `solid` when it needs more review.
- The policy lists every profile `lym board profiles` shows, `lean` and `driver` included, with when to choose it and no model or bound.

## Small overlaps

- Step 1 of `lym-plan-edits-before-gate` (in `shipped.json`) refers to the batching rules instead of repeating them, and keeps only the second-round limit.
- `darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md` no longer tell a writer to file an after measurement as a note.

## To check by hand

- The heddle entry changes are not in this diff and must be applied after landing and after the new `lym` is installed:
  write `repo-orch-rules` with `lym orch rules --from` holding only `update-plugins.sh`, pushing `main` after `lym gate test --upto 2`, Codex disabled, OSL-1046 and the sandbox hubs `lyt`, `cs` and `sbone`;
  add one operator-layer entry `operator-rules` (the Norwegian words never used, files and machine names in English, "er stuck" as a go-ahead, few broad tests over many narrow ones, naming an entry by its handle and slug with what it does);
  remove `orch-operator-rules`, `operator-profile` and `motif-threshold`, and drop the rules a shipped text already gives.
  Nothing in the change tracks that step, so confirm it is done.
- Run `lym orch rules --from` once on a hub that still has an `orch-rules` entry and confirm that `lym heddle get repo-orch-rules` shows the new text and `orch-rules` is gone.

## Merge danger

**Door:** two-way
**Blast radius:** heddle

The radius is the shipped text that renders into session prompts:
the orch role, the board policy and `lym-plan-edits-before-gate` in `internal/heddleengine`, and the two darn stencils.
`lym orch rules --from` in `internal/orchcli` also removes a legacy `orch-rules` entry from the heddle store on a write.
