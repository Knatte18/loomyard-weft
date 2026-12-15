```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `94f30a950..HEAD`.

**List**

The diff adds or changes no function, branch or error path. It adds two comment lines, `internal/patternlint/doc.go:19-20`. I ran the code they describe, by reading and not by execution, to check that the statement holds. H is the headroom line.

| Path | Case | Result |
|---|---|---|
| `Lint` → `BaseAt` → `mergedBytes` → `latestParentMerge` | Fork at H-200, and the beam and its parent each add 150. The task forks at beam tip `b` and merges parent tip `p`. `IsAncestor(p, b)` is false, so there is no merge and `mergedBytes` is 0. The limit is max(H-50, H) = H and the head is H+100, so the lint says "cut 100 bytes". | Doc correct |
| `HeadroomLimit`, boundary | The combined size is exactly H, so `len(head) <= limit` and there is no finding. The doc says only growth "past its limit" must be cut. | Doc correct |
| `HeadroomLimit`, base already over the line | The base is H+50 and `mergedBytes` is 0, so the limit is H+50. "Its limit" covers this, where "the headroom line" would not. | Doc correct |
| `latestParentMerge`, no merge made | `p` is already in `b`, so the merge is up to date and the listing is empty. There is no growth. | Doc not contradicted |
| `mergedBytes`, a later merge of the beam | The task then merges beam tip `b2`, whose overview is unchanged. That merge counts, and the fork is `b`. `earlierMerged` is 0, so own = H+100 and excess = 100. The limit stays H and the 100 bytes are still charged. | Doc correct |
| `Lint`, empty base | The base becomes HEAD, the range `HEAD..HEAD` is empty, and committed merge growth is in the base. There is no finding. The doc's "base lies on the parent branch" describes the merge-base callers, as line 17 already does. | Doc not contradicted |
| Error paths (`rev-list`, `IsAncestor`, `MergeBase`, `readOverview`) | Each failure is returned wrapped or passed up as an error, never as a finding. The diff does not touch them. | Correct, unchanged |

**Findings**

None.

**Tool calls**

None. No throwaway repository was created.
