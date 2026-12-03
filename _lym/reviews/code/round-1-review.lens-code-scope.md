```yaml
lens: code-scope
outcome: reported
```

**code-scope: trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it**

Decisions (a decision record alone: the goal points of the board entry under `## Goal`; the record has no `Added after Discussion` entries):

- G1: record a config write from the machine or local layer without its value, naming only the module, key and layer.
- G2: so that nothing the local layer keeps off git reaches a pushed record.

Per change:

- C1, `internal/hubevents/configchange.go:19,38-42`: the `untracked` test against `configengine.LayerMachine` and `LayerLocal`, and the per-key wording `&lt;key&gt; changed in the &lt;layer&gt; layer; its value is not recorded`. Traces to G1.
- C2, `internal/hubevents/configchange.go:26-29`: for an untracked layer, the unreadable-file event leaves out the parse error. Traces to G2, because a YAML parse error can quote a value. It keeps the module and layer and has no key, since no key can be read.
- C3, `internal/hubevents/configchange.go:11-17`, the doc comment, including commit `80c96f7f1`'s re-break of its lines: forced by C1 and C2, which made the old contract stale.
- C4, `internal/hubevents/configchange_test.go`, new: forced by C1 and C2, as the tests of the changed behaviour.
- C5, `internal/hubevents/doc.go:33-34`: forced by C1, because the package doc describes `ConfigChangeDrafts`' wording.
- C6, `pattern/PATTERN-hub-events.md:22-23`: forced by C1, because the rule document's config-change bullet describes what an event holds.

Per decision:

- G1 is built by C1, and documented by C3, C5 and C6.
- G2 is built by C1 and C2.

Findings: none. Every change traces to G1 or G2 or is forced by a traced change, and both goal points are built. No commit in the range carries a `Pattern-Departure:` trailer, and nothing needs one.

Throwaway repositories created: none.

Tool calls: none.
