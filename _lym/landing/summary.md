# Fix farm placement, sleep budget and fixer reports in gate test

Six faults made a gate call fail, or say too little, for a reason outside the code under test.

- A placement message names the step it is about, such as `guard tier0`, where it named `tier0` alone.
  A run whose packages hold no test of its tier has no command to run, so it asks for no peer.
- The sleep-seconds allowance is wider near small baselines: three times the square root of the baseline plus four.
  A package with a baseline of zero may read up to 6 seconds before it is measured again,
  so a few stray samples no longer fail it.
- The file length guard runs in the card and batch gates when the change touches a Go file.
  A production file past the cap fails the card that wrote it instead of the landing.
- A run whose lease a draining listener withdrew goes to another connected peer or waits for the new listener.
  Before, a drain of the only peer failed the call.
  A peer that refuses runs, as after a build mismatch, is passed over, and a line names it and the cause.
- A compiler panic on a farm machine counts as a crash of that host, so no fixer runs on it.
  The run is repeated on another peer while one is up, and the line on the crash names the machine and its toolchain.
- The report of a card gate names every file the cold fixer changed, committed or not, read from the worktree.
  It no longer depends on what the fixer's reply says.

Closes #549
Closes #548
Closes #542
Closes #540
Closes #539
Closes #538

## Design decisions

- No change brings back a fallback to the hub's machine for a call that is kept off it.
  Such a call's retry goes to a connected peer, and to the machine that failed only while no other is up.
  Any other call still repeats a failed farm attempt on the hub's machine.
- A toolchain crash that a second farm machine repeats counts as a failure of the code, since the code is what both share.
- An internal compiler error that names no panic is still a failure of the code.
- A draining peer stays a candidate once per run.
  A second withdrawn lease marks it as failed, so a call cannot wait on it forever.
- A draining listener already finishes each run whose files have all arrived.
  A run it cuts before that never started, so it is placed again and the listener itself is unchanged.
- The files a fixer changed are read before the gate formats them, so the formatter's own edits are not listed.
  For a fixer an earlier call left running, the line lists what changed since that fixer started,
  which can include edits by others.

## To check by hand

- The new and changed tests were compiled and vetted, not run.
- The file length guard's change is to its marker lines and has no test of its own.
  To check it, run a card gate on a change that takes a production Go file past the cap.
- The move to another peer is tested with scripted peers, not with two real farm machines.

## Merge danger

**Door:** two-way
**Blast radius:** gate
