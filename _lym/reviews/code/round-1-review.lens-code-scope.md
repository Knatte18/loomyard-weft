```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to a decision, and each decision to the changes that build it.

**Per change:**
- **C1:** the new `seedAccountHome` and its call at the top of `TestMain`, plus the `fmt`, `path/filepath` and `lymtemp` imports (`internal/battencli/testmain_integration_test.go:49-67`, `:80-83`).
  - Traces to G1 and to A1.
- **C2:** the file-header line "HOME points at a home of its own that holds one Claude login" (`:4`) and the `TestMain` doc line "It seeds the test home before any test reads an account" (`:70`). This includes commit 68e97fc, which only re-breaks that header comment.
  - Forced by C1: these are the docs C1 would otherwise leave stale.

**Per decision:**
- **G1** (board entry Idea): "those tests seed their own account registry and login under the test's own HOME and XDG_STATE_HOME".
  - Built by C1. HOME is pointed at a home that holds `.claude-account1/.credentials.json`.
  - XDG_STATE_HOME was already the run directory before this diff: `tmuxkit.Main` sets it in `setTempEnv` (`internal/testkit/tmuxkit/tmuxkit.go:590`). The registry there seeds itself from HOME on its first read (`internal/shuttleengine/claudeengine/accountregistry.go:69-90`, `:124-153`). The diff relies on that and needs no change of its own for it.
- **A1** (Added after Discussion, parent: "No test seam: the fix is internal/battencli's own TestMain"): HOME points at a seeded home holding account 1 with a login, and no production code changes.
  - Built by C1.
  - The range touches only `internal/battencli/testmain_integration_test.go` (`git diff --stat` of `bbc4aa600..HEAD`), so no production file changes.
  - No red-first test is added, which is what A1 says to expect.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built.

Tool calls: none. My inherited context already held the diff, the decision record, the commit log and the code the trace needs.

Throwaway repositories created: none.
