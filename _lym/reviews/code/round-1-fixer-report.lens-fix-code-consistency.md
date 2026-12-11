```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1/F5/F6 and F2/F3 change set agrees with its sibling code, tests and docs, and rerun each set-based finding's search.

Unchecked list: none. I reran the searches for F1 (every comment that describes `DeliveredTo` / `delivered_to`, plus markdown docs) and F6 (every "never sent to" refusal and every test that asserts it).

**Findings**

- **LOW**: the F6 fix in `internal/creelengine/receive.go:169` now ends with `post anew with lym creel post %s ... mail.Receiver`, but its twin in `internal/creelengine/machineinbound.go:94-95` was not changed.
  - **Summary:** that refusal still passes `mail.Sender` as the way-forward target, so it tells the replier to post to itself. The two reply-guard refusals now disagree.
  - **Evidence:** `machineinbound.go:95` has `mail.ReplyTo, mail.Receiver, mail.Sender, mail.Sender)`. The review's F6 Issue says "machineinbound.go:94 carries the same pre-existing wording."
  - **Possible fix:** name the asking orch by its machine address, `agentname.FormatMachineAddress(current, mail.Receiver)`, matching the receiver refusal at line 65. The fixer could also record this as left out of scope, since F4 sends the machine path to the parent.

Everything else agrees with the change:
- Every comment that describes the field has the new forwardee-only wording: `receive.go:57`, `receive.go:131-135`, `fold.go:153`, `journal.go:154`, `verbs.go:332-333` and `doc.go:410-411`.
- `fold.go:81` and `journal.go:153` describe the inbound message's field, which the fix did not change, so they still hold.
- The outbound worker at `outbound.go:357` forwards `entry.DeliveredTo` unchanged, which is right for an empty value.
- No markdown doc outside `_lym` mentions the field.
- `crosshub_test.go:354` asserts only `"never sent to "+stranger`, which the F6 change keeps.
- `machinemail_test.go:431` asserts the machine wording, which nothing in this change touched.

No throwaway repository created.

Tool calls:
1. Grepped `internal/creelengine` for comments about `DeliveredTo` / delivered-to and for every "never sent to" refusal and test. My context did not have the full set of these sites.
2. Grepped repository markdown for `delivered_to` and forwarded-reply wording, and read `outbound.go:350-360`. My context had neither the docs nor the outbound worker's HubMail build.
