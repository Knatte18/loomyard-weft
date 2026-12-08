# Raddle: fewer, larger parts; run count and parts bound checked

Raddle split a Sketch for a mechanical C# project split (every move by `git mv` and a mapping-table tool) into five serial tasks on the same projects, so the work paid five full run overheads for what one tool run per phase does.
This change makes the split prefer fewer, larger parts, and makes the cost of each extra part visible to the approver and checked.

## What changes

The proposal checks in `internal/raddleparser` gain two rules, pinned in `contracts/specs/raddle-proposal-spec.md`:

- `cost-runs` refuses a proposal whose `cost.line` states no `<N> runs` equal to its number of parts, since each part is filed as one run.
- `parts-over-bound` refuses a proposal of more than three parts unless the new optional top-level key `parts_reason` says why each part past the third cannot merge into another.

Raddle-File skips both, as it already skips `cost-line-sum` and the edge checks: the approval weighed them.

The raddle stencil (`contracts/stencils/raddle/raddle-template-agent.md`) now tells the agent:

- parts that must run in series on the same packages stay apart only when their merge would exceed what one run builds;
- mechanical work a tool or script does, such as moves by `git mv`, a rename across files or a rewrite driven by a mapping table, is one part that writes the tool and runs it phase by phase, never one part per phase, step or batch of files;
  its size is the tool's lines and the hand edits it leaves, never the lines it moves or writes, so a large move no longer trips the darn size cut and forces a split;
- file at most three parts, and state in `parts_reason` why when a split needs more;
- state in `cost.line` the run count and the fixed cost each run pays.

The orch role's split approval (`contracts/orchrole/orch-role.md`) now names such merges when it answers a split.

## Design decisions

- The bound is a named constant, `partsBound`, set to three, not a config key: the requirement asks for a default raised only with a stated reason, and `parts_reason` is that raise.
- The per-run overhead is asked for in the stencil, not checked: its figure comes from the cost report's cells and may read "too few runs", so only the run count is checkable.
- Both new checks are skipped at filing, so a proposal approved before this change still files.

## Tests

`TestCheck` gains rows for a misstated run count, a split past the bound, and one past the bound with a reason; the filing-skip row now also covers both new checks.
`TestParse_OptionalKeys` pins the JSON form of `parts_reason`.
The proposal fixtures in `internal/raddleparser`, `internal/loomshed` and `internal/loomcli` state their run count.

## Merge danger

**Door:** one-way
**Blast radius:** raddle

A proposal written with `parts_reason` is refused by an older binary's parser, which refuses unknown keys, so a revert leaves such a proposal in the raddle store unreadable to the reverted code.
