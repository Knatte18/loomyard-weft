```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

Unchecked sets: none.

**MEDIUM**: `waitingRecordWayForward` in `internal/boardcli/intakestart.go` promises something two of its three paths do not do.

- **Changed text:** "delete <path> and retry; every edit of a waiting issue is then refused once".
- **Holds for:** a retried vetted import. It finds no time in the record, so every edit is named.
- **Fails for:** a retried `intake start` or unvetted import. Both call `nameWaiting` on the now empty record, which gives each issue the time of the retry (`NameWaiting`, `internal/intakeagent/waitingrecord.go`).
- **Effect:** a later vetted import does not refuse an edit made before that retry, including one the operator never read. The same applies to a strand's next read, which records naming times through `recordVerdicts`.
- **Also affected:** a `named_waiting` start is the exception, since it now names none of those issues (the F2 change). The `start` run from the message's own advice carries no such list when the orch or the operator runs it by hand.
- **Possible fix:** say that the operator must read each waiting issue again after the deletion, instead of promising a refusal.

I found nothing else. The spec, the overview, `docs/security.md`, both package docs, the import help and `Use` line, the `issuerec` README and the orch role's pointer to the intake rules agree with the change.

Tool calls made:
1. `grep` for wording about the reading time and refusals across `internal`, `contracts`, `docs`, `pattern` and `plugins`, to find twins outside the files already in context.
2. `grep` for `vetted_comments`, "vetting is outdated" and `intake import` across contracts, stencils, docs and the autonomy code, to find other places that describe the import.
