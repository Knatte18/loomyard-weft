```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point of the board entry under `## Goal`; the record has no `Added after Discussion` entries.

**Decisions (from the amended board entry's `## Goal`)**
- G1: add a board config key that names the bundled-fixes project. Built by C1. Supported by C3, C5 and C6.
- G2: the release treats tasks in that project as released on their own again. Built by C2. Supported by C3, C4 and C5.

**Changes**
- **C1: the new board key.** Traces to G1. It covers the `Config.BundledFixesProject` field, the `BundledFixesProjectKey` constant and its cross-pair category in `internal/boardengine/config.go`, the template default in `template.yaml`, and the empty-default row in `template_test.go`.
- **C2: the release exception.** Traces to G2. `planReleases` now takes `bundledFixes`, and `onItsOwn` is true for `task.Project == bundledFixes` (`internal/autonomyengine/release.go:44,65`).
- **C3: wiring the config into the release.** Forced by C2. `Deps.Board` now returns `boardengine.Config` instead of `Vocabulary` (`module.go:57`), `releaseDrafts` passes `config.BundledFixesProject` (`release.go:176`), and `moduleBoard` returns the loaded cfg (`internal/beamcli/dobbyautonomy.go:146-157`).
- **C4: test rows.** Forced by C2. The `fixes`, `lone` and `slow` rows and their assertions in `release_test.go`.
- **C5: docs of the key and the exception.** Forced by C1 and C2. `internal/autonomyengine/doc.go:53-54`, and `docs/overview.md:504-505` and `:2316-2317`.
- **C6: triage wording points at the key.** Forced by C1. `contracts/orchrole/role-triage.md:45` and `contracts/stencils/beam/beam-template-triage-agent.md:46` now name `board.bundled_fixes_project` instead of "the hub's board rules". Without this, triage would place bundled fixes by the board rules while the release reads the key, so two sources could name different projects. The text the key replaces goes stale, which counts as a forced edit.

**Findings**

None. Every change traces to G1 or G2, or is an edit a traced change forces. Both goal points are built. No commit carries a `Pattern-Departure:` trailer, and nothing needed one.

I made no tool calls; the inherited context held everything this lens needed. I created no throwaway repositories.
