```yaml
lens: fix-affected-set
outcome: reported
```

Task: the affected-set lens on the fix, checking that each set-shaped finding was covered at every member.

**Findings left unchecked:** none of the set-shaped ones (F1, F2, F5, F8, F9). F4, F6 and F7 have no set premise, so I ran no search for them. F3 was not fixed.

- **LOW**, changed text: `internal/loomcli/sharedbootstrap.go` `noStoredRecordStartRefusal`, now `"rm '%s'"`.
  The Record-Seed Stuck reason words the same "For any other pair, from its task worktree" recovery and still has `"rm %s"` unquoted, so the two texts now differ and the Stuck one still breaks on a path with a space.
  Evidence: `internal/loomshed/recordseed.go:91`, and `internal/loomshed/recordseed_test.go:123` asserts the unquoted `"rm ` prefix. `git log main..HEAD` lists no commit for `recordseed.go`, so this twin was already on main. `disagreeingSeedRefusal` (`sharedbootstrap.go:269`) is also unquoted, and the review already noted that one.

**Other sets, no finding:**
- **F1:** no `"RecordWrite"` literal remains in non-test Go or YAML apart from the constant and two comments in `entries_recordwrite.go`.
- **F2:** the three named errors now carry a way forward. The bare `return err` after `loomrecipe.NeedsStoredRecord` remains. I infer it is unreachable, because an unknown recipe should be refused before the bootstrap, but I did not verify that.
- **F5 and F8:** the stage doc, the start help and the `doc.go` Start section all mention the refusal.

**Tool calls (5):**
1. Grep for `RecordWrite` literals: the context's earlier search predates the F1 edit.
2. Added error returns in the branch diff: the context had not shown the full set of new returns.
3. Grep for `rm` seed-path sites: the context's earlier search covered only `loomcli` and `battencli`.
4. Grep of the docs for the seed stage and stored record: the context had not shown the `step.go` mapping or `doc.go`.
5. Read of `recordseed.go`, its branch log and the `doc.go` Start section: none was in context.
