## Goal

```markdown
A park lift and a raddle filing made on different machines' boards meet only in the board replay (internal/boardengine/replay.go, the save near line 613). The replay merges the park as a field and runs no release, so a part filed draft under that park stays draft. It is never offered (internal/autonomyengine/release.go offerDrafts skips filed drafts) until someone releases it by hand. Run raddle-files-rel-followup-772b50 accepted and documented this gap (finding F3), since closing it changes the replay's merge contract: the replay runs the park and raddle store rules only on a direct write. Closing it means calling releaseUnparkedRaddleParts in the replay against origin's pre-replay task list and the store after it, with the raddle store read after the store files are applied, then stamping the releases.

The arbiter of run raddle-files-rel-followup-772b50 left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Option (a): accept the gap. A park lift and a raddle filing that meet only in a cross-machine replay leave the part draft, because the replay runs no park release, just as it runs no other park or raddle store rule (internal/boardengine/doc.go:587). The fixer adds this to the park-release paragraph of internal/boardengine/doc.go (lines 315-319): the replay merges the park as a field and releases nothing, so such a part stays draft until someone releases it by hand. No code change.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
