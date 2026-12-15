```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside its lines (lens code-affected-set).

**Set per change**

The diff makes one change: two comment lines in `internal/patternlint/doc.go:19-20`. No signature, output, key, message, file shape or behaviour changes.

| Member of the set | State |
|---|---|
| `internal/patternlint/doc.go:13-17`, the section's own rule | Covered. The new bound follows from line 17, where a merge counts only when the base holds the merged commit. |
| `internal/patternlint/lint.go:140-164` (`latestParentMerge`), the code described | Covered. It tests `IsAncestor(merge.parentTip, base)`, as the new lines say. |
| Callers: `runLints`, `lintPatternCmd`, `NewVerifyGate`, `PatternBaseReader` | Covered. They are unaffected because no signature or result changes. |
| `internal/pattern/headroom.go:7-13` and `internal/pattern/doc.go:65` | Covered. Both speak of a merge of the parent only, which stays true. |
| `internal/loomcli/lintpattern.go` `Long` text, `docs/overview.md:1704-1708` | Covered. Both limit the pass to a merge of the parent, and neither claims it for the parent's own parent. |
| `pattern/PATTERN-gate-slot.md:75-78` | Covered. It also says "a merge of the parent", so no edit is forced. |
| `contracts/specs/loom-plan-checks-spec.md:241-243` | Covered, with the same wording and scope. |
| `contracts/stencils/loom/loom-block-plan-format.md:32` | Covered. It names the headroom line only. |
| `mergeParentBody` in `internal/beamcli/mergeparent.go`, the merge task's instructions | Covered. It lets the task "fix what the merge broke" to make the gate pass, so the cut the bound asks for is allowed. |
| Tests: `lintfamily_integration_test.go`, `gates_test.go`, `headroom_test.go`, `failurereport_integration_test.go` | Covered. Behaviour is unchanged, and the search showed no test that reads the doc text. |

**Rubric parts assigned to this lens**

- **Stencil wording:** the diff changes no stencil.
- **Repository rules:** `doc.go` documents only its own package, as `PATTERN-code-conventions` asks.
- **Declared PATTERN changes:** the directive declares none.
- **Commit message and departures:** the message describes a documented bound and claims no behaviour change. It has no `Pattern-Departure:` trailer, and none is needed.

**Findings**

None.

**Tool calls**

1. One grep over the repository's Go, Markdown, YAML and template files, excluding research and run records, for "merge of the parent", "parent merge" and "headroom line". My context lacked the specs, the stencils and `internal/pattern/doc.go`.

I created no throwaway repository.
