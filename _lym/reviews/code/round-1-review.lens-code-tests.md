```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or changes, the test that pins it:

- **An orch strand (`ly:orch`) parks an entry and lifts a park:** pinned by `TestParkGuards` rows "the orch parks an entry" and "the orch lifts a park" (`internal/boardengine/park_test.go:60`, `:70`), each checking the park left on the entry.
- **The numbered and beam orch name forms pass the park guard:** pinned by the rows "a numbered orch parks an entry" and "a beam's orch lifts a park" (`park_test.go:65`, `:75`).
- **A run's agent is still refused when it parks, lifts or removes a parked entry, and a refused write leaves board.json byte-identical:** pinned by the rows at `park_test.go:80`, `:85` and `:90`, with the byte-compare at `:168-174`.
- **A run's agent still edits, merges into and prunes a parked entry, and the park survives:** pinned by the rows at `park_test.go:92`, `:97` and `:103`.
- **A release under a park stays refused for the orch, so an orch's park holds against its own later releases:** pinned by the row "the orch releases a parked task" (`park_test.go:122`).
- **A release under a park stays refused for the operator, for a parked project's members and for its front task:** pinned by the existing rows at `park_test.go:113`, `:116` and `:124`, whose refusal texts are unchanged.
- **The triage, intake and dobby strands are still refused:** no row of their own. These names carry no slug and are not the orch role, so they take the same branch the run-agent rows already pin. Under the lens rule, a missing test for a single case is no finding.

Findings: none.

The diff adds no narrow test of its own. Every new case is a row in the existing table test `TestParkGuards`, and the renamed rows keep their original refusal texts and expected parks. Every critical behaviour above has a row that would fail if it broke.

I created no throwaway repositories.

Tool calls:
1. Grepped `internal/agentname/*_test.go` and `internal/boardengine/*_test.go` for existing tests of orch-role matching and queue guards. The reading manifest held no test file other than `park_test.go`, and I needed to know whether a test elsewhere already covered the new name-form rows.
