```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced the diff's changes to the decisions in the decision record.

**Decisions**
- G1, the board entry's Goal: "Find what the case races with and make it hold, or say why it cannot." Built by C1. The commit's `Root-Cause:` trailer names the race (ETXTBSY), and the change description names it too.
- A1, added after Discussion by the parent, "No test seam: the ETXTBSY race needs a concurrent fork during the stub write". It asks for each stub to be written before `t.Parallel()` and for no red-first test. Built by C1, and the diff adds no test, as A1 says.

**Changes**
- C1, in `internal/termwindow/termwindow_integration_test.go`. Hunk 1 removes the top-level `t.Parallel()` at line 97 of the base. Hunk 2, lines 144–165, moves each case's TempDir, Mkdir and stub write out of the subtests into a loop before `t.Parallel()` at line 160. The subtests now only run the window line. Traces to A1 and to G1.

No other hunk exists: the diff is one file with two hunks, so nothing falls outside these decisions.

Findings: none.

Tool calls: none.
