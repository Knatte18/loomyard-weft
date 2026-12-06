---
round: 1
focus:
  - "internal/gatecli/redfirstpython.go against the Red-first section: does the checkout export the base tree, keep the head's test-side text, link `.venv` through `internal/fslink`, and run no shared build; are the link and the temporary checkout cleaned up on every failure path?"
  - "internal/gatecli/redfirstpython.go and tiers.go: the per-tier JUnit file lies outside the checkout, is kept after counting, and the verdict reads it at any exit code, so pytest's exit 5 never hides a collection error or a failed case; a missing or empty file must not read as green."
  - "internal/pythonimpact/changedtests.go: does it name added and changed pytest functions, with decorators and number literals, node ids included; check renamed, moved, deleted and class-nested tests, and parametrized ids."
  - "The commit that reworks internal/gatecli/redfirstdotnet.go into the shared `keepWorkingTreeText`: does the dotnet path behave as before, with no existing test assertion loosened?"
  - "internal/planparser (glyphref.go, pythonseed.go, plankind.go): the Go self-glyph fallback for a path under every non-Go alphabet must not change csharp or Go parsing; the python plan kind turns on Python card seeds and no Go toolchain check."
  - "internal/gatecli/pythonscope.go and scopekind.go: with `card_as_diff` false, --card derives scope from the seeds through `pythonimpact.DeriveCards`, and falls back to whole with a message when no seed is Python, as `deriveDotnetScope` does."
  - "internal/langtable (languages.yaml, langtable.go) and docs/languages.md: python row's red_first, plan group and name_prefixes agree with the Go declarations and the kinds table; go.mod and go.sum take quarry v0.5.0 only."
  - "Test economy across the new test files (redfirstpython_test.go, pythonseed_test.go, changedtests_test.go, derive_test.go): tautological expected values, per-helper tests already covered by a public-surface test, and any assertion on static prose."
---

Seed focus drawn from the decision record's Red-first and Plan glyphs sections and the diff's file list.
