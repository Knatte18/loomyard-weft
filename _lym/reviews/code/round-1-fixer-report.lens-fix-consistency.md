```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1/F3/F4 change set agrees with its surroundings (fix-consistency).

**LOW**
- **Changed text:** `_lym/landing/summary.md`, Design decisions: "the hook covers gate-slot, parent-lock, verify and shuttle gate or background-shell waits."
- **Summary:** the list of shuttle waits leaves out the `held` wait, which the hook also reports.
- **Evidence:** `internal/shuttleengine/waitmark.go` says "The label is `gate <entry name>`, `background shells` or `held`". `shuttleWaiting` (`internal/loomcli/reviewstatus.go:162-171`) turns any live marker's `Kind` into a note without filtering `held`, so a held turn end gives a `waiting <row>: held running …` line. The review's F1 `fix` proposed the same incomplete wording.

No other disagreement found:
- The new "waiting on no gate, lock or verify" wording matches across the constant, the help text, the `checklistWaitLine` doc comment, the test expectations and the summary. A search of the repo's `.go`, `.md` and `.yaml` files outside `_lym`, `checklist.go` and `checklist_test.go` found no other copy of it.
- `docs/overview.md` only says "Then come the state and wait lines", so it still holds.

Outside the rubric's scope, noted only: the body of earlier commit `b8725e171` still quotes the "verify or agent" wording, which is history and not to be rewritten.

Tool calls (2 of 6):
- `grep` for wait-line wording across the repo: my context held only the `loomcli` hits from before the edit, not docs or specs elsewhere.
- `cat` of `summary.md` and a span of `waitmark.go`: my context had only the edit fragments of the summary, not its whole changed form, and no source for the marker kinds. A follow-up call read `docs/overview.md` around the hit and searched the contracts and `doc.go` files, which my context did not hold (3 calls in total).
