No findings.

I checked both proposals as the fixer applied them.

- **F1:** The shell's early return in `readHubBaseFile` (`!m.HubWide && absent && !seedDefaults`) matches the first `if` of `decideHubBaseFile` at `internal/configsync/hubbase.go:49`. That branch reads only `m.Name` and writes nothing, so leaving `in.prime`, `in.templateBase` and `in.templateBasePresent` zero costs it nothing. The one caller passes `opts.SeedDefaults`, so the two conditions cannot drift apart. The hub-wide unreadable-base case, `profiles`, still fails as before.
- **F2:** I could not build a case against it. The summary edits are consistent with each other. I did not re-run the validator, since the fixer's own run reported ok.

Tool calls (1):
1. Read `internal/configsync/hubbase.go:30-70`, because my context did not show the early-return branch of `decideHubBaseFile`.

I created no throwaway repositories.
