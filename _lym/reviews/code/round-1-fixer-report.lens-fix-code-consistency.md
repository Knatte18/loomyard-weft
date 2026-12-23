```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

Sets left unchecked: none.

no findings

- **F1:** the panic has one site, `runFarm`, so it has no twin.
- **F3:** the peers directory list in `pattern/PATTERN-lym-files.md` now names the window script.
- **F4:** the changed sentence appears only in `lymnet/farmserve/peerruns.go` and its test, and the two agree.
- **F5:** I found no other doc that says a farm without the status directory shows nothing.
- **F6:** the places still naming only "runs for peers" describe the record's location, the runs themselves or the hub view's runs group, which the review said to leave.
- **Outside the change set (not a finding):** the untouched warning in `keepPeerRuns` still says "the runs for peers are not shown on this machine".

Calls made:
- A grep for wording about runs for peers, the watch view and the status record (F6 and F5), because my context held only the sites the review named.
- A grep for the window script, the Windows script, the changed window sentence and "shows nothing" (F3, F4, F5), because my context lacked the repository-wide hits.
- A read of the `lym farm watch` comment in `modes.go`, that section of `docs/gate-farm.md` and the diff of the docs, pattern and `sshwords.go`, because my context held only parts of them.

I created no throwaway repositories.
