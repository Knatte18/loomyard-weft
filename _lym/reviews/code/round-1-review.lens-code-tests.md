```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, name the test that would fail if it broke, and flag redundant narrow tests.

**Per critical behaviour, the test that pins it:**
- **The five new `role-*.md` files are embedded and registered in `orchrole.OnDemand`.**
  - Each file is rendered beside the role, opens with a heading and keeps no unfilled marker. `RenderRoleFile`'s table test loop pins this (`internal/orchengine/prompt_test.go:177-196`).
  - Each file goes through the stencil registry check, because `contracts/stencils/registry_test.go:29` iterates `orchrole.OnDemand`.
- **Each new file is listed exactly once in the main file's side-file list, with a one-line event, in the role's order.**
  - `TestHubRole_ListsEverySideFileWithItsEvent` pins this (`prompt_test.go:280-315`).
  - The rendered role naming each on-demand file is also checked at `prompt_test.go:193`.
  - A file left out of `OnDemand`, or a listed file with no embed, would fail one of these two.
- **The `decision_note_title` marker stays in the main file only.**
  - `contracts/stencils/markers_test.go:38` pins it.
  - The `{{` check at `prompt_test.go:186` keeps the marker out of every on-demand file, so the moved decision passages in `role-run-calls.md` are covered too.
- **The moved, reworded and cut passages in `orch-role.md`, `role-run-calls.md`, `role-beams.md` and the five new files are a stencil's static prose.** They are exempt, so the absence of a test is no finding.
- **`docs/research/.../count_sections.py` and `report.md` are a research script and report, not production behaviour.** No test is expected; the research-preamble test covers the report's preamble and index entry.

**Narrow tests the diff adds:** none. The diff adds and changes no test file.

**Findings:** none.

**Tool calls:** none; my inherited context held every test I needed.

**Throwaway repositories created:** none.
