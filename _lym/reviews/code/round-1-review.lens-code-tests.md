```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. I checked the diff's tests against the behaviours it adds.

**Critical behaviours and the tests that pin them**

- **The `fix-code` fan resolves to `fix-code-correctness`, `fix-code-consistency`, `fix-proposal` in that order.** A wrong fan would send the wrong lenses to every Code-Review fixer round.
  - Pinned by `TestConfigTemplate_DecodesAndIsSelfConsistent`: the `wantOrders["fix-code"]` row checked through `ResolveFan` (`internal/lenses/config_test.go:393`, `:396-415`) and the fan size of 3 (`:374`).
- **Every fan names only defined lenses, so `fix-code-consistency` must exist.** A broken fan makes `ResolveFan` refuse it and stops the fixer.
  - Pinned by the same test's undefined-lens loop (`config_test.go:367-373`) and its lens count of 39 (`:359`).
- **The plan and discussion fixer fans still use `fix-consistency` and `fix-affected-set` unchanged.**
  - Pinned by the same test's rows `fix-plan` (`:391`) and `fix-discussion` (`:390`).
- **The new lens text:** this is static prose and exempt, so no test is required for it.

**Findings**

1. MEDIUM, class `design`
   - Location: `internal/lenses/config_test.go:443-448`
   - Summary: the diff adds four new assertions on the static prose of the `fix-code-consistency` lens text:
     - "whose twin elsewhere was left as it was"
     - "rerun the finding's own search with one tool call per finding"
     - "check the fix covers every member, not only those the review named"
     - "rerun the searches for the most severe findings first"
   - Evidence: the rubric's Test economy bullet names "a new assertion on the static prose of a stencil, spec, doc or other text" as a finding. `pattern/PATTERN-test-speed.md:336-340` says "No test pins a stencil's static prose … Review guards the wording."
   - The change description gives the reason in `_lym/landing/summary.md:19`: "pinned, so a later edit cannot drop one". The rule says review guards wording, so that reason does not license the pin.
   - Mitigating: the same test already pins prose of other lenses (`:428-454`, such as `coverage`, `code-tests`, `board-scope`). The handler should weigh whether lens texts count as "other text" under the rubric.
   - Fix: drop the `fix-code-consistency` entry from the phrase-pin map.

No narrow tests were added. The diff changes rows and assertions in the existing broad test only, so it has no redundancy finding.

Tool calls: none. I made no throwaway repository.
