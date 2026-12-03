```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision record's goal and its added entry.

**Changes and what they trace to**
- **C1:** six added doc-comment lines on `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` in `internal/gatecli/farmdotnetumask_integration_linux_test.go:18-23`, from commits db29f74cb and eb5ee3254. This is the written finding that no tier can start a farm with a separate run user. It traces to the added entry "No root-mode test in this run; the finding lands instead". eb5ee3254 only re-breaks lines that db29f74cb wrote, so C1 forces it and it needs no decision of its own.

**Decisions and what builds them**
- **Goal "Idea": add a root-mode farm test after checking which tier, if any, may run one.** No change builds it, and none should. The added entry replaces this goal, and the entry wins where they differ. The check of which tier may run a root-mode farm is done, and its result is C1.
- **Added entry, "lands a written finding that no gate tier can run a root-mode farm on the gate host".** Built by C1.
  - The entry lists four reasons. C1 gives three of them in structural form:
    - Tiers run as uid 1000 and sudo needs a password: covered by "tiers run as the invoking user without root" at line 21.
    - `lymbin.StartFarm` maps only the test's own uid: covered at line 22.
    - Root mode creates its user with useradd, at line 19.
  - C1 does not state the fourth reason, that no lymfarm-run user exists on the host. The change description says it gives the structural reason rather than this host's accounts, so the comment stays true on another gate host. The useradd and root claim already explain why that user can't be made under a tier. The decision itself, that no tier can do it, is carried in full, so this is no scope finding.
- **Added entry, "The run adds no root-mode farm test".** Nothing in the diff adds a test, so it holds.
- **Added entry, "The existing tier0 and tier1 coverage stays".** Neither cited test is touched, and line 23 names that coverage, so it holds.
- **Added entry, the user-namespace emulation is filed as a board note of its own.** That is a board step outside the committed diff, which the rubric's "Anything that is not the diff" excludes from review. No `lymbin` or PATTERN change appears in the diff, which matches the entry's reason for deferring the emulation.

**Findings:** none. No change lacks a decision, no decision lacks a change, and the diff adds nothing the entry doesn't license.

**Tool calls:** none; my inherited context held the diff, the decision record, the commit log and the change description.

**Throwaway repositories:** none created.
