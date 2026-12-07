```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set (F1 and F3–F6 edits) against its surroundings.

**LOW**: `_lym/landing/summary.md`, "What changes", the bullet rewritten for F1.
- **Summary:** the rewritten line is about 145 characters, over the limit of under 120, and has not been broken.
- **Evidence:** the line reads "- When the build or the test run crashes in its run and its rerun, `TestGateRedFirst_Dotnet` fails with a message saying the host's dotnet crashed." The prose rule says "Keep each line under 120 characters of text", and the comma after "rerun" is a place to split it.

I found no other disagreement. The `shared_build` and `rerunDelay` wording, the `buildDone` comment and the new test condition agree with `doc.go`, `config.go`, `docs/overview.md`, `docs/dotnet-hub.md` and `PATTERN-gate-slot.md`.

Throwaway repositories created: none.

Tool calls:
1. Read the build passages of `doc.go`, `overview.md`, `dotnet-hub.md`, `PATTERN-gate-slot.md`, `config.go` and the `build.go` header, because my context held only grep hits or nothing for them.
2. Read the `BuildStep` doc in `config.go`, because the first call showed only its first line.
