```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

**F1 / MEDIUM.** Changed text, report step 2: "That fits Septim's `pool_slots 1` against the 8 slots it served before."
The proposed evidence does not support the reading it is offered for.
- An approve of a pending offer without `--slots` also gives 1: `runApprove` passes the same default into `approvePending` (`internal/peercli/verbs.go:320`), and `record.go` sets `peer.Slots = max(approval.Slots, 1)`. So `pool_slots 1` cannot tell the two paths apart.
- The 8 slots were the farm link's, as the report says a few lines above ("the farm link Septim served before the peer link"). They were not a peer-record cap, so nothing shows a cap was reset from 8.
- Fix: delete the sentence.

**F1 / MEDIUM.** Changed text, report Result fault 1: "**An approve that names no hub warns of nothing.**" The `_lym/landing/summary.md` bullet "An approve that names no hub warns of nothing." says the same.
The claim is false for one of the two approve paths.
- An approve of a pending offer without `--hubs` takes the offer's hubs that are not declined (`internal/peercli/approve.go:70-78`).
- Its prompt prints `Hubs: none` or `Hubs it stops accepting work for: …` before the yes (`approve.go:168-192`).
- Only the change of an already-approved peer drops the hubs silently. The preamble and the index say "re-approve"; the fault heading and the summary bullet should say it too.

The other proposals carried out (F2–F10) produced no case against them. For F4, `docs/gate-farm.md:217` and `:237-238` agree that the caller logs in to Septim as the farm user through the drop-in. For F1's `pairing_code` argument, the terminal summary renderer prints a short field like that one, so its absence from the outputs is consistent.

No throwaway repositories created.

Tool calls:
1. grep of `docs/gate-farm.md` for dial, login and drop-in lines: who logs in to whom, which F4 rests on and my context lacked.
2. grep for `pairing_code` and envelope rendering in `internal/peercli`, `internal/output` and `internal/clihelp`: whether an operator's terminal output can omit the code; not in context.
3. Read of `lymnet/peerengine/record.go` (`Approve`) and grep for `Summary`: what the change path does to hubs and slots; not in context.
4. Read of `internal/output/summary.go` renderer: whether the summary hides `pairing_code`; not in context.
