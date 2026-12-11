## Goal

```markdown
## Seen

`docs/sandbox-hub.md`, under "GitHub Wiki Initialization", says the board repo is the records repo's GitHub wiki,
and that the wiki must be enabled and hold a page before `lym fabric clone`.
That is Millhouse's layout: lym keeps the board and records in the weft repository, as the loomyard hub's Bolt remote `loomyard-weft.git` shows.
The orch followed the doc on 2026-12-11 and asked the operator to create a wiki page lym never uses.

## Idea

Rewrite the prerequisites in `docs/sandbox-hub.md` to name the weft repository that `lym fabric clone` takes,
and sweep `docs/` for any other place that says lym stores anything in a wiki.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): No test seam: the fault is wording in docs only

Decision: The fix rewrites docs/sandbox-hub.md, docs/sandbox-howto.md and any other doc that says lym keeps the board in a GitHub wiki; no failing test is written first, and no test pins the doc wording.

Rationale: No code behaves wrongly: lym keeps its board and records in the weft repository, and only the docs say otherwise, so no test can fail on the merge base.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
