```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote holds against the code at HEAD.

Findings:

1. LOW. Card 9 Intent, added sentence: "its sentence widens to a fabric-core or farm chain part".
   - The name "farm chain" is a coinage that nothing in the run's records supports.
   - The decision record (`_lym/discussion/decision-record.md:5,7`) names the parts `farm-tier-run` and `farm-pair-bootstrap` but never calls them a "farm" chain. `_lym/fabric/origin.json` has no chain name either.
   - The only chain name in the tree is "fabric-core", at `cmd/lym/testonlycode_linux_test.go:47`.
   - The implementer has to guess what to write. Naming the later part instead, or the part family as "the farm parts (farm-core-connect, farm-tier-run, farm-pair-bootstrap)", would state a fact the records hold.

Claims checked that hold:
- Card 7: "`execution.runListed`'s empty-scope run runs no command, so it keeps calling `runTier`".
  - `internal/gatecli/run.go:646-649` still calls `runTier`.
  - `internal/gatecli/tierrun.go:114`: "A run with no invocation passes at once with nothing discovered".
  - After the change `runTier` keeps that production caller, which settles F17's premise.
- Card 7 test: `runGreenAware` alone reaches the attempt. `run.go:681-689` takes `untrackedBeforeRun` and then `runTierChecked` inside `retryTier`, so a recording executor in that attempt sees the run once. With no green record (`e.green == nil`), the carried branch is skipped.
- Card 9: "The var's comment admits such a temporary entry for a fabric-core chain part only". This matches `cmd/lym/testonlycode_linux_test.go:47-49`.
- Card 9: "only `TestMux` calls `Register`". No other card names `Mux.Register`. Card 13's `Options.Register` is the runproc registration, a different symbol.
- Card 11: the failures listed (`ErrProof`, a silence timeout, the end of the stream) match card 9's `Handshake` contract at lines 32-33.
- Card 11: the backoff and 1 s floor rules agree with the edited overview Shared Decision.

Tool calls:
- Read `runTier`, `runTierChecked` and `runGreenAware` in `internal/gatecli`, to check card 7's claims. The context held only `runListed`.
- Listed `_lym` and grepped it for `farm-tier-run`, to find where the chain is named. The context did not have it.
- Grepped `decision-record.md` for chain or part naming, to check the "farm chain" wording.
- Read `_lym/fabric/origin.json` and grepped for "fabric-core", to confirm the chain name. The context did not have it.
