```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 fixes agree with the sibling decisions, criteria and log entries they touch.

- LOW — `_lym/discussion/support-log.md` Q7: the rewritten answer still ends "(D9, changed in review round 1)", but this round changed D9's part 4 again, so the tag points to the wrong round. A reader looking for the latest change to this answer would go to round 1. Evidence: support-log.md:93, compared with the round-2 change at decision-record.md D9 lines 150–152.

Nothing else disagrees:
- D6 item 4, D9, the second D9 Review criterion, Scope's Out list and Open risks now all say the study stays `status: open`, and they name `git-lookups-in-process` and `batten-fabric-test-restructure` consistently.
- D7's command, how it reads the figures, its census-run allowance, the D7 criterion and the D2 `internal/battencli` criterion all name `--host local` and state the host.
- Support-log lines 44, 76 and 79 record earlier rounds, so their older wording is history and not out of date.

Tool calls:
- One grep of support-log.md and decision-record.md for `acted-on`, `no-carry`, `measured`, `package_costs`, `host` and `census`. I ran it because my context held only line 93 of support-log.md, not the rest of the log.

I created no throwaway repositories.
