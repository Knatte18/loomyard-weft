# Decision for python-gate-plans: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.

`python-gate-plan-ruling-eeb86c` · Note · enhancement

The arbiter of run python-gate-plans ruled finding F2 of round 2 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.

Follow-up, which the run does not wait on: A later task, with shuttle.deny_python set to false for the hub, records with a real pytest run a JUnit file of a failed parametrized method of a Test class under an inner rootdir and of a same-named test in another module. It adds them under internal/gatecli/testdata/junit with their lines in sources.txt, and adds rows to TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase that read them.
