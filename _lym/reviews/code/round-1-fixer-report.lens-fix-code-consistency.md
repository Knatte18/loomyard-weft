```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set through the fix-code-consistency lens.

**Findings whose set I left unchecked:** none. I re-ran the set searches for F1, F2, F4 and F5. F3 and F6 each concern a single site.

- **F1 (key names in comments):** the task diff has no other comment that names `farm.ssh`, `farm.listen` or `farm.transport` in short form. The only short-form hits are test row names in the gateslot test and the `FarmTransportKey` constant's value, and neither is a comment.
- **F2 (twins of the switch-back sentence):** `docs/overview.md:1228` and the gatecli package doc (`farmdoc.go:20`, `:116-117`) never claim that switching back to `direct` reaches the farm. Nothing else needs to change.
- **F4 (lists of the status farm fields):** `farmdoc.go` already describes `forward`. Of the other files that name `bind_cause` and `socket_cause`, `farm.go` and `state.go` are code and the rest are tests, so no other help text lists the fields.
- **F5 (scan list twin):** the fixer added `internal/farmlisten/forward.go` to `unboundedWaitFiles` beside the pattern entry, so the two lists agree.

**Findings:**

- **LOW** — `internal/gatecli/status.go`, Long help, the new line "A live listener that keeps an SSH forward adds forward, with its destination, whether it is up, and the cause its last session ended with while it does not hold."
  The line leaves out `since`, a field the forward object carries.
  Evidence: `ForwardState` in `internal/farmlisten/forward.go` has `Since time.Time \`json:"since,omitzero"\``, and `_lym/landing/summary.md` lists the state's `forward` as "(destination, `up`, `since`, `cause`)".
  A reader of the help would not learn that `since` gives the time the forward came up.

No throwaway repositories were created.

Tool calls:
1. Grepped the task diff for short-form farm key names, because the F1 set covers the whole change and my context held only the template.
2. Grepped `overview.md`, `farmdoc.go`, the farmlisten doc and PATTERN-gate-farm for the transport switch, and listed the files naming the status farm fields, for the F2 and F4 twins my context lacked.
3. Read `overview.md:1226-1234` and grepped `farmdoc.go` for `loopback` and `direct`, to check the F2 twins' wording.
