```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that each refusal, next step, row or test the fix added can be carried out from the state it names and makes progress.

No findings.

What I checked:
- **D3 start refusal for host lym processes** ("`lym area stop`, then `lym area start`"): the stop finds processes the same way the start does and ends them through `runproc.EndProcess`. `endProcess` signals only the one pid, never its process group (`internal/runproc/end.go:250-272`). So after a stop, the start's check finds nothing, and the way forward makes progress.
- **Reordered stop** (scopes stopped first, `kill-server` last): when the stop runs from a host pane, it now reaches the scope stop before `kill-server` ends its own shell.
- **D2 refusal of a `write` row on or above another hub's root**: the operator can clear it by dropping the row. A derived grant could only hit this rule if one hub's root sat inside another's, which no hub in the machine record does.
- **New D3 criteria at lines 633 and 637**: both can be reached in `tier2`, by renaming over the installed `lym` path and by exporting the variables before `lym area start`.

Outside my lens, for the fix-claims or fix-consistency lens: `lym area stop` now ends the operator's waiting host `lym reed attach` before it stops the attach scope. For a short time the host shell gets the terminal back while that scope's client still holds it, against D6's "no process of the scope holds the terminal when a host process gets it back".

Tool calls:
1. Read the end of `endProcess` in `internal/runproc/end.go`, plus the hub paths in the machine record, to see whether `EndProcess` signals a group and whether any hub root nests in another. My context had only the `EndProcess` signature, not the machine record.
2. Read the rest of `endProcess` and `runUnits` in `internal/runproc/end.go`, because the first read's line offset cut off the body.
