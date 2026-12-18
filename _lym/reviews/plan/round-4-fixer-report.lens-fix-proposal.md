```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F25–F28, F30), with F29 treated as a parent ruling.

No findings.

- F27: `lackingRootSteps(d, dirs, record, farmUserPending)` exists at `internal/peercli/start.go:73`. It passes `distro` from `d.wsl()` to `peerengine.LackingRootSteps`, so the card's sentence holds.
- F30: `agentname.RoleOrch` is `"orch"` (`internal/agentname/agentname.go:52`). `FormatMachineAddress(machine, name string)` exists at line 219. The card passes `peer` and `"<shortname>:"+agentname.RoleOrch`, so it matches both signatures.
- F25, F26 and F28 are card-text changes taken from the ahead-align entries and the reviewer's verified fix. I built no counter-case against them.
- F29 (choice b) was settled by the parent's ruling, not a reviewer proposal, so I did not challenge it.

I created no throwaway repositories.

Tool calls made:
1. One Bash call that greps `internal/peercli` and `internal/agentname` for `lackingRootSteps`, `FormatMachineAddress` and `RoleOrch`, and prints `lackingRootSteps` from `start.go`. My context lacked their signatures, which F27 and F30 rest on.
