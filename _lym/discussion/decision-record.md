## Goal

```markdown
## Operator decisions (2026-12-02)

- The implementer row gets one shared name that fits both implementers, rather than a name that changes with the implementer.
- The name is `Weave`, from `docs/reference/weaving-glossary.md`: the act both Webster and Weaver do.
  It sits close to `Weaver`, and the operator took it anyway, since the implementer shown beside it tells them apart.

## Seen (2026-12-02)

`keep-landed-run-records` was implemented by Weaver, but the board and the run's overview showed its state as `Webster`.
Tapestry's implementer row is named `Webster` (`NameWebster` in `internal/loomshed/loomshed.go`),
while the row runs either Webster or Weaver (`internal/weaverengine/doc.go`).

## Idea

- Rename the row `Webster` to `Weave`.
- The overview and the board show the implementer beside the row: `Weave · Weaver` or `Weave · Webster`.
- `docs/reference/weaving-glossary.md` marks `weaving` taken by the row, and lym's glossary gains the row's term.
- The rename is a task of its own: mechanical, by script, run alone with no other run in flight,
  since the row name sits in status files, recipe config, history and stencils.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): Scope widened: recipe config follows motif and jacquard

Decision: This run also does recipe-config-by-recipe, as its own commit beside the row rename. tapestry.yaml (internal/loomengine/tapestry.yaml) becomes jacquard.yaml with its keys unchanged under the new module name, and a jacquard run reads its implementer from jacquard.implementer. loom.yaml's discussion: block becomes motif config. Tapestry gets no config of its own: it runs motif's settings, then jacquard's. A hub that still holds the old file or keys is migrated, or refused with a way forward naming the new ones; the prime's hub value implementer: weaver in tapestry.yaml moves with it. Nothing else joins the change.

Rationale: Operator, 2026-12-02: both renames touch loom, webster and weaver, so one run saves a run's fixed cost and a landing, and the queue is quiet.

### Added after Discussion (parent, 2026-12-02): Scope narrowed back: recipe config stays out of this run

Decision: The decision 'Scope widened: recipe config follows motif and jacquard' is withdrawn. This run lands only the row rename and the implementer display, already committed. It moves no config file or key, adds no refusal of tapestry.yaml or loom.discussion, and the change description names no hand moves. The recipe-config move returns to the board as a note of its own.

Rationale: The writer found that lym moves keys only inside one module, so the move needs cross-module machinery in hubreconcile, configsync, profiles and run_settings, and a refuse-only variant would stop every lym on every hub until each layer is moved by hand. That is no mechanical rename and needs its own design.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - board-viewer-isrunstatus-three-fields (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
