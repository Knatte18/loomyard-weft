# Decision for python-gate-plans: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.

`python-gate-plan-ruling-cf51e3` · Note · enhancement

The arbiter of run python-gate-plans ruled finding F5 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.

Follow-up, which the run does not wait on: A later task records, with a real pytest run, a JUnit file of a failed parametrized method of a Test class under an inner rootdir and a same-named test of another module. It adds the files under internal/gatecli/testdata/junit with their lines in sources.txt, plus rows of the call test that read them. This needs shuttle.deny_python set to false for the hub. The existing sources.txt lines also say the four current recordings were rebuilt without a pytest run, so that task should re-record them too.
