---
round: 3
focus:
  - "D2 bootstrap: does the whole target the operator pastes into a Windows shortcut fit the Target field's limit, with the limit pinned to a source and the length measured, and does any restructured form keep the token unexposed and every fetched byte verified before it runs as root?"
  - "D11, D9 and D19 isolation: can a run reach Windows or write to disk through filesystem unix sockets or mounted paths (/run/WSL, /mnt/wslg, /tmp/.X11-unix, /tmp, /var/tmp, /dev/shm) despite its network namespace, and do the Goal, D11's Bound and the PATTERN-gate-farm text 'a run stays in RAM' hold?"
  - "D11 and D9 namespaces: is the mount namespace private before the runner or the namespace probe mounts /proc, given that Go remounts / private only for Unshareflags, and which root-only steps does no planned test or pin exercise?"
  - "D8 toolchain: does the GOROOT as sent build on the farm when src, lib, api, misc and test are relative symlinks into ../../share/go-1.26/, as in Ubuntu's /usr/lib/go-1.26?"
  - "D10 and D7 RAM root: what does a server start after a re-exec or a kill do with the tmpfs already mounted at the RAM root, and are its contents swept or reused without a second mount?"
  - "D15 local queue estimate: do PriorityOther waiters and slot holders expose what the chooser reads, given that queueTicket in internal/gateslot/priority.go gives PriorityOther no ticket and Holder in internal/gateslot/pool.go carries no gate key?"
  - "D12 attempt split: which caller-side readers (emptyTierFailure, noTestNotice, the record's RunDir in internal/gatecli/tierrun.go) see farm dirs, and do the guard settings the attempt reads (gate.busy_quit_sec, gate.memory_quit_mb, sample period, watchdog and memory guard switches) reach the runner?"
  - "D11 logging: does every spawn line the runner writes, the prebuild's go build line with its -C and -o arguments (internal/gatecli/prebuild.go) included, keep tree paths out of the logs?"
---
