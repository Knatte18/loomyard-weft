```yaml
lens: code-scope
outcome: reported
```

My task: the code-scope lens. I trace each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions** (the board entry's Goal points and the `Added after Discussion` entries):
- **G1, Change:** one host step reuses one tenter confinement for all its git calls, and the policy and what it allows stay as they are.
- **G2, Acceptance:** one host step starts tenter once, whatever its number of git calls.
- **G3, Acceptance:** `internal/fabricengine` runs within 30 s on Neve, measured once before and once after.
- **G4, Acceptance:** the existing host-merge and host-git tests keep passing, and are extended rather than joined by narrow new ones.
- **A1, Added:** one runner per host step ends leftovers after each git (SIGKILL to -1 in tenter's own PID namespace); behaviour without namespaces is unchanged; a test shows a leftover gone before the next git.
- **A2, Added:** one more foreground after measurement is allowed, on bad4b2fc0 or later, with no further repeats.

**Per change:**
- **C1** `internal/gitexec/runner.go` (new) and the `gitexec/doc.go` paragraph: one wrapper start runs many gits, with the leftover kill. Traces to G1, G2 and A1.
- **C2** `internal/gitrepo/gitrepo.go` (`wrapped` func, `NewThroughRunner`) and `gitrepo/doc.go`: forced by C1, so a handle can run through the Runner. Traces to G1.
- **C3** `internal/fabricengine/hostgit.go` (runner field, `openHostGitAt` calling `Start`, `Close`, `Runner()`), the `hostgitrequest.go` doc and `fabricengine/doc.go`: a host step uses one runner. Traces to G1 and G2.
- **C4** `internal/websterengine/gitwrap.go` and `internal/webstercli/reset.go`: forced by C3 removing `HostGit.Wrap`. The confined reset is a host step, so it traces to G1.
- **C5** `internal/tenting` (`envKeep`, `KeptEnv`, package doc): forced by C1. Without it a git through the runner would get variables a tenter start drops (`GIT_LITERAL_PATHSPECS`), which would change what a confined git gets. Traces to G1's "policy and what it allows stay as they are".
- **C6** the `wrapped_unix_test.go` runner case: an extension of the existing test. Traces to G4 and G2.
- **C7** the `broadhostgit_linux_test.go` subtest `NoProcessAConfinedGitLeavesOutlivesThatGit`: a subtest added to the existing test. Traces to A1's test clause and G4.
- **C8** commit b2e46a7 ("Format the changed source files"): forced by C1–C7.

**Per decision:**
- **G1:** built by C1–C5.
- **G2:** built by C1 and C3, and pinned for the Runner by C6.
- **G3:** no change in the range shows it met (finding 1).
- **G4:** built by C6 and C7.
- **A1:** built by C1 and C7.
  - The record says the runner kills "when it is PID 2"; the code instead checks `[ "$PPID" = 1 ]`.
  - Commit bad4b2fc0 gives the reason: tenter's init is multithreaded, so the runner is never PID 2. Read literally, the record's check would kill nothing.
  - The record's intent, ending leftovers inside tenter's own namespace, is built, so this is not a scope finding.
- **A2:** the one allowed after run was made, but it failed (finding 1).

No change traces to no decision, and no commit in the range carries a `Pattern-Departure:` trailer.

**Findings:**

1. **Severity MEDIUM, class `decision`, at `_lym/landing/summary.md` (`## Measurements`).**
   - **Summary:** G3 is not shown met. No passing after measurement exists, and the record allows no further repeats.
   - **Evidence:**
     - The summary says "The after figures come from a failing run of the code before the last commit" and gives the package as "25.4 s, one subtest failed".
     - It adds that the kill fix "was checked only by running the host git test alone ... the package was not measured again".
     - The record's second added entry allows one run "on bad4b2fc0 or later … No further repeats". That run is the failing one, made before c0798138 changed the runner's kill line.
     - The per-test improvement figures therefore come from code the range's last fix commit changed.
   - **Fix:** leave the code and the summary's figures as they stand. Defer to the run's parent, who either allows one more passing after run of `lym gate test --host local --tier 2 ./internal/fabricengine` on HEAD or accepts G3 as unmeasured.

I made no tool calls and created no throwaway repositories.
