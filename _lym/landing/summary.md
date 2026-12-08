# Raddle: fewer, larger parts; run count and parts bound checked

Raddle split a mechanical C# project split (every move by `git mv` and a mapping-table tool) into five serial parts on the same projects,
so the work paid five full run overheads for what one tool run per phase does.
This change makes the split prefer fewer, larger parts, and makes the cost of each extra part visible to the approver and checked.

Closes #410

## What changes

The proposal checks in `internal/raddleparser` gain two rules, pinned in `contracts/specs/raddle-proposal-spec.md`:

- `cost-runs` refuses a proposal whose `cost.line` states no `<N> runs`, or whose first `<N> runs` differs from its number of parts, since each part is filed as one run.
  Only the first figure is read, so a later one, such as a cost cell's sample count, cannot pass a wrong run count.
- `parts-over-bound` refuses a proposal of more than three parts unless the new optional top-level key `parts_reason` says why each part past the third cannot merge into another.

Raddle-File skips both, as it already skips `cost-line-sum` and the edge checks: the approval weighed them.

The raddle stencil (`contracts/stencils/raddle/raddle-template-agent.md`) now tells the agent:

- parts that must run in series on the same packages stay apart only when their merge would exceed what one run builds;
- mechanical work a tool or script does, such as moves by `git mv`, a rename across files or a rewrite driven by a mapping table, is one part that writes the tool and runs it phase by phase, never one part per phase, step or batch of files;
  its size is the tool's lines and the hand edits it leaves, never the lines it moves or writes, so a large move no longer trips the darn size cut and forces a split;
- the package cut of a darn part counts only packages it edits by hand, never packages a tool only moves files into or out of;
- file at most three parts, and state in `parts_reason` why when a split needs more, chained parts the size cut forces included;
- state in `cost.line` the run count first, and the fixed cost each run pays.

The split approval in `contracts/orchrole/orch-role.md` now names such merges when it answers a split,
and weighs the run count, the per-run cost and, past three parts, the `parts_reason`.

## Design decisions

- The bound is a named constant, `partsBound`, set to three, not a config key: the requirement asks for a default raised only with a stated reason, and `parts_reason` is that raise.
- The per-run overhead is asked for in the stencil, not checked: its figure comes from the cost report's cells and may read "too few runs", so only the run count is checkable.
- Both new checks are skipped at filing, so a proposal approved before this change still files.

## Tests

`TestCheck` gains rows for a misstated run count, a wrong run count followed by a cell's matching sample count, a split past the bound, and one past the bound with a reason;
the filing-skip row now also covers both new checks.
`TestParse_OptionalKeys` pins the JSON form of `parts_reason`.
The proposal fixtures in `internal/raddleparser`, `internal/loomshed` and `internal/loomcli` state their run count.

## To check by hand

- `contracts/stencils/raddle/raddle-template-agent.md`, first bullet of Step 3 and the three-part bullet: the cut of a darn part past about eight packages into chained darns sat unranked beside the new rules that mechanical work is one part and a split files at most three parts.
  The package cut now counts only packages edited by hand, and chained parts the size cut forces count toward the bound and need a `parts_reason`.
  Confirm the text now settles which rule wins when a tool run spans more than eight packages; no second reading has confirmed the fix.

## Merge danger

**Door:** one-way
**Blast radius:** raddle

A proposal written with `parts_reason` is refused by an older binary's parser, which refuses unknown keys,
so a revert leaves such a proposal in the raddle store unreadable to the reverted code.
