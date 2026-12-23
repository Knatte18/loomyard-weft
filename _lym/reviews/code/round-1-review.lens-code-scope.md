```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope). The answer key is the decision record alone, and it holds no `Added after Discussion` entries.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `internal/loomcli/pawlwiring.go`: `writeNewBeamSettings` sets `pull_request` to `off` before the first mark and commits it | D1, D2, D3 |
| 2 | `pawlwiring.go`: the `AnchoredPathHasContent` guard is removed | Forced by 1: the file always exists after the set |
| 3 | `internal/loomcore/runnotices.go` and its test: subject helper renamed and reworded | Forced by 1: the old subject names only the accounts |
| 4 | `internal/landingshed/finalize.go`: `PullRequestKey` is left out of a beam landing's notice, and the comment is updated | D7 |
| 5 | `finalize_test.go` | Forced by 4 |
| 6 | `recordsfamily_beam_test.go` | Forced by 1; covers D1 and D2 |
| 7 | `internal/beamcli/cli.go`: help line with the start value | D8 |
| 8 | `cli.go`: trimmed wording elsewhere in the same `Long` text, including the dropped "since its anchor reached no run record" | Forced by 7: the text went from 1986 to 1995 bytes, under a tested cap of 2000 |
| 9 | `README.md`, `docs/overview.md`, `internal/beamcli/doc.go`, `internal/pawlengine/doc.go`, `internal/pawlengine/deps.go` | D8 |
| 10 | `contracts/orchrole/role-beams.md`: start value, how to change it, and when | D8. "Only on the operator's word" follows D2's "a value the operator sets" |

**Decisions to changes**

| Decision | Built by |
|---|---|
| D1: a new beam starts with `off` in its own `beam.yaml`, whatever the parent or prime has | 1, 6 |
| D2: written once, and a later value stays when Beam-Up runs again | 1 (return on `origin.Beam`), 6 |
| D3: an existing beam keeps its setting | 1 (same return) |
| D4: the shipped default and the prime's value stay | No change needed; `template.yaml` is untouched, and the write goes to the worktree layer |
| D5: `off` still opens a pull request where GitHub's rules require one | No change needed; the resolver is untouched |
| D6: `lym beam pr open` still works | No change needed; the verb is untouched |
| D7: the landing carries the value to no parent, and the notice does not name it | 4, 5; Finalize already carries no config files |
| D8: state the start value in the create help, the docs and the orch role | 7, 9, 10 |

**Findings:** none. No change is unrequested, and no decision is left unbuilt.

**Tool calls**
1. Searched non-test and test code for a cap on help length, to see whether change 8 was forced. My context held no such rule, and this search did not find it.
2. Searched the tests that read `.Long`, because the first search missed the cap. It found the check at `cmd/lym/clitree_test.go:280`.
3. Read the cap's value (`cmd/lym/clitree_test.go:169`) and measured the create help at the base and at HEAD. My context had neither the cap nor the sizes.

I created no throwaway repositories.
