```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's functions, branches and error paths.

List, per function or branch:

- None. The diff in `.lym/burler/review-802914582/diff/001-docs-research.diff` adds only `docs/research/peer-machines-live-trial.md` and one entry in `docs/research/README.md`. It adds or changes no function, branch or error path, so I had no code to step through.

Findings: none.

This is outside my lens, for the handler. The report says lym itself behaves in certain ways, and those statements do not follow from the code:
- Fault 2 says Septim's approve went "through tailnet discovery with no offer token" and asked no pairing code. But the pending-offer path always prompts and always returns `pairing_code` (`internal/peercli/approve.go:100`, `:118`). A token-less call with no prompt only happens through the already-approved re-approve path (`internal/peercli/verbs.go:309-321`).
- "sshd's drop-in ... held on both machines" is also wrong. Only a farm-user machine writes the drop-in (`lymnet/peerengine/doc.go:58`), and Neve runs in own-user mode.

Tool calls: none.
