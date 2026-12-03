```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the F1 and F2 searches to see that the fix covers every member.

Unchecked findings: none (F1 and F2 both searched).

No findings.

- F1: the later search for logging claims found the marker-logging statement only in `internal/shedarbiter/doc.go:22-23` and in the `writeMarker` and `removeMarker` comments in `internal/shedarbiter/call.go`, which agree with the changed text.
- F2: `internal/battencli/inflight.go` and `internal/battenshed/deps.go:120` already state the strandless case. The wiring comment at `internal/battencli/wire.go:1328` ("reads ... marker against the pair's reed directory") is a one-line summary that claims no directory read for every marker, so I did not count it as stale.

Tool calls:
1. `git grep` for marker-logging claims, to find F1's set, which my context lacked. The output was too large to use, and I did not open the saved file.
2. `git grep` for descriptions of the arbiter notice hold, to find F2's set, which my context lacked.
3. Read the wiring comments in `wire.go` and ran a narrower `git grep` for logging claims over `internal`, `cmd` and `docs/*.md`; my context had neither.

I created no throwaway repositories.
