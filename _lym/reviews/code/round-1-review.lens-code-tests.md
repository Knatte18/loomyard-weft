```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would catch its break, and flag any narrow tests it adds.

**Per behaviour, the test that pins it**

- **`board-policy` added to the `triage`, `board-tidy` and `raddle` skill lists** (`internal/agentconfig/template.yaml`).
  - A break here makes a session start without the board rules. That is guidance missing from a prompt. It lands no wrong code, loses no data and corrupts no record or run state, so it is not critical.
  - A test still exercises the new entries. `TestSeats_CodexManifestHoldsClaudes` (`internal/shuttleparity/seats_test.go:270-283`) and the producer comparison (`internal/shuttleparity/producers_test.go:655-675`) expand each role's list through `fx.cfg.Agents.Skills`. They install each skill with `addSkills`, then compare the skill-load items of both engines, so a bare `board-policy` that only one engine resolved would fail the comparison.
  - Covered; no finding.
- **Retired name fixed in `contracts/orchrole/role-triage.md`:** static prose, exempt.
- **`depends_on` lines in `darn-template-write.md` and `loom-template-plan.md`:** static prose, exempt.
- **`addSkills` installs a bare skill name as a project skill** (`internal/shuttleparity/seats_test.go:217-235`).
  - This is test-support code, not production behaviour.
  - The guard for a malformed qualified name (`plugin == "" || name == ""`) still fails the test, because those names still contain a colon.
  - The diff adds no test of its own; it lets the existing parity tests run on the new role lists. No finding.

**Narrow tests the diff adds:** none. The diff changes one fixture helper and adds no test function.

**Loosened checks:** none. The old `t.Fatalf` on a name with no colon was a guard on fixture input, not an assertion on behaviour, and its replacement installs those names instead of failing.

**Findings:** none.

**Tool calls:** none. My inherited context already held both parity callers of `addSkills`, the Codex and Claude project-skill resolution, and the diff.

**Throwaway repositories created:** none.
