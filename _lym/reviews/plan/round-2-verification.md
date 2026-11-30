---
round: 2
entries:
  - key: kill-path-misses-command-process-groups
    status: closed
    finding: F22
    reason: "No fix commit exists, read from the uncommitted _lym diff: card 7 kills group and env entry however the runner ended, sets WaitDelay and adds the SIGKILL row; card 6 gives the prebuild env runEnvKey and marks fd 3 close-on-exec"
  - key: run-ending-before-runner-start-unstated
    status: closed
    finding: F23
    reason: "Uncommitted _lym diff: card 7 ends spool wait and unpack and frees directory and slots, with a never-ending-tree row; card 8 cancels on a failed tree; card 12 releases the lease on every fallback; card 9 restates the drain bound"
  - key: farm-without-go-records-red-tier
    status: closed
    finding: F24
    reason: "Uncommitted _lym diff: card 6 looks go up on the runner's PATH before any prebuild or command, refuses the run, rewrites the farm-without-Go claim and adds the no-prebuild row"
  - key: test-farm-server-never-gets-ram-root
    status: closed
    finding: F25
    reason: "Uncommitted _lym diff: card 5 moves lymbin#StartFarm to Edit with AmbientCaps CAP_SYS_ADMIN and reads the mount from /proc/self/mountinfo, keeping statfs for freeMB only"
  - key: refused-remount-row-sweeps-own-setup
    status: closed
    finding: F26
    reason: "Uncommitted _lym diff: card 5 writes the 2 MB file under FarmGoCacheDirName, waits for each new server's $! in the pid file, and Run writes the pid file after openRAMRoot and sweep"
  - key: socket-test-timing-closes-farm-connection
    status: closed
    finding: F27
    reason: "Uncommitted _lym diff: card 9 adds Options.DrainAfter for the drain loop alone, TestSocket keeps DefaultTiming and makes its socket directory with lymtemp.MkdirTemp"
  - key: runner-grace-rows-assert-real-time-bound
    status: closed
    finding: F28
    reason: "Uncommitted _lym diff: card 7's cancel row uses a one-minute grace under a 30 s deadline, the dialer.serve row uses a one-minute deadline with the first unpack held, and the unpack seam is a dialer field"
  - key: memory-capped-tiers-excluded-against-d16
    status: open
    reason: "Maps to F29, which is not among the findings the fixer reported fixed; the fixer report records it as settled by a parent ruling"
  - key: build-identity-criterion-untested
    status: closed
    finding: F30
    reason: "Uncommitted _lym diff: card 12's TestFarmRunMatchesLocal runs a farm-prebuilt binary printing buildvcs.Running() and checks HEAD and dirty state; card 3 drops the no-test sentence and keeps the package standard-library only"
---
