## Goal

```markdown
Imported from [issue #455](https://github.com/Knatte18/loomyard/issues/455).

**What happened.** A task's Method asked the darn writer to run `lym gate test --tier 2 --host farm ./...` three times.
The gate refuses a run agent's tier2 call that names no package, so the Method could not run as written.
The parent replaced it with reading other runs' records, "which cost a wait of more than eleven hours for a single qualifying run."

**Why it is abnormal.** The task was scoped and started with a step its own agents are never allowed to take.

**What to do.** Check at entry scoping for whole-tree tmux-tier calls asked of a run agent, and refuse or reroute them there.

Provenance: farm-tier2-after-throttle/Darn-Write.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-e6afc6 -->
- Ruled by arbiter on 2026-12-14, on finding F2, at round 1 at Code-Bouncer of run scoping-whole-tree-tier2: Keep the warning, with its two named ways forward, as the reroute the goal asks for. It matches the board's warn-not-refuse handling of outside-run steps, and the raddle filing mails it to the parent at entry scoping, so no refusal of the write is built.
<!-- /lym:ruling arbiter-r1-e6afc6 -->
