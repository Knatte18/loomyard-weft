# Choose a WSL farm's thread count in its window and see the live share

A WSL farm machine now has one thread count: how many of the machine's threads the farm may use.
The operator changes it in the farm window at any time, with `a`, `t`, `h` or `q` for all, three quarters, half or a quarter of the threads,
or by typing another count and pressing Enter.
`lym peer gaming --threads <count>` sets the same count.
The count is stored in the peer record, so it is in force again each time the farm starts.
A machine where none was chosen gives the farm every thread, as before.

Before, the only limit was gaming mode's, which held only while a listed program ran.
The operator had no way to hold the farm back by hand, nor to see how the CPUs were shared.

**Which CPUs a count means.**
Windows reports each CPU with its core and last-level cache.
The farm takes whole cores, one cache group after another, from the highest CPU number down.
With 32 threads and two caches of 16, 24 means CPUs 8-31, 16 means 16-31 and 8 means 24-31.
`--cpu-order` sets another order.

**Gaming mode** keeps its program list, its CPUs and its slots, and stored settings keep their meaning.
It only ever lowers the count.

**The window** shows, below the runs:

- the remembered count, and whether gaming mode has lowered it and for which program;
- the CPUs read back from Windows, those left to everything else, and the number of threads read back from Linux;
- a plain line when these differ from what the farm is to have, or the cause when they cannot be read;
- about how many threads the farm uses, and the run slots in use out of those offered;
- the keys, with the remembered count marked.

## Design decisions

- The choice of CPUs is made in Go from the host's report, so it is tested without Windows. The Windows script only reads, sets and reports.
- The Windows script learns of a choice through a process it keeps in the distribution, `lym farm gaming-follow`, which writes a line when the record changes.
  This avoids starting `wsl.exe` every few seconds while the operator plays.
  Should that process fail, a choice takes effect at the script's next report, within a minute.
- A count that would split a core is stored without that core, and the window and the verb say so.
- A count chosen while a listed program runs suspends all of gaming mode until that program ends, its slot limit included.
- A gaming limit that names more CPUs than the count changes nothing. One that names as many or fewer is used as the operator wrote it.
- The window takes no keys in a process whose environment names a strand, and the verb refuses one as before.
- The Windows script's revision rises to 9, so `lym peer start` asks for one new run of it.
  An earlier script keeps gaming mode as before; until the new one has run, the window says that the share cannot be read, and its keys do nothing.

New tests, for areas no test of their packages covered:

- `TestTheFarmWindowsKeysChooseTheCountAndItsLinesShowTheShareReadBack`, in the new file `lymnet/farmserve/watchshare_test.go`:
  the keys, the window's lines and the follower.
- `TestAThreadCountMeansWholeCoresOfOneCacheAfterAnother` in `lymnet/peerengine`: which CPUs a count means.

## To check by hand on a Windows farm machine

Nothing of the Windows script, nor the window's key input in a real console, has been run.

1. Run the Windows script that `lym peer start` names, and see that the farm window opens and names the machine's CPUs within a minute.
2. Press `t`, `h`, `q` and `a`, and type a count. The Windows and Linux lines should follow within a few seconds, also while a run is going.
   `systemctl show user-$(id -u lymfarm).slice -p EffectiveCPUs` in the distribution should show the same number of threads.
3. Turn the farm off and on, and restart Windows: the count should be in force again.
4. Start and end a listed program: the farm should go down and back up.
   Choose a count while it runs: that count should hold until the program ends.
5. Press Ctrl-C in the window: the view should be drawn anew and still take keys.
6. Close the farm window, wait a minute, and check that no `wsl.exe` running `farm gaming-follow` is left on Windows
   and no such process in the distribution.
7. Look for new errors in `%ProgramData%\lymfarm\farm.log`.

## Merge danger

**Door:** one-way
**Blast radius:** farm

The door is one-way since the new Windows script stays on the host after a revert.
An earlier `lym` refuses its reports, so gaming mode then stops until the earlier script is run again.
