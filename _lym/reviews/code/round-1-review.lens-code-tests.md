```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, name the test that pins it.

Per behaviour, the test that pins it:
- New file `docs/research/speed/gate-test-parallel-2026-11-30.md` (diff lines 1–111): a measurement report and static prose. It adds no code behaviour. The rubric exempts static prose of a doc, so it needs no test.
- The tier1 `GOFLAGS` gains `-parallel=12` (hub config `_lym/config/gate.yaml`, `_bolt` commit `97438ac6e0`): this edit is outside the review range's diff. It is a hub config value, not repository code, so this diff has no code behaviour a test row could pin. The seven measurement calls in the gate run records stand as the check that the flag causes no failure, and the decision record asks for those calls, not for a test.

Findings: none. The diff adds or changes no code, so no behaviour lacks a test, and it adds no test that could be redundant, tautological or an assertion on prose.

Tool calls: none.
