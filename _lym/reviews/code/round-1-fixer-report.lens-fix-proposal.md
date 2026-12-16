```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fixer applied as written (lens fix-proposal).

**1. MEDIUM. `internal/slackcli/hook.go`, `promptHook` (F3): removing the log read also removed the only check that the caller really is in the orch's pane.**
- The review said to keep `orchClient` because it "refuses a process in no orch's pane". That premise is false. `orchClient` only checks that the strand name has the orch form (`creelengine.IsOrchStrand`).
- `creelcli.NewStrandClient` only builds a claim from that name (`internal/creelcli/goclient.go:67-71`).
- The pane check happens in the daemon when a call arrives: `resolveSender` (`internal/creelengine/identity.go:72-95`), reached from `server.go:346`. It refuses a claim from another strand's pane, or from outside every pane (`ErrStrandClaimOutsidePane`).
- `client.Log` was the prompt path's only daemon call. `writePresence` is a plain file write (`internal/slackcli/records.go:36-38`).
- Concrete case: the presence is `slack`, and a process outside the orch's pane, with `LYM_STRAND_NAME` naming the orch, runs `lym slack hook claude` with a typed prompt. Before the fix, `Log` refused it and the presence stayed `slack`. Now the presence switches to `terminal` and replies stop going to Slack.
- Two texts are now wrong for the prompt path: the `orchClient` comment "creel refuses a claim from outside that strand's pane" (`hook.go`, above `orchClient`), and the help line "It runs only in an orch's pane".
- No test catches this, since the fake client never modelled the refusal.
- The package already has its own pane check, `paneRefusal(c.pane(), …)` in `pane.go`, which the state-changing verbs run.

**2. LOW. `internal/creelcli/cli.go` help for `inject`, and the `docs/overview.md` creel entry (F1, F6): both still say every slash command with no argument is typed as it is.**
- After F1, only names made of ASCII letters, digits, `-`, `_` and `:` are typed bare.
- A custom command with a `.` or a non-ASCII letter in its name, such as `/release.v2`, is now typed under its sender and does not run. The help says "Only a slash command with no argument, such as /clear, is typed as it is and runs as a command".
- `doc.go` and the change summary state the character set; these two texts do not.

I found nothing that breaks in the proposals for F2, F4, F5, F7 or F8. I did not read `contracts/orchrole/orch-role.md` against the F2 sentence.

No throwaway repositories created.

Tool calls:
- `wiring.go` `newStrandClient` and a `Log` search: my context lacked how the hook's creel client is built.
- `goclient.go` `NewStrandClient` and `Log`: my context lacked whether building the client checks the pane.
- Search for the daemon's sender resolution in `server.go`: my context lacked whether the log verb resolves the caller.
- `identity.go` `resolveSender`, `writePresence` and the `slackcli` pane checks: my context lacked what gets refused and whether anything else guards the presence write.
