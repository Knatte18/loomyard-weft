```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the goal points in the decision record.

**Decisions (the goal points under `## Goal`; the record has no `Added after Discussion` entries):**
- **G1.** The shipped policy declares the `hub_dir` placeholder (kind `dir`) and adds one `[read]` grant on `${hub_dir}`. No write grant changes, and every `read_only` and `forbid` entry keeps its force.
- **G2.** lym fills the placeholder where it fills the policy's other placeholders.
- **G3.** The policy stays equal to tenter's `cli/testdata/lym-agent/grants.yaml` at the version `go.mod` requires, and `go.mod` moves to v0.5.1.
- **G4.** A test checks that a tented start from a linked worktree can read the prime's `.claude/settings.local.json` and another worktree's file, and can write neither.

**Changes and what each traces to:**
- **C1.** `internal/tenting/agentpolicy/grants.yaml`: the `hub_dir: {kind: dir}` placeholder, the `hub-dir` grant with `[read]`, and the header comment's reach bullet. Traces to G1; no write grant or `read_only` entry is touched.
- **C2.** `internal/tenting/tenting.go`: the `PlaceholderHubDir` constant, its fill in `forAgent`'s placeholder map beside the others, and the `ForAgent` doc line. Traces to G2.
- **C3.** `internal/shuttleengine/doc.go`: the `hub_dir` line in the doc's list of placeholders. Forced by C2, since that doc lists every filled placeholder.
- **C4.** `go.mod` and `go.sum` move tenter to v0.5.1. Traces to G3; the module cache's v0.5.1 `grants.yaml` differs from lym's only in comments.
- **C5.** The new test `internal/tenting/agentpolicy_hub_linux_test.go` reads and probes for writes on the prime's settings file and a sibling worktree's file from a task worktree. Traces to G4.
- **C6.** The `SetsTheHubThatHoldsTheBolt` row in `internal/tenting/tenting_test.go`. Forced by C2: it tests the new fill.
- **C7.** `internal/tenting/testmain_test.go` now calls `gitkit.HermeticGitEnv()`. Forced by C5: `hubforge.CopyHub` makes the package git-spawning under `cmd/lym/hermeticenv_test.go:53-58`, which requires that call.

**Decisions and the changes that build them:**
- **G1:** C1.
- **G2:** C2, with C3 and C6 forced by it.
- **G3:** C4.
- **G4:** C5, with C7 forced by it.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it.

I made no tool calls and created no throwaway repository.
