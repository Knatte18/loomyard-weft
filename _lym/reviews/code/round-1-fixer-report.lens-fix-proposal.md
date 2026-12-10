```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (new outcome text for the study preamble and index entry) that the fixer carried out as proposed.

Every claim in the new outcome holds against the code:
- **`LocalReadOnly` sites:** the gate's prebuild (`internal/gaterun/prebuild.go:102`), source key (`internal/gaterun/sourcekey.go:151`) and package expansion (`internal/gatecli/green.go:719`), and all three `impactset` `go list` sites (`derive.go:62`, `guards.go:138`, `mains.go:34`).
- **`Local` only:** the farm's hub-side Go calls (`internal/farmlisten/language.go:126`, `internal/farmlisten/dependencies.go:401`).

That matches proposed changes 2 and 8 word for word.

The fix also avoids a flaw in the proposal. The review's fix lists the unmade changes as "1, 3-7, 9 and 10", but the study lists 15 proposed changes, so changes 11 to 15 would have been left out. The fixer wrote "the other proposed changes are not made" instead, which covers every unmade change.

The outcome still opens `open;`, and `status: open` is unchanged, so the README outcome agrees with the preamble's status. `TestResearchPreamble` passed.

No findings.

Tool calls:
- One grep for `gocmdenv.Local`/`LocalReadOnly` call sites. My context held only the review's description of which pin each site uses, not the code.

No throwaway repositories created.
