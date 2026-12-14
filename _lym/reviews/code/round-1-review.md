---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:791
    summary: The overview's account of the shipped agent policy lists the placeholders it fills and what it grants, but names neither hub_dir nor the read of the whole hub directory, so it still reads as if a tented session reaches only its own worktree, records and Bolt.
    fix: "In docs/overview.md, in the paragraph that opens `lym ships the policy for a task session as internal/tenting/agentpolicy/grants.yaml` (lines 789-794), add the hub directory to the list after `the worktree, its records worktree and the Bolt checkout`, as `the hub directory that holds them, which the policy grants read alone, so a session reads the prime's and every other worktree's files`, keeping the paragraph's one-sentence-per-line breaks."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/tenting/tenting_test.go:303
    summary: "The new TestForAgent row SetsTheHubThatHoldsTheBolt takes its expected hub_dir from the stand-in \"hub\": filepath.Dir(bolt), the same formula forAgent uses, so the row passes by construction and cannot catch a wrong derivation."
    fix: "In internal/tenting/tenting_test.go, have the boltWith closure (line 303) create the Bolt checkout one level below a hub directory of its own, hub := t.TempDir() and bolt := filepath.Join(hub, lymdirs.BoltDirName) created with os.Mkdir, and return hub beside bolt; map the stand-in \"hub\" (line 434) to that returned hub instead of filepath.Dir(bolt). lymdirs is already imported by the file (line 309 uses lymdirs.TenterConfigDirName); that lymdirs exports BoltDirName is read from internal/fabriclayout/hubpaths.go:28. Unverified: that the row then fails when forAgent fills hub_dir with another path, which the fixer confirms by breaking the fill once."
---

The diff does what the amended board entry asks.
The shipped policy declares `hub_dir` and grants `[read]` alone on it, with no write grant or `read_only` entry changed.
`forAgent` fills it beside the other placeholders, from the Bolt checkout's parent, which every in-hub caller builds as `filepath.Join(hub, "_bolt")`.
`go.mod` requires tenter v0.5.1, whose `cli/testdata/lym-agent/grants.yaml` differs from lym's policy in comments alone, and whose other changes are its own escape test, docs and version constant.
The new tier 1 test reads the prime's `.claude/settings.local.json` and a sibling worktree's file from a task worktree and finds neither writable;
it fails without the grant, and it fails if a write grant reached either path.

### [LOW] The overview omits the hub directory read from the shipped policy's description

**Location:** `docs/overview.md:791`

**Issue:** The overview's paragraph on the shipped agent policy enumerates the placeholders lym fills and what the policy grants.
It does not mention `hub_dir` or the read of the whole hub.
The policy header and `internal/shuttleengine/doc.go` were updated, so this is the one repository doc that still describes the narrower reach.

### [LOW] The TestForAgent hub_dir row is tautological

**Location:** `internal/tenting/tenting_test.go:303`

**Issue:** The row's expected value comes from `filepath.Dir(bolt)` in the stand-in map, the same expression the production fill uses.
A change to the derivation, such as filling the hub from another source, would change both sides together.
The tier 1 test asserts the value against `h.Path` independently, but the tier 0 row, the one that runs on every card gate, pins nothing.

## Rejected

- Commit `02c9fabaf` (lens:code-affected-set F2, NIT): its subject carries a `fix:` prefix and no body. No repository rule read sets a subject style or requires a body, and the change it makes is forced by `cmd/lym/hermeticenv_test.go:53-58`, where `hubforge.CopyHub` marks the package git-spawning. Correcting it would need a history rewrite, which the run refuses.
- The hub test's list of read-only directories restates `shuttleengine.AgentConfinement`'s: the test drives `tenting.ForAgentUnder` to inject its own temp root and home, which bypasses the creation `AgentConfinement` does, so it must create them itself. No kit helper creates them.
- The test's skip on `NotEnforced` naming namespaces or landlock: `lymbin.ApproveTenter` already skips where the host cannot confine, and without the layers the result is not the policy's, so a skip is right there.
