```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change to the plan's decisions and checked that each decision is built.

**Per change → decision**
| Change | Decision |
|---|---|
| Tailnet node `ID`, `NodeAt`, recording | D3 (card 1) |
| `peerproof.go`, sealed `Conn`, `PeerHello` | D3 (card 2) |
| One slot pool: scheduler, policy, `slots`, farm panel, `gateslot` and `lymdirs`/`netdirs` text | D9 (card 3) |
| `lym peer join`, role fields, `terminal.go`, unit restart, systemd fixture | D1, D15 (card 4) |
| Role checks on placement, lease and starts; `ServingOff`/serve removal; F2 origin refusal | D2, D14, F2 (card 5) |
| `leave`, `block`, `forget` | D1, D8 (card 6). The leftover key-line repair in `runForget` carries over the old `runRevoke` behaviour. |
| Learning, offers and approvals removed, `removedVerbs`, board/stencil/glossary/`stopclass` text | D3, D14, D16, F8 (card 7) |
| `PeerNotFarming`, `PeerBlocksUs` | D2 (card 8) |
| `AskRound`, release pin, setup record key, Slack list | D11, D1, D10 (card 9) |
| `join --ssh`, `admit`, `sshlink.go`, link socket | D5 (card 10) |
| Status feed, script forms, `HiddenSource` | D4 (card 11) |
| `trustOrch` on mail | D10 (card 12) |
| `lym peer list` runs both ways, `viewcli`/`hubview` | D14 (card 13) |
| Docs, pattern files, test fixtures and test edits | forced by the changes above |
| `//lym:only` markers in `cmd/lym/clitree_test.go` and `internal/pattern/overview_test.go` | **none** (finding 1) |

**Per decision → built by**
- D1: cards 4, 6 and 9.
- D2: cards 5 and 8.
- D3: cards 1, 2 and 7.
- D4: card 11.
- D5: card 10.
- D8: cards 6, 7 and 10.
- D9: card 3.
- D10: cards 9 and 12.
- D11: cards 9 and 10.
- D14: cards 5, 6, 7 and 13.
- D15: cards 4, 5 and 9. Step 3, the farm user's script, is left to a later part by the record's scope.
- D16: card 7.
- F2: cards 5 and 7.
- F8: card 7, where the plan states the bound.

No decision is left unbuilt.

**Findings**

1. **MEDIUM, scope.** `cmd/lym/clitree_test.go:321` and the `//lym:only` line above `TestOverview_RealFilePassesCheck` in `internal/pattern/overview_test.go`
   - Commit `e53681712` ("1: read the stable node id … (fix)", empty body) replaces the gate keys `webster webster-fix` with `weave` in both markers. No decision or plan card asks for this, and no trailer explains it.
   - The repository still names `webster-fix` as a live gate key (`contracts/specs/loom-plan-spec.md:342,345`). `weave` appears nowhere else as a gate key: `git grep -w weave` finds only the recipe row `Weave` in prose and yaml, plus one of these two markers (the other is in the same pair).
   - A marker holds a test to the keys it lists, so `webster`/`webster-fix` gate calls would no longer run these two tests. No `Loosened-Check:` trailer records that.
   - Evidence: the `git diff` hunk of `overview_test.go`, and `git show --stat e53681712`, which shows one line changed in each of the two files.

2. **NIT, consistency.** `pattern/PATTERN-network-module.md:41`
   - Card 7 lists this file under Edit, but the diff does not change it.
   - It still says the peer service asks the hub facts "at each offer exchange". The plan's shared decision keeps "Offer" as a code name only and says no message, doc or help text calls it an offer.

Outside my lens: `cmd/lym/sandbox_coverage_test.go`, in the `peer` entry of `excludedModules`, reads "rewritethe".

**Tool calls**
1. `git log` with bodies, plus a list of changed files no plan card names. The manifest had no full commit bodies or that cross-check.
2. Diffs of `overview_test.go`, `systemd.txt`, `lymdirs`, `netdirs` and `stopclass`. These hunks were not in my context. The name-status half of this call failed on a pathspec.
3. `git show` of `e53681712`, the non-Go name-status list and a grep for the role names. I needed the commit's extent and which card-listed files had changed.
4. The base `runRevoke`, `PATTERN-network-module.md` matches and the marker lines at base and HEAD. None of these were in context.
5. A repository grep for `weave` and `lym:only`, to see whether the new key exists. That was not in context.

I created no throwaway repository.
