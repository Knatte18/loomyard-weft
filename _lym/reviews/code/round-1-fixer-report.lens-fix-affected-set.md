```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's search (sites claiming config-change events name old and new values on every layer) and check the fix covers every one.

Findings left unchecked: none (F1 is the only finding, and I reran its search).

no findings

The other sites I looked at don't claim values for machine or local layer events:
- `internal/hubevents/configchange.go` and `internal/hubevents/doc.go` already carry the withheld-value wording.
- `pattern/PATTERN-hub-events.md` states the same rule.
- `internal/hubreconcile/doc.go:107-112`, `internal/hubreconcile/events.go:42-44`, `internal/configcli/events.go:1,28-31` and `internal/hubevents/event.go:57` promise one event per key and say nothing about values.
- The "old and new value" hits in the drift contracts and recipes concern drift cells, not config events.

My searches excluded `*_test.go`, `internal/driftengine`, `internal/driftcli`, `docs/research` and `docs/benchmarks`.

Tool calls (2):
- A repo-wide `git grep` for old/new-value and per-key-event wording and for `ConfigChangeDrafts`/`KindConfigChange`. The parent's searches covered only some directories and patterns.
- A `git grep` with trailing context over the `hubreconcile`, `configcli/events.go` and `hubevents/event.go` comments, plus a value-wording search of the event-related packages, `contracts`, `pattern` and docs. The context didn't show those comment bodies.
