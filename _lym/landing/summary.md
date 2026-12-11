# Narrow every Finalize tier to the diff; run the whole tree on a schedule

Finalize ran tiers 1 and 2 over the whole tree on nearly every landing.
It narrowed its call with `--diff` only when the merge-in brought no parent commits and another verify had already passed the same tree.
After a merge-in that brought parent commits it added `--tier0-base`, which narrows tier0 alone.
On a hub whose higher tier covers tier0, as tier2 does here, tier0 never runs on its own, so that flag narrowed nothing.

## What changes

- **Finalize narrows every tier.**
  `gateAndFix` now adds `--diff` whenever the finalize key has scope `all` and the change trusts a narrowed gate.
  Every tier then runs over the packages the change reaches and their dependents.
  The cases that force a whole run stay as they were: a beam's landing, no merge base read before the merge-in,
  a `gate.risk.high_paths` path, and an untrusted file such as a template a test reads by path.
  A tree-scoped call keeps its targets.
- **The fixer and the fix review verify with the same call.**
  The narrowing is set on Finalize's own gate at the start of each gate pass, so the fixer's verify records its pass under the narrowed command.
  The next pass over that tree then skips its gate instead of running a narrowed call the whole-tree pass did not cover.
  Each pass decides the narrowing again, so a fixer change that touches an untrusted file runs the next pass whole.
- **The whole tree runs on a schedule.**
  The prime's dobby now renders the board tidy's upkeep checks as a list of gate calls.
  The list holds the marked `upkeep` tests under a language row with Go's extras, as before,
  and the `adopt` key's whole-tree call once the hub declares a tier.
  The board-tidy agent on the main branch runs them in turn every `beam.board_tidy_every` landings and files a note per failure.
  `Deps.UpkeepCall` becomes `Deps.UpkeepCalls`, and the upkeep stencil fills one list item per call.
- **The droppable-exemption notice follows the whole run.**
  A call of the `adopt` key over the whole tree now notices an exempt package that ran within `gate.package_budget_sec`,
  as a whole finalize call did; whole finalize calls are now rare.
- **Removed:** the `--tier0-base` flag of `lym gate test`, with its refusals, `gateslot.Tier0BaseCall`, gatecore's tier0-base shares,
  and `verifytree.PassesOnTree`, which only the old "another verify passed this tree" rule read.
- `gateslot.AdoptGateKey` names the `adopt` key in place of its literals.
- The study's preamble and index entry mark rank 2 as acted on.

## Design decisions

- **The narrowed call diffs from the merge base after the merge-in, not before it.**
  `--diff` takes the merge base of the task head with the parent branch, so it covers the task's whole change on the merged tree.
  A break between a parent commit and the task's change shows in a package that reaches the task's change, which the call runs.
  The command string is the same on every pass, so the verified-tree record skips a pass over a tree an earlier pass already ran.
  The pre-merge merge base still decides whether narrowing is trusted, so a parent commit that touches a high-risk or untrusted path forces a whole run.
- **The scheduled whole-tree run uses the `adopt` key, not the finalize key.**
  On the main branch the finalize key's `gate.tiers.<tier>.diff_only` tier4 would run whole, against real GitHub.
  The `adopt` key is already the hub's whole-tree check, and this hub lists tiers 0 to 2 on it.
  The template comment now says that `adopt` lists every tier `finalize` lists bar its `diff_only` ones.
  Tests marked `//lym:only parent-align finalize`, such as the `cmd/lym` guards, are skipped by the `adopt` call;
  they keep running at landing, through the guard step of every narrowed call.
- **The batch chain gate still runs whole.**
  A batch lands several runs at once, as a beam's landing does, so its gate keeps the key's call as it is.
- **Starting Describe beside Finalize is left out.**
  PR-Review builds the pull request's title and body from the change description, so Describe has to finish before it.
  A Describe session beside Finalize would also race its merge-in, merge fixer and clean checks in the same worktree.
  That move needs its own design.

## Tests

- `TestFinalize_NarrowsTheGateToTheDiff` now pins a narrowed call both for an unmoved parent and after a merge that brought parent commits.
  It also pins the whole call for an untrusted file, no merge base, a key of scope `diff` and an unreadable gate config,
  and that a fixer after a failed narrowed gate verifies with the narrowed call.
  The rows about another verify's pass of the tree went with that rule.
- `TestHubDobbyDeps_PrimeTidyShuttle` pins the prime's upkeep calls: none with no tier under the none scoper,
  the upkeep call under the go scoper, and the `adopt` call added once tier0 is declared.
- The board-tidy tests pin that the prompt lists every rendered call.
- A budget row pins the droppable notice on a whole `adopt` call.
- The `--tier0-base` tests in gatecli and gatecore, and the `PassesOnTree` assertions, went with the code.

## Merge danger

**Door:** two-way
**Blast radius:** landing
