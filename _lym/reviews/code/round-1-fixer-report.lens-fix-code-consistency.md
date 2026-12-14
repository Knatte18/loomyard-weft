```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1/F2 fix change set.

**Findings whose set I left unchecked:** none. F1's set (sites that describe or assert the placed line) and F2's single paragraph were both checked.

**LOW**
- **Changed text:** the new `tiled` field on the placed line (`internal/kwinplace/flow.go#logPlaced`).
- **Summary:** the change description still lists the line's fields without `tiled`.
- **Evidence:** `_lym/landing/summary.md:11` reads "It names the desktop, output and tile the apply's report shows the window in (`desktop`, `output`, `tile`)." Line 14 explains `tile=-1` without saying `tiled` now separates an untiled window from one tiled elsewhere. Line 27 says the untiled row "expects `tile=-1` beside `planned_tile=0`", but that row now also expects `tiled=false`. An edit there needs `lym loom validate-description` afterwards.

No other findings. The search turned up no other caller, doc or assertion of the line outside `flow.go`, `doc.go` and `flow_test.go`.

Tool calls:
- One `grep` over the repository and `_lym/landing/summary.md` for the placed line and its fields. My context did not show other docs or the change description.
