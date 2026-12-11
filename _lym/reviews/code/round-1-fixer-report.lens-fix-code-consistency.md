```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency self-check of the round-1 fix change set.

Findings whose set I left unchecked: none.

**LOW** — `_lym/landing/summary.md`, `## Tests`, the `internal/creelengine/tenting_test.go` bullet.
The bullet's list of rows is stale.
It reads "store-level rows (tented EXTERNAL, a hub program, replies, an unreadable receiver record)" and "the Slack budget with who counts".
The fix added inject, own-session inject and forward rows to `TestStore_TentedSenderMail`, and `ARefusedSendSpendsNothing` to `TestStore_TentedSlackBudget`.
The fixer updated the same file's "What changes" bullets for both behaviours, but not this one.

Outside my scope, since the review never asked and the fix did not worsen it: a tented holder's `Forward` to `<shortname>:SLACK` spends no Slack budget.

Tool calls:
1. Grep for the tented-mail, budget, revival and old-test-name wording across `.go`, `.md` and `.yaml`: my context lacked the full set of sibling statements.
2. Grep for `creel.yaml`, "does not know the field" and the revival run-record wording: it reruns the F6, F9 and F3 sets.
3. Read of `internal/creelengine/receive.go` around line 139: my context had not shown that sibling mixed-version comment, which agrees with the F9 change.
