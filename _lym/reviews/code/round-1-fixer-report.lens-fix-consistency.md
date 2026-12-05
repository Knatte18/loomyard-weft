```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 wording change in `role-autonomy.md` against its sibling texts.

No findings.

The new line 312 ("Report every status line in your pane only, a released line included") agrees with its siblings:
- `role-slack.md:21` keeps "open every reply meant for the operator with `[operator]`". The narrowed pane-only rule no longer contradicts it, which was the point of F1.
- `role-slack.md:22-23` already says a status line stays in the pane, "as Reaching Slack in `role-autonomy.md` says".
- `role-autonomy.md:247` and `role-triage.md:34` both call the line a status line that never opens with `[operator]`.

The edit leaves no twin phrase elsewhere. A grep for "every other line", "pane only" and "never opens with" over `contracts` and `docs` found only unrelated hits.

I left the `docs/overview.md:1059` mention of the turn-end hook filter unchecked, because the fix did not touch it.

Tool calls: 1. A grep for sibling phrases plus `sed` of `role-slack.md` lines 15-25, because my context held only `role-autonomy.md` 295-313. I created no throwaway repositories.
