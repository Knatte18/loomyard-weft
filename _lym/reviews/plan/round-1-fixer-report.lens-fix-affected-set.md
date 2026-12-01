```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the search behind each finding whose premise is a set, to check the fix covers every member.

Findings left unchecked: none. F1, F2, F4, F6, F8, F12, F13 and F16 were rerun or checked against files the context holds whole. F3, F5, F7, F9, F10, F11, F14, F15 and F17 have no set premise.

**LOW** — card 4's rewritten drop sentence ("It drops the wording-only row of the empty marker and the both-`.lym` row").
- **Summary:** no separate "both-`.lym` row" exists. The re-run's refusal over both `.lym` directories is inside the restore-failure subtest, and the same card keeps "the restore failure". So the sentence drops part of a subtest it also keeps.
- **Evidence:** `anchorchange_integration_test.go:584` is `t.Run("A restore that fails keeps the record, and the re-run refuses over both .lym directories", ...)`. It is the only subtest that matches "both .lym".

The other sets are covered:
- **F4:** the refusal group at `anchorchange_integration_test.go:305-457` holds 14 rows. Each is either named in card 4's keep list (validator, reserved, neither-tracks, link, upstream-only, real wired name, the three held-lock rows, killed record, no committed marker, untracked path, uncommitted marker) or dropped (the empty marker). No other subtest calls `requireAnchorRefusal`; the only calls are at lines 334 and 454.
- **F1:** card 8, together with cards 5 and 7, judges all six lifecycle tests and all six `TestDropLocal` subtests.
- **F2:** `CommitAnchoredPathsWithTrailers`' refused-trailer table (`trailercommit_integration_test.go:290`) was never cut, so no third entry point is left unreached.
- **F6:** of `TestOriginNamespaceAt`'s four message rows, two stay and two move to the core.
- **F13:** exactly five fabricengine test files import above fabric, matching card 7's five.
- **F16:** the other "both anchors" comments are the ones card 8 already names (`livestate_matrix_test.go:299`, `:370`, `livestate_verbs_test.go:63`) plus `hubworkspace_test.go:54`, which is not the matrix's.

Outside this lens, five pre-existing `TestAnchorChange` subtests that are not refusals appear in no keep list: lines 247, 459, 558, 711 and 744. The fix did not touch that list.

Tool calls:
1. A grep over the fabricengine tests for "both anchors", the above-fabric imports, `CommitAnchoredPathsWithTrailers` callers and `requireAnchorRefusal` callers. The context held only spans of these files.
2. The `livestate_verbs_test.go` header and lines 58-66, plus the `TestAnchorChange` subtest list. The context had only lines 300-459 of the anchor change test and lines 1200-1220 of the verbs file.
