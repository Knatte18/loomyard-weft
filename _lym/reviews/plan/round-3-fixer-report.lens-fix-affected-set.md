```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix for F22 and the renumber cleanup cover every member of their sets.

Unchecked findings: none (the review has one, F22).

no findings

- Waiting leases on a farm sent no Provision: every `update`-returns-true path records `Down` or `BuildDown`, except the failed report send, which card 3 names. A protocol mismatch is already refused by `newRelay`, and a failed Provision or toolchain send ends the connection.
- `lease` and `newRelay` callers: `socket.go` is the one production caller of `lease`. The calls in `relay_test.go` and `provision_frames_test.go` are unaffected by the new refusal as far as their call lines show.
- Frozen text rewritten by `insert-card`: the three card 1 references and the four overview sites are all back to their original wording.

Tool calls:
- One `grep` over `internal/farmlisten` for lease and provision callers and down-cause writers: my context held only some of the files.
