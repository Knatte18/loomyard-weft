```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each review finding's whole set.

Unchecked sets: none. F1 to F8 were searched or checked from context.

**MEDIUM: four sentences still say the next read decodes the index again, after F1 made only a read that looks up an object do so.**
- `pattern/PATTERN-gitrepo-client-boundary.md:61` says "The next read decodes the index again." A few lines below, the fix added that a read of a ref or of the config decodes no index, so the file now contradicts itself.
- `internal/gitrepo/doc.go:64` says "and the next read decodes the index again", just above the new "A read of a ref or of the config decodes no index."
- `internal/gitrepo/gogit.go:299`, the `dropHeld` doc, says "so the next read decodes the index again."
- `internal/gitrepo/gogit.go:310`, the `ReleaseObjectMemory` doc, says "The next read of a repository decodes its pack index again."

Each should say the next read that looks up an object. `internal/gitrepo/gogit.go:233`, "the CPU the next read spends to decode it again", has the same wording in an inline comment.

**LOW: one test message still names the old order of work.**
`internal/gitrepo/gogit_test.go:207` says "the pre-read rebuild must recover the packed commit". The rebuild now happens at the read's first object lookup, not before the read.

No other findings. The remaining set members I searched agree with the change.

Throwaway repositories created: none.

Tool calls, all for text outside the files my context already showed:
1. Grep of code and docs for "before each read", "once per process" and similar wording; my context lacked other packages' comments.
2. Grep for idle-store, heap-report and SIGUSR1 mentions; my context lacked the other sites.
3. Grep for users of trace file names and the retention sweep; my context lacked the callers outside `retention.go`.
4. Grep for dobby and pusher sleeps and waits; my context lacked the other packages' wait sites.
5. Grep of retention wording and of "next read" or "pre-read"; my context lacked the logger and cleanup docs' lines.
6. Read of the retention section in `internal/logger/logger.go` and of the logs segment in `internal/cleanupcli/doc.go`; my context had neither.
