```yaml
lens: fix-proposal
outcome: reported
```

Challenged F1–F6 and F8–F10 as proposed; found one issue.

**[LOW] F1 puts a raw JSON envelope into the re-run's void cause**
- Changed text: `rerunOnLocalSlots` in `internal/gatecli/farmroute.go`, the new cause `"it took no slots on this machine: " + strings.TrimSpace(refusal.String())`.
- Summary: the buffer holds the whole JSON line `output.Err` writes, not the message alone. The cause therefore reads `it took no slots on this machine: {"error":"gate test: cannot acquire a gate slot: …; way forward: re-run the same command","ok":false}`.
- Evidence: `internal/output/output.go:34-42` (`ErrFields` marshals `{"ok":false,"error":…}` and writes it with `Fprintln`). The cause flows into `rerunOnFarm`'s void string and then into the budget finding, where the JSON and its "re-run the same command" advice sit in prose.
- Wrong case: any non-cancel `AcquireSlots` error. The reviewer's text-trim proposal returns the envelope rather than the error text.
- A sound alternative decodes the envelope's `error` field before use. I did not check whether `output` has a decode helper.

No other finding:
- F2: the other drain texts (`farmwire/doc.go:114`, `handoff.go:3`, `farmserve/doc.go:32`, `serve.go:316`, `gatecli/farmdoc.go:43`) already say "or slot count". No test pins the old `drainRefusal` wording.
- F4: the red-check showed the join subtest fails with `opts.Slots` restored, so the proposal holds.
- F3, F5, F6, F8, F9, F10: no breakage found in my context.

Tool calls:
1. `grep` for the old drain wording across `*.go` and `*.md`, to find siblings and tests pinning `drainRefusal`; my context had only `scheduler.go`.
2. The same call, `grep` of `internal/output/output.go` `Err`; my context lacked what `acquireSlot` writes to `out`.

No throwaway repositories created.
