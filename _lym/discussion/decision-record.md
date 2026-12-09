## Goal

```markdown
## What was seen (`docs/research/tokens/spend-2026-12-02/report.md`, section 5)

In a fork fan, the first-spawned fork reads only the system prompt and tool prefix from cache, about 9.8k tokens,
and writes the parent's whole context again, about 100k tokens; every later fork reads it from cache.
Over 2026-12-02 to 2026-12-08 those misses cost $563 of $5,595 at API prices, 10.1 % of the week,
mostly in Code-Review reviewers and fixers, then Discussion and Plan.
The study did not establish why. Its leads:
the first fork starts while the parent's message still streams its later Agent calls,
and the week's one-hour cache writes are all in fork transcripts and none in main sessions,
so a fork may request a different cache lifetime or prefix than its parent (`claude.prompt_cache_ttl_roles`).

## What was decided (operator, 2026-12-09)

The cause must be found; the miss is too dear to leave.

## Study

- Find the cause from the week's transcripts and from how lym launches and spawns forks:
  compare the first fork's request prefix with the parent's and a later fork's
  (system prompt, tools, cache-control markers and lifetime, message order),
  and check the leads above.
- Confirm the cause with at most 2 spike fans of 3 forks each, on Sonnet at medium effort, in this task's worktree.
- Report in `docs/research/` the cause, the evidence and the change that removes the miss, with its expected saving.
  No code change in this run: the fix goes to a task of its own.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-09): Spike fans left out

Decision: The two spike fans the body allows are not run; the report rests on the transcript evidence and says the spikes were left out.

Rationale: The transcripts settle the cause (0 of 1,123 first forks missed before eb8ad64c5, 1,507 of 1,590 after), and the run cannot start an interactive claude session.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
