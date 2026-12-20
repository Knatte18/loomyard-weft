```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record.

**Decisions** (the record's `## Goal` holds the board entry, and the record has no `Added after Discussion` entries):
- G1: `lym machine start` starts no farm server on a machine that serves no peer, so it runs no swap probe there.
- G2: a machine start whose only failure is a part the machine does not use reports success.

**Per change:**
- C1, `internal/machinecli/farmserver.go:35-36`: the `acceptsWork` gate. The farm server now starts only when an approved peer has a non-empty `Hubs` list. Traces to G1, and to G2, since the unused farm server part no longer runs or reports `failed`.
- C2, `internal/machinecli/farmserver.go:26-28`: the doc comment of `startOwnUserServer` states the new nil case. Forced by C1.
- C3, `internal/machinecli/start.go:142`: the comment on the `FarmServer` field now says "serves no peer's hub". Forced by C1.
- C4, `internal/machinecli/doc.go:60-62`: the package doc states the new condition and that a farm user's machine runs no probe. Forced by C1.
- C5, `internal/machinecli/cli.go` Long help in commit 9ed36689: adds the accepted-hub condition. Forced by C1.
- C6, `internal/machinecli/cli.go` Long help in commit 9015664a: shortened, dropping "to a subordinate id with the home directory masked" and the word "so". Forced by C5, because it brings the text back under the `maxLongBytes` cap that `cmd/lym/clitree_test.go:169` sets (2000 bytes).
- C7, `internal/machinecli/start_test.go:724-855`: the test is renamed, gains the row `APeerWithNoAcceptedHubStartsNone`, and `serveOwnUser` now takes origins so the rows that start the server accept a hub. Forced by C1, and it covers G1.

**Per decision:**
- G1 is built by C1. C2 through C7 are edits C1 forces.
- G2 is built by C1. The exit code was already 0 when a process failed: the existing assertion at `internal/machinecli/start_test.go:808-810` pins it. So the `failed` the entry reports was the `farm_server` outcome, and C1 stops it from appearing on a machine with no accepted hub. The peer service is a part a sender machine uses, and its gate (`record.PeerService`) is unchanged, which fits G2.

**Findings:** none. Every change traces to G1 or G2 or is an edit a traced change forces, and both decisions are built.

Tool calls: none. My inherited context held the diff, the decision record, the commit log and the code each change touches.
