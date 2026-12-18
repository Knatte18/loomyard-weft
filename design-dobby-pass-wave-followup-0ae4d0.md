# Process-free liveness reading of an llm driver strand between steps

`dobby-pass-wave-followup-0ae4d0` · Note · enhancement, dobby, batten

The dobby skips probe passes for an llm-driven running child only while a step holds the child's run lock. Between steps, a live llm driver still gets a three-process pass on every probe interval, because the only way to read strand liveness today goes through the multiplexer. Skipping those passes needs a record that the dobby can read without a process and that tells a live llm driver strand from a dead one, such as a heartbeat the driver writes. The arbiter's ruling on F2 in run dobby-pass-wave-followup-5af1cb accepted this gap and left the work out of the run.

The arbiter of run dobby-pass-wave-followup-5af1cb left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the narrowing. Only a child whose run lock is held inside an llm driver's step reads as driving, and between steps a live llm driver keeps its probe passes, as the change description already says. No fixer work is left.
