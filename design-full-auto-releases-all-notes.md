# Full autonomy: the orch releases every buildable note, not only triaged bugs

`full-auto-releases-all-notes` · Task · enhancement, docs · running · Code-Burler-Review

## Seen (2026-12-03, operator)

Under `beam.autonomy: full` the orch made tasks only from `[dobby triage]` bug notes, as `role-autonomy.md` allows, and left every other note and draft task waiting.
The operator had to order each release by hand ("Fiks alt i P1"), and said full autonomy then does not work:
the orch should do what the operator would order without being told.

## Idea

Under `full`, the orch promotes and releases every note it can build on its own, not only triaged bug notes:
enhancements, research notes and draft tasks alike, as darn bundles chained by `depends_on`,
leaving only a note that waits on something outside lym, such as another machine, a credential or an operator's own trial.
It reports each release afterwards, as it does for triage.
Change `role-autonomy.md`'s Full autonomy section and the role's "making any other task stays the operator's call" to match.
