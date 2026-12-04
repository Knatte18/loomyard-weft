```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decisions in the board entry and its added entries.

**Decisions**
- **G1 (Goal, Idea):** the farm servers one test binary starts share one toolchain and build store, made once per binary.
- **G2 (Goal, Idea):** farmserve guarantees that one server never sweeps a distribution another server is unpacking.
- **G3 (Goal, Idea):** measure the own-farm tests before and after the change, in one whole tier2 run of `./internal/gatecli` each.
- **A1 (Added after Discussion, "Measurement calls on the farm"):** make two foreground calls with `--host farm`, one on the base and one after the commit.
- **A2 (Added after Discussion, "Repeat the base call on the farm"):** repeat the base call on septim, and report the hosts if either call falls back.

**Changes and what they trace to**
- **C1:** the live lock.
  - Covers `holdToolchainParent` in `provision.go`, `serveHeld` calling `defer holdToolchainParent(...)()` in `serve.go`, the `Run` doc lines in `serve.go`, the first three lines of the `doc.go` paragraph, and `lymdirs.FarmToolchainLiveLockName`.
  - Traces to G2.
- **C2:** the store lock replaces the `toolchainStoring` mutex.
  - Covers `storeToolchain` in `provision.go`, the last two lines of the `doc.go` paragraph, and `lymdirs.FarmToolchainStoreLockName`.
  - Forced by G1: the in-process mutex no longer covers servers in other processes that share the parent.
- **C3:** the `-test-toolchains` flag in `cmd/lymfarm/main.go`, its `serveOptions` handling and its doc line.
  - Traces to G1.
- **C4:** the gatecli tests share the toolchain parent.
  - Covers `farmToolchainsFlag`, `farmToolchains`, `sharedFarmToolchains`, `startServer` in `farmrun_integration_linux_test.go`, and the auth test's `startServer` in `farm_integration_linux_test.go`.
  - Traces to G1.
- **C5:** in `refuseASecondFarmAndDrain`, the second server now runs on `r.testRoot` instead of `newFarmTestRoot(t)`, and the comment changes with it.
  - Traces to G1. The entry's Seen section names exactly this limit as the problem.
- **C6:** the new `TestRun` row `AStagingDirectoryStaysWhileAnotherLiveServerSharesTheToolchainParent` and its changed condition in `serve_test.go`.
  - Forced by C1: it is C1's test.

**Decisions and the changes that build them**
- **G1:** C3, C4 and C5 build the toolchain half. No change builds the "build store" half (see F1).
- **G2:** C1 and C2.
- **G3, A1 and A2:** no diff change, because they are run steps. The change description (`_lym/landing/summary.md`) reports before and after figures, says both runs were on septim, and has a per-test table. No commit message makes a measurement claim. Nothing is missing here.

**Findings**

F1
- **Severity:** MEDIUM
- **Class:** scope
- **Location:** `internal/gatecli/farmrun_integration_linux_test.go:66-86` (`sharedFarmToolchains`) and `cmd/lymfarm/main.go:259-266`
- **Summary:** the board entry asks the farm servers of one test binary to share "one toolchain and build store". The diff shares only the toolchain parent. The Go build cache and module cache stay per server, so every own-farm server still pays a cold build. The entry's Seen section names that cold build as part of the cost.
- **Evidence:**
  - `_lym/discussion/decision-record.md:6-7,12`: "each still pay the toolchain send and a cold build" and "share one toolchain and build store".
  - `_lym/landing/summary.md`, "Design decisions", first bullet: "The Go build cache and module cache stay per server … this change leaves the cold build per server".
  - No `Added after Discussion` entry narrows the goal to the toolchain alone.
- **Fix:**
  - Do not revert C1 to C6.
  - Either build the shared build store, or defer to the run's parent so it rules on the narrowing. The summary says a shared build store needs a server mode without a tmpfs, so that ruling belongs to the parent and is not the fixer's call.
  - If the parent accepts the narrowing, it files the build store as a board note.

No other change lacks a decision behind it. C2's store lock and C5's shared test root both follow from G1 and G2.

I made no tool calls and created no throwaway repositories.
