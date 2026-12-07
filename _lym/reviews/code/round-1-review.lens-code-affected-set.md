```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch.

**Per change, the set found and whether it is covered**

- **`applyEdits` moved out of `commitEdits`** (`glyphchain_helper_test.go:48-72`, `glyphchain_integration_test.go:45-50`).
  - Callers: `commitEdits`, used by the integration legs, plus the two new uses in `glyphchain_python_test.go`. All are covered and the behaviour matches the old inline loop line for line.
  - The integration file's imports: `os`, `strings` and `filepath` are still used there (lines 33, 109-130, 483, 528), so no import is orphaned.
  - The helper file's header says the builders are shared by the glyph-chain legs of both test tiers. That is still true.
  - `tools/godocreflow` also has an `applyEdits`. It is a separate package, so there is no clash. Covered.
- **New `TestGlyphChain_Python` and its helpers** (`copyPythonChainFixture`, `circleFile`).
  - Shared helpers it uses: `writeLanguagePlan`, `assertPlanGate`, `assertDispatch`, `readCardFile`, `sortedKeys`, the card builders, `renameMechanic` and `driftTestTimestamp`. It calls them as they are and changes none of their signatures. Covered.
  - Repository rules:
    - PATTERN-test-speed: the test opens with `tiergate.Require(t, 0)`, calls `t.Parallel`, has no build tag and spawns no git, exec or lymbin, the same as `TestGlyphChain_CSharp`.
    - It reads only its own package's `testdata`, so it needs no `//lym:guard`.
    - PATTERN-test-isolation: it uses `t.TempDir` copies.
    - PATTERN-test-stand-ins: the quarry deltas it builds stand in for a library outside the repository, which `TestGlyphChain_CSharp` and the existing drift and scope tests already do.
    - Covered.
- **New fixture `internal/planglyph/testdata/pythonchain/**`.**
  - Repository guards that walk `testdata`: `cmd/lym/csharpfixtures_integration_test.go` collects only `.cs` files, so the Python files don't reach it. No pytest or ruff config or gate tier finds `tests/test_circle.py`; `gate.yaml`, `_lym` config and the root hold no Python tooling config.
  - PATTERN-language-table: the fixture paths are fixture data, not a language-table row's file-name literal.
  - Covered.
- **Commit `0d6c31fb2` message.** It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: no check is loosened, because `commitEdits` behaves the same, and the task fixes no bug, per the decision record. Covered.
- **Declared PATTERN changes:** none are declared, so there was nothing to check.
- **Stencil wording:** the diff touches no stencil.

**Findings**

None.

**Tool calls**

1. Grepped `_lym`, `.github`, `gate.yaml`, `_lym/config` and the repo root for pytest, ruff or Python config, and `cmd/lym` tests for `testdata` walkers. My context didn't show whether any repository guard or gate tier would pick up the new `.py` fixture.
2. Grepped `cmd/lym/csharpfixtures_integration_test.go` for its walk filter, and searched the repo for other references to `applyEdits` or `commitEdits`. My context didn't show that guard's file filter or any reference outside the package.

I created no throwaway repositories.
