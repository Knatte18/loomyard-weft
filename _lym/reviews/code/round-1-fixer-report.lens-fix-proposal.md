```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1–F4 as the fixer carried them out. Result: no findings.

- **F2 (`tried` map):** I found no case where it is wrong. A lane task skipped at its first place, for a run going, a pause, a backoff, a hub-cap `break` or the task-limit `break`, is never marked, so it is still weighed at its queue place. A task whose spawn succeeds is skipped by the `d.flights` check. A task that `heldStart` refuses is not marked either. Its second pass through the loop only repeats a no-op `recordRefusal`, because the notice is already recorded. That repeat is not new.
- **F4 (dry notice with a run going):** I found no breakage. `startableIn` reads the pre-start `tasks` snapshot, so a lane task started this tick still counts as startable and the notice comes on a later tick. The dry-episode record in `State.DryLanes` keeps one notice per episode, so a run ending adds no second notice. A project with no member tasks or only drafts also reads as dry. That was already so before the change.
- **F1 and F3:** these are text changes. The SKILL.md claim that `lane` is settable with a board write and cleared with `""` matches the boardengine doc: the lane is refused for a non-project kind or a value other than `fast`, and empty is allowed.

Tool calls made: none. My context already held every changed file.
