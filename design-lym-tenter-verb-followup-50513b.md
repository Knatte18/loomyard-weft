# Open LYM_LOG_FILE lazily in the logger

`lym-tenter-verb-followup-50513b` · Note · enhancement, logger

tenter's cli package doc asks a host to keep its package initialisers out of the tenter subtree, whose role processes run before the restriction. lym's internal/logger init opens and creates LYM_LOG_FILE when it is set, in every process of `lym tenter`, and prints a `logger:` line on stderr when the open fails. The lym-tenter-verb run accepted and documented this gap; opening the file on the first record written instead would leave a process that logs nothing, such as the tenter subtree, with no file opened. Every reader of the logger's output writer that expects the file open from init has to be checked.

The arbiter of run lym-tenter-verb left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Option (a), accept the gap: the fixer adds one line to the `Mounted tenter command` section of pattern/PATTERN-cli-cobra.md stating that lym's package initialisers still run in the subtree's processes, the hidden role processes included, among them the logger opening and creating LYM_LOG_FILE when it is set; internal/logger is not changed in this run.
