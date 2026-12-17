# Count direct process starts and timer waits in tests

`gate-package-rat-followup-6a6f0c` · Note · enhancement, testkit, gate

The board entry asks every test to count the processes it starts and its waits on a deadline or poll through internal/testkit. The ratchet as landed leaves out two things. A process a test starts with exec.Command outside git and tmux goes uncounted, about 277 lines in test files across more than 20 packages, most in cmd/lym, internal/reedcli and internal/proc. A timer wait inside a select or a channel receive goes uncounted too. The work is a counted process start in internal/testkit that those tests switch to, a counted wait helper for polls, and moving the existing polls onto it. A process that production code starts stays out of reach of a test kit either way.

The arbiter of run gate-package-ratchet left this work outside the run when it ruled finding F11 of round 1 at Code-Bouncer: Accept the gap for this run. The cost counts cover git processes, the kits' own processes, tmux servers and time.Sleep, and CPU time is the measure of processes a test starts directly and of timer waits in a select or channel receive. The costkit package doc already states this gap.
