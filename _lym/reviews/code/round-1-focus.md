---
round: 1
focus:
  - "accountGuardedLinks (claudeengine/accountregistry.go) names only entries the account holds as a link or lacks, and only those ~/.claude holds. Settle what the next tented start and the after-session repair do when a shared link was already replaced by a file or directory, or was planted where ~/.claude holds no entry, against the record's rule that lym refuses a start when a shared link does not point where it should."
  - "Trace every way a tented session can end against 'After each tented session ends, lym checks them again': each return path of Wait/finalize, KeepPane, the stop verb with and without a broker, interrupted stop, strand removal or reaping outside those, a dead or restarted waiter process, and relaunch, account switch or tenting restart that overwrites Tented and GuardedLinks in the record before any repair ran."
  - "Trace every tented start against 'Before each tented start lym checks each shared link': run start, relaunches, restart into tenter, revived strand and opened session (OpenLaunch). Check what each actually passes to the check and whether any path the branch names as left alone needs it."
  - "Is the report what the record asks: a line in the session's log and a creel mail to the orch naming session, link and what stood there? Follow logger and the runner's notifier to their real destinations on each path that repairs, including whether the notifier is set in the stop verb's process."
  - "Safety of repairGuardedLink and pathsBehindLinks: removal with RemoveAll while a session or another session on the same account may still be live, failure between removal and relink, exact-string matching of link paths and raw targets against how linkSharedEntries creates them, and whether probing the target instead of the link lets any writable or redirectable trusted path through."
  - "Do the tests cover the changed paths end to end: the real stop and finalize flows, the restart-into-tenter check, and the engine-named links reaching the run record, rather than hand-built RunState and Launch values alone?"
  - "The run.go comment-line removal and the joined declaration in wait.go were made to stay under the file-length ratchet: judge them against the loosened-checks dimension and the repository's own rules, and check the new and edited comments and doc.go text against what the code does."
---

Seed focus for round 1, drawn from the decision record and the committed diff (one commit, d41222ce2).
The entries are open questions; none states a verdict.
