```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each set-premised finding's search to check that the fix covers every member.

**Findings left unchecked:** none of the set-premised ones (F1, F3, F4, F7, F8, F10). F2, F6 and F9 are single sites, and F5 is a decision finding the fixer leaves alone.

**Findings:**

- **LOW:** `pattern/PATTERN-stencil-ownership.md:100`, under "Spawn color", still says "lym types the provider's color command."
  - This is the same stale-`/color` set as F1 and F10, but in a pattern rule that the code now contradicts.
  - Neither the fix nor the branch touched `pattern/` (`git diff b10969489~4 --stat -- pattern` is empty), and the review did not name this line. It is therefore a leftover member of the set rather than something the fix broke.
  - The surrounding bullets (segment on the launch spec, reed tint, no stencil asks) still hold, so only that bullet needs to go.

**Searches with no other gaps:**

- **F1:** no other stub script waits on a typed colour line. `internal/creelcli/smoke_tmux_test.go` has a generic line-echo loop with no colour dependency.
- **F3:** the only rendered golden carrying the rm pattern is `settings-golden.json`, and it is regenerated in the change set.
- **F4 and F7:** no leftover colour symbols; `reload_step` appears only in `internal/orchengine/state.go`. `PeekState` (used by `beamcli/orchview.go` and `battencli/overvieworch.go`) skips the new normalisation. The earlier `reloadStep` search showed no reader of the step outside `orchengine`.
- **F8:** `docs/overview.md:761` is the only live doc that states the computed-rm rule. The other hits are dated research records.
- **F10:** the other `/color` mentions are in `docs/research/**`, which are dated records.

**Tool calls:**

1. Grepped Go files for stubs that read lines and for `/color` mentions: my context lacked a repo-wide list.
2. Grepped markdown and YAML for rm-rule and colour wording: my context had only `overview.md:761`.
3. Grepped for leftover colour symbols and `reload_step`: this had not been searched after the fix.
4. Ran `git diff b10969489` (stat and the golden's head) and grepped for goldens holding the rm pattern: my context lacked the list of rendered goldens.
5. Read the creel stub, the pattern file's "Spawn color" section, the `pattern/` diff stat and the `PeekState` callers: none of these were in my context.

I created no throwaway repositories.
