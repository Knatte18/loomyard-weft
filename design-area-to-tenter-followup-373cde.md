# Restore area integration tests once lym calls tenter

`area-to-tenter-followup-373cde` · Note · enhancement, reed, slack

Removing TestArea from internal/areacli left the kept area parts with no integration test: the lym area
deploy flow and its deploy record, the Slack relay running as the supervisor's child, the cap-memory and
kill-scope refusals, host exits that take no command, and the attach scope. Those tests need a started
area, and every area start refuses until lym calls tenter. When the task that makes lym call tenter lets an
area start again, add integration tests of these flows back (the deleted TestArea at this task's base
revision, with its newDeploySource and hostDeploy helpers, is the starting point), or earlier, a host-side
test of lym area deploy in TestAreaCLI if deploy runs over a hub whose area never started.

The arbiter of run area-to-tenter left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Accept the gap: TestArea's removal stands, since the board entry removes the tests that need a Landlock domain and makes every area start refuse until lym calls tenter, so no started area can host these tests in this task; no fixer work.
