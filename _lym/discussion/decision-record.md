## Goal

```markdown
## Goal

A run's session analyses with lym's own verbs, or with a helper in its repository's own language.
It never writes or runs an ad hoc script in another language, such as a Python script in a Go repository,
and it never reads lym's record files, such as `_bolt/.lym/gate/runs/*.json`, in place of the verb that reports them.

## Found

T12 bench-tier-times-neve-septim wrote `.scratch/analyze.py` and ran it over `_bolt/.lym/gate/runs/*.json`,
where its decision named `lym gate report`.

## Change

- Add the limit to `contracts/stencils/loom/loom-fragment-run-limits.md`, with who acts in the run's place:
  a figure a lym verb lacks is named in the run's report, and the orch files it as a note.
- Have `internal/shellguard` refuse a run session's call of an interpreter for a language the repository does not use,
  with the repository's language read from what lym already knows of it (its scoper or project rows), by lym code.
  The refusal names the way forward.
- Fold the proof into an existing shellguard table test as rows; add no new test function.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a9787b -->
- Ruled by arbiter on 2026-12-19, on finding F6, at round 1 at Code-Bouncer of run run-scripts-in-repo-language: Option (b): add no foreign-script row when the hub's language row lists no source extension (the none row). Such a hub keeps every interpreter, perl, ruby and php included. Add a TestRows_PatternsDenyAndAllow row that pins this. Hubs whose row lists source extensions keep the refusal and its steer unchanged.
<!-- /lym:ruling arbiter-r1-a9787b -->
