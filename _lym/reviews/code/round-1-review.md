---
verdict: APPROVED
---

The diff removes `areaengine.Scope` and its `strconv` import,
and folds `TestScopeNames` into `TestSupervisorScope`, which keeps the supervisor row's literal unchanged.
That is the removal path the board entry's `## Idea` offers, and nothing beyond it.
No lens and no holistic check raised a finding.

Focus entries, each driven:

- `TestParseScope` still covers every kind's name form (`area_test.go:70-72`), and `TestIsScopeOf` does too (`area_test.go:35-37`), using the literals the removed rows used.
  `TestSupervisorScope` keeps the old supervisor assertion with the same key and expected value, so no check is loosened.
  Not a defect.
- `ScopeKind`, `KindPane`, `KindRun` and `KindAttach` are a type and constants, not functions, so `PATTERN-test-only-code`'s guard does not judge them.
  `scopeKinds` (`area.go:41`) reads all three constants, and `ParseScope` and `IsScopeOf` read `scopeKinds`.
  Main packages reach both functions through `inside.go:58,77-78,109`, from `creelcli/cli.go:1055`, `creelcli/hubdirectory.go:185` and `hubregistry.go:93`.
  Not a defect.
- No doc, spec, comment or fixture names `areaengine.Scope` (repo-wide grep, plus `_bolt/_lym/specs`, and the guard's allowlist has no `areaengine` entry).
  `doc.go`'s per-process name form and `area.go:21`'s comment on the name parts still describe what the parser reads.
  Not a defect.

The change description matches the diff, and its `two-way` door with blast radius `areaengine` holds:
the diff removes a function no production code calls and changes no record, config meaning or outward push.

## Rejected

- No `Root-Cause:` trailer: the board entry reports a failing structural guard on dead code, not a behavioural bug, so the rubric's root-cause bullet does not apply.
