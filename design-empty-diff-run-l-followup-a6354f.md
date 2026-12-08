# Make a bench or study darn run's report land as a file

`empty-diff-run-l-followup-a6354f` · Note · enhancement, darn

Issue #406 expected a bench or study run's report to land as a file. The reported run used the docs profile, and that profile's darn row in internal/runprofile/template.yaml sets no report_dir. An empty report_dir asks for no report file (internal/darnengine/template.yaml), so the writer's report-file passage never reaches such a run.
Run empty-diff-run-loses-report accepted this gap. It mails the parent on an empty landing and points it at the committed description, but it does not make the report land as a file.
Decide how a study run gets a report_dir. One way is a study or bench profile; another is a docs-profile default, with mirrored defaults in internal/configsync/testdata.

The arbiter of run empty-diff-run-loses-report left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap. This run does not make a study run's report land as a file. The fixer corrects the change description's Design decisions bullet on darn.report_dir. The bullet must say that the docs profile sets no report_dir, so the existing passage does not reach the reported docs-profile case, and that landing a study run's report as a file is left to a follow-up.
