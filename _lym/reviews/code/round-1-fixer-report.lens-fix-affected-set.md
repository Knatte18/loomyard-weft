```yaml
lens: fix-affected-set
outcome: reported
```

Task: lens fix-affected-set, checking that each fix covered every site its finding's premise reaches.

Unchecked findings: F4. Its premise is one site, not a set.

Findings:

1. **LOW**, `report.md:127`, "every case but plain tmux's first case each call, at 1071" (F6).
   - The 1071 figure belongs to the first case of each repeat, not of each call.
   - `report.md:90` says "each call gave two repeats", and the review says "plain_1 is 1071 in all six repeats".
   - "Each call" implies three 1071 measurements instead of six. The review's `fix` wording carried this in.

2. **LOW**, `report.md:200`, "The bytes per key are the same under reed and plain tmux, so the paint should cost the same" (F6).
   - This site was left as it was, while `report.md:26` now says "1070 bytes under reed and 1070 to 1071 under plain tmux".

3. **LOW**, `report.md:163`, "A plain tmux started from another Konsole tab sits alone in a scope of its own, at the same weight" (F5).
   - The new `report.md:160-161` says any other tab of that Konsole splits the Konsole scope's single share.
   - A plain tmux in such a tab therefore does not get a share of `app.slice` of its own. That holds only for a tab of a different Konsole process.

4. **LOW**, `report.md:36-37` and `summary.md:29-30`, "at the same CPU weight as each of the 24 scopes the agent panes run in" / "Each of the 24 agent panes has a scope of its own at the same weight" (F5).
   - Both still compare the tab scope's weight with the pane scopes.
   - Per the corrected `report.md:160`, the level that competes in `app.slice` is the Konsole scope, which holds the tab scope.
   - This assumes the pane scopes are children of `app.slice`; I did not verify that.

5. **LOW**, `summary.md:60-62` (F3).
   - "and busy cases with hidden windows writing 3 MB/s." is followed directly by "The four busy windows write about 3 MB/s together, ...", so the fix states the rate twice.

F1 and F2 have no missed sites. I found no remaining "parsing 7 MB/s" or "The lag comes from" wording.

Throwaway repositories created: none.

Tool calls:
- grep for MB/s, parse and read-count wording (F1): my context lacked a search across the changed files and the research index.
- grep for cause wording (F2): needed the post-edit sites.
- grep for byte-count wording (F6): needed the post-edit sites.
- grep for scope and share wording (F5): needed the post-edit sites.
- grep for repeat and measurement wording (F3): needed the post-edit sites.
