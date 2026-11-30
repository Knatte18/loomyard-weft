---
round: 1
focus:
  - "Process-wide state in the newly parallel tests of internal/loomcli: follow each into its fixtures, helpers and the in-process production code it calls, and settle whether any reads or writes environment, working directory, package variables, cobra globals, registrations or output streams that another parallel test also touches."
  - "Cross-test isolation outside the process: settle whether process discovery, teardown, tmux server and socket keys, temp paths and shared built binaries in the newly parallel smoke tests can match or kill another test's processes."
  - "Timing under added load: look at the deadlines, polling intervals, sleeps and sampled windows in the newly parallel tests and their helpers, and settle whether each test still reliably checks what its name and doc comment state when many run at once."
  - "TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand: settle whether passing TMUX to one subprocess instead of t.Setenv leaves every step that depended on TMUX seeing it, so the test can still fail the way its name rules out."
  - "Comments and docs left behind: settle whether any comment in internal/loomcli or a repository document still states that one of these tests runs serially or sets process state, and whether the repository's constraints require anything of a test that gains t.Parallel."
  - "Scope against the board entry and its added decision: settle whether the diff answers the whole Idea (parallel marking, git spawns in serial tests, splitting only if a measurement moves the wall), and whether the change description reports the single-run figures the decision asks for."
  - "Claims in _lym/landing/summary.md and the commit messages: check the named files, test counts, stated reasons (serial tests remaining, why they stay serial, os/exec duplicate-key behaviour), the figures' consistency with each other, and the Merge danger door and blast radius against the diff."
---
