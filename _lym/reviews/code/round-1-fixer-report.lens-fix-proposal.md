```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (the `internal/creelcli/doc.go` edit) against `placementChecked`.

No findings.

I checked the new text against `placementChecked` in `internal/creelengine/server.go`, which my context already holds, so the case-by-case comparison is:

- **Tented sender:** the code returns true with no condition, and the doc gives it its own unconditional sentence.
- **Untented strand sender:** the code checks it only while tenting is on or unreadable, and the `while` clause now covers it.
- **Program or EXTERNAL sender:** it is checked only when `paneOfPeer` finds no strand pane, and only while tenting is on or unreadable. The doc's wording keeps both conditions.
- **No tenting seam:** the daemon checks nobody. The doc sentence before the edit, "reads the hub's shuttle.tenting switch", already implies the seam exists, so the edit is no worse here.

The `while` clause is attached to both the strand sender and the program sender, which matches the code. The edit breaks no sibling text, and the lint and gate runs were clean.

Tool calls: none; my context already held every file the lens needed.

Throwaway repositories created: none.
