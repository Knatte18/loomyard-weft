```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix change set (F1–F4, F6, F7).

**Findings left unchecked:** none of the fixed ones. F5 is decision-class and was not the fixer's to cover.

1. **MEDIUM.** `contracts/orchrole/role-autonomy.md`, Full autonomy opening ("leaving only what the two sections below leave waiting"), against Triage of bug notes.
   - The fix dropped the global rule "leaving only a note that waits on something outside lym". The outside-lym wait, with F6's transitive form, now appears only in Releasing every other note, which excludes bug notes.
   - The Triage section has no outside-wait rule. A bug note that waits on a credential or another machine, directly or through `depends_on`, is now bundled and released. Before the fix, the opening barred that.
   - `internal/heddleengine/board-policy.md` ("Only what those rules leave waiting waits") defers to the same rules, so it loses the bar too.

2. **MEDIUM.** `role-autonomy.md`, Releasing's "A task in any other project is released only through that project", against its twin in Triage (F3's set: sites that release a project member).
   - Triage still says "It stays in the project of the kept note, or the project the hub's board rules name for bundled fixes." followed by "Then release it."
   - That releases the member alone, even when the bundled-fixes project is held whole under the new rule. Projects are still handled two ways.

3. **LOW.** `role-autonomy.md`, Triage's "Its `depends_on` names each running or released task carrying one of its module labels." (F2's set: `depends_on` chaining bullets).
   - Triage did not get the same-pass clause or the cycle exception.
   - Its groups are keyed by package, but two bundles can share a module label. The bullets don't say that each bundle is released before the next is promoted, so two bundles of one triage line can end up unchained.

4. **LOW.** `internal/loomengine/raddletable.go:58`, with `internal/loomshed/raddlefile.go:636-640` and `raddlefile_test.go:298` (the sites for F7's "operator releases", and F3's project release).
   - These still say every filed task is a draft "which the operator releases", "so a project can be made a beam before any of its tasks starts".
   - Under `full` the orch now releases draft tasks, and with F3 whole projects, on its next turn. The operator's release is no longer the only one, and the project can start before it is made a beam.

The other searches turned up no further uncovered member for F1 or F4. `orch-role.md:473` (no exploration as a background agent) and `glossary.md` still agree.

Tool calls (5):
- `git grep` for "operator releases": F7's set spans files my context had not shown.
- `git grep` for bench, spike and "operator approves": F4's sites outside the files already read.
- `git grep` for project release and draft task: F3's sites across the markdown.
- `git grep` for full autonomy outside `role-autonomy.md`: other descriptions of the triggers and releases for F1–F6.
- `sed` on `orch-role.md:471-480` and `raddletable.go:52-62`: the grep lines lacked their surrounding text.

No throwaway repositories were created.
