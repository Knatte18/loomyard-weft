```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the creel-directory bullet changed in `_lym/landing/summary.md` agrees with its siblings, and look for a twin description left unchanged.

no findings

- **Sibling bullet and closing line:** the `/dev/ptmx` sub-bullet and the closing `CheckWrites` line still fit the new lead-in, "two derived rows grant more than lym's removed ruleset gave".
- **Code comments:** the comment at `internal/areaengine/ruleset.go:69` gives the rule's intent: the daemon makes its socket there and removes a stale one. The comment at `internal/areacli/area_test.go:868` says the directory takes the daemon's socket and the files the area writes there. Neither states the rule's width, so neither contradicts the summary's new width.
- **No twin elsewhere:** no doc, pattern or package doc repeats the old "a little wider" or "make-socket and remove-file" wording. I searched `*.md` and `*.go`. `internal/areaengine/doc.go:65`, `docs/area-contract.md` and `docs/overview.md` mention the creel directory but never its access.

Tool calls:
1. grep for make-socket, remove-file, "little wider" and "creel dir" across `*.md` and `*.go`, because my context had no repository-wide search for twin descriptions.
2. Read `internal/areaengine/doc.go:60-70` and grepped "creel" in `docs/area-contract.md`, `pattern/PATTERN-closed-area.md` and `docs/overview.md`, to check whether any of them states the rule's width. My context did not hold those files.

I created no throwaway repositories.
