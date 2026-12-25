```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the code this diff changes. **No findings.**

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `parseReviewHeader`, `splitFrontmatter` failure | Empty content; no closing `---`; blank header | Correct: same error text as before, zero header returned |
| `parseReviewHeader`, invalid YAML | Unquoted `: ` in a summary | Correct: the error keeps `%w` and the quoting hint. The old second unmarshal in `CheckReviewRound` was unreachable for such input, since `ParseReview` refused it first, so its hintless message never surfaced. |
| `parseReviewHeader`, verdict | `""`, `approved` | Correct: `parseVerdict` refuses both |
| `parseReviewHeader`, `validateFindings` failure | Finding with an empty id | Correct: error passed through |
| `parseReviewHeader`, verdict contradiction | `BLOCKING` with nil findings; `APPROVED` with one BLOCKING finding | Correct: both refused with unchanged text |
| `parseReviewHeader`, success | `APPROVED` with nil findings and a malformed prior entry | Correct: prior entries come back unchecked, as documented |
| `ParseReview` | Valid file; any failure | Correct: `Verdict(parsed.Verdict)` equals what `parseVerdict` returned, because that function does not normalise. A failure still gives `"", nil, err`. |
| `CheckReviewRound`, parse error | Malformed file, with nil and non-nil ctx | Correct: the parse error comes before any round check, as before |
| `CheckReviewRound`, nil ctx | Empty prior; one prior entry; a finding with `carries` | Correct: passes, refused, refused |
| `CheckReviewRound`, non-nil ctx | Empty `ctx.Prior` with nil findings; an unlisted prior id | Correct: passes; refused. The order `priorEntries`, `carries`, `newFindings` is unchanged. |
| `runRunner`, `hubPrime` failure | cwd outside a worktree | Correct: refused, nothing registered |
| `runRunner`, `Register` failure | Unwritable registry directory | Correct: refused, the script never starts |
| `runRunner`, `Execute` failure | Execute returns an error | Correct: error reported and record left. Once the runner is reaped, `List` finds the pid gone and drops the record, its lock file and its end notice. |
| `runRunner`, success | Exit 0, then a listing while the runner is a zombie, and one after it is reaped | Correct: a zombie is left out of the result with its file kept; the file is pruned after the reap |
| Left record, pid reused | Another process takes the pid | Correct where start times can be read: the mismatch prunes the record. On Windows the record lives while the pid runs, which is the documented bound for every self-registered role. |
| Left record, hub readers | `ownedProcesses` with `RoleActionRunner`; `registeredPushers` | Correct: both read through `runproc.List`, so an ended runner is not reported |
| `//lym:only darn-guards finalize` on `TestFarmRunRoute` | Marker placement and keys | Correct: directly above the function, same keys as the sibling guards |
| `//lym:watch` on the network module import guard | Deepest file today, in `lymnet/farmserve/testdata/seccompprobe/` | Correct: matched by `lymnet/*/*/*/*.go`, with one pattern level below it. The scan helper is covered by `internal/testkit/scankit/*.go`. |

The remaining Go hunks change comments only and have no path to run.

**Tool calls (1)**
- I read the bodies of `parseVerdict`, `splitFrontmatter`, `quotingHint` and `validateFindings`, `runproc`'s `list` and `liveness`, `registeredPushers`, `ownedProcesses`, and the runner's use in the action tests. My context held only their call sites or truncated output.

I created no throwaway repository.
