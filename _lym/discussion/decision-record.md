## Goal

```markdown
## Seen

The bench of 2026-11-28 (`docs/research/weaver/bench-2026-11-28/report.md`) ran one plan, board-viewer-server, and was ended there on the operator's word.
Weaver took 114m29s and $11.39 against Webster's 97m20s and $12.28, with batches grown up to 401k on Sonnet.
Webster forks start at 102k to 112k, which made one card per batch dear there; a Weaver batch session started at about 15k.
Each Weaver batch is a fresh session that loads the implementer role's skills and the hub's language skills, which a Webster fork inherits.

## Idea

Once Weaver runs one card per batch on a Haiku-led ladder, bench it again against Webster on the same plan the first bench ran (operator, 2026-11-28).
Haiku's speed and cost depend much on its effort level; medium is the usual level, high the alternative, and no other level is worth testing (operator, 2026-11-28).
In the operator's experience Haiku needs more attempts and iterations than Sonnet, and with them more time and tokens (operator, 2026-11-28).
A Haiku implementer is fair in cost as long as its sessions stay mostly under 100k context (operator, 2026-11-28).

Run it as darn docs, capped at one plan, one Webster run and three Weaver runs, no repeats.
The three Weaver runs all use the `identity` batch profile, one card per batch, and differ only in the ladder's first rung:
`haiku[medium]`, `haiku[high]` and `sonnet[medium]`.
The `sonnet[medium]` run separates the effect of one card per batch from the effect of the model.

## Report

Beside the first bench's numbers, report for each run:

- wall time and dollars;
- review findings;
- per card: attempts, ladder climbs, turns and gate runs;
- per batch: start context, the tokens its skill loads cost, peak context, and the tokens spent reading code, so code read again across batches shows;
- how many Haiku batches passed 100k context, and what they cost against those under it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-29): The bench session builds and runs its four bench pairs itself, two at a time

Decision: This session may do what weaver-bench-rerun did: lym fabric add four pairs wbr-c1 to wbr-c4 from this task's worktree, commit the tree of 6d3a916f4 in each, copy in the archived plan and decision record from archive/board-viewer-server/eff1cfcfd662, set the per-pair config, lym shed seed and lym loom step Preflight, edit status.json to put the run on Webster, pause after Webster, lym loom start, then one Burler review in each. Settings as proposed: c1 Webster at template defaults; c2 to c4 Weaver on the identity profile with first rung haiku[medium], haiku[high] and sonnet[medium], upper rungs kept at sonnet[medium] then opus[high]. Run two pairs at a time: c1 with c2 first, then c3 with c4. Leave the pairs standing for the orch to remove. Report wall times as load-dependent and lead with attempts, climbs, tokens and context figures.

Rationale: The operator approved this bench with its run cap. Load is 29 on 12 cores and the hub's top priority is gate load and landing rate, so four extra runs at once would slow every other run; the bench's main figures are attempts, tokens and context, which load does not change, so pairing c1 with a Weaver run keeps one like-for-like wall-time comparison.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
