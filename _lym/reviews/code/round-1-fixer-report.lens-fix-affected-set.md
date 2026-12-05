```yaml
lens: fix-affected-set
outcome: reported
```

Checked the one finding, F1, whose premise is a set (sites with the exhausted-poll wording).

No findings. The wording "no reading found" appears in one place only, `internal/testkit/tmuxrec/scenarios_test.go:157`, and the fix updated it. No sibling poll loop elsewhere in `internal` carries the old text.

Findings left unchecked: none.

Tool calls (1):
1. `grep -rn "no reading found"` over `internal/*.go`: to find any other site with the same message, which my context lacked.
