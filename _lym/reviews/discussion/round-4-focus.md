---
round: 4
focus:
  - >-
    D3, the launcher `lym area exec` and the environment rules, with the D3 acceptance criterion:
    does any process in the area's Landlock domain (launcher, tmux server, session boot, watchdog)
    start with a variable of the host shell that the allow list does not name,
    where a pane could read it from `/proc/<pid>/environ`?
    Does the criterion measure that, and not only a pane's own environment?
  - >-
    D8's check of the connecting peer, D3's inside test on the cgroup scope name, the pidfd Constraint
    and the D8 acceptance criterion:
    can a sender that has exited, reaped or not, be taken for a host process,
    including one whose area scope was removed so its cgroup path carries ` (deleted)`,
    while another holder of the inherited socket writes the request?
    Is each pidfd and cgroup behaviour the answer rests on stated with its observed result or its pin?
  - >-
    D3's `lym area stop` bullet and D17's `PATTERN-child-processes` text:
    is there one stop order, are a run's processes ended through `internal/runproc` before any area scope is stopped,
    and does the waiting `lym reed attach` still end as the bullet says?
---
Each entry covers text that a fix to this round's findings is expected to change.
