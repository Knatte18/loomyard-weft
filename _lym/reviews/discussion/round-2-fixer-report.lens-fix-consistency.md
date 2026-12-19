```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked that the changed text agrees with the sibling decisions, criteria and cross-references in `decision-record.md` and `support-log.md`.

**LOW: D8's raise sentence still names only new top-level tests.**
- Changed text: "is raised by the first card that raises the package's test count, by a top-level test function or a subtest call, … with `lym gate baseline raise &lt;package&gt; --reason &lt;why&gt;` naming the new top-level tests."
- Problem: the trigger now includes subtest calls, but the reason clause still names only the new top-level tests. A card that raises the count only by adding `t.Run` steps to an existing test has no new top-level test to name.
- Evidence: in the same D8 sentence, the trigger and its reason clause no longer match. `PATTERN-test-speed.md` ("A package's count is the top-level test functions and subtest calls") counts both kinds.
- Suggested change: replace "naming the new top-level tests" with "naming the new tests or subtests".

Checked with no finding:
- **D4 and D3:** D4's new "becomes one of D3's order rows" for the pull-request close matches D3's `pairteardown` bullet ("the order and choices of `Teardown` … become pure functions in `pairteardown` with table rows").
- **D4, D6 and D7:** they now list the same wiring kinds (batch take, narrowed gate, gate pass, ledger hand-off).
- **D4's kept-for-wiring clause:** it covers the `recordingParentMerger` use in `finalize_handoff_test.go` and `finalize_test.go`. D6 now keeps those files as ledger hand-off wiring tests.
- **Acceptance criterion (D6):** its nil seams ("`VerifyCommand`, `LandLocally` and the owner seams") match the D6 bullet. "Owner seams" covers `ParentOwner`, `HandOver`, `OwnedElsewhere` and `AdoptSubject`.
- **D11 and the acceptance criterion (D4):** their wording is generic ("naming them"), so removing `fakeSubstrates` outright leaves them consistent. The inventory row then reads done under D11's first sentence.
- **`support-log.md`:** only line 15 mentions `fakeSubstrates`, and it describes the tests as they are today. It does not restate the old D4 keep clause or the old D6 closure rule.

Further tool calls:
1. Grepped `_lym/discussion/support-log.md` for twins of the changed phrases, because my context did not include the support log.

Throwaway repositories created: none.
