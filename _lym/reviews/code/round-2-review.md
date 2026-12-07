---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: docs/research/area-outside-needs-survey.md:110
    summary: The entry caps the study at 2 walks and the Shakedown calls entry says exactly 2, but a third walk ran inside the area until it was stopped by hand in darn-run; the report discloses it and keeps its records out of the tables, and the record's Rulings section accepts it (parent-9aa0d1, arbiter-r1-f22262), while no Added after Discussion entry settles it.
    fix: Leave the report and the code as they are. The parent has two choices, both outside the diff - keep the gap as accepted by its rulings parent-9aa0d1 and arbiter-r1-f22262, or rule what the study must do about the third walk. No change to the diff closes it.
prior:
  - id: F1
    status: resolved
    answer: The ssh command now passes -F /dev/null, IdentitiesOnly=yes, IdentityFile and UserKnownHostsFile under the pane's $HOME; ssh -G shows those as the only identity and user known-hosts files, and an strace of the same command with the area off opened nothing under the real home's .ssh nor /etc/ssh/ssh_config.
  - id: F2
    status: open
    answer: Held by the parent; the record's Rulings accept it, but no listed added entry settles it, so it is carried as F1.
  - id: F3
    status: resolved
    answer: The change description now names the farm test's lease release and its reason; the reason is borne out by verify-1.log, the passing verify-2.log and earlier gate run logs that show the same subtest failing.
  - id: F4
    status: resolved
    answer: The row's Step cell names beam-start-before-login and pane-shell, which match both walks' denials.tsv (2 and 1).
  - id: F5
    status: resolved
    answer: The report now says the creel daemon's share was counted from the raw trace and that the committed tables cannot give it; the totals match outside-needs.tsv.
  - id: F6
    status: resolved
    answer: The trace table carries 21 and 16 split lines, as summary.tsv does, and the fifth limit's account matches the raw traces - 18 waitid, 2 ??? and 1 execve in walk 1, 15 waitid and 1 execve in walk 2.
---

### [MEDIUM] A third, partial walk ran past the cap of two

**Location:** `docs/research/area-outside-needs-survey.md:110`
**Issue:** Carried from round 1's F2, held by the parent.
The decision record's `## Rulings` section holds two rulings that accept the disclosed third walk as it stands,
but the format resolves a held finding only by quoting a listed `Added after Discussion` entry, and none was added.
The rubric says a finding a ruling settles is not raised again; the format's rule for held findings says it stays open until an added entry settles it.
The two conflict here, so the finding is carried with its class and severity, and its fix asks for no change to the diff.

## Focus checks

- **The ssh command and the agent-socket comment.**
  With the area off, `ssh -G` with the walk's options lists only the rig home's `id_ed25519` as identity file and only the rig home's `known_hosts` as user known-hosts file;
  the global known-hosts files are under `/etc/ssh`.
  An `strace` of the same command against a refused local port opened nothing under the real home's `.ssh` and not `/etc/ssh/ssh_config`.
  With the area on, the same options name only `$HOME` files, which the pane's shell expands to the rig home, so ssh asks for nothing under the password database's home.
  The comments at `internal/areacli/survey_linux_test.go:241` and `:682` and the report's rig bullet at `docs/research/area-outside-needs-survey.md:87` describe the command as it now runs.
  One leftover, below the incremental bar for a new finding: `newSurveyWalk` still writes `$HOME/.ssh/config` (line 210), which no command reads any longer.
- **The report against the committed tables.**
  Every denial row's step cells and counts match both walks' `denials.tsv`, the `/dev/tty` sums (19, 18) and the go telemetry sums (15, 5) included;
  walk 2's telemetry rows sit under `slack`, which the first limit explains.
  The cgroup totals (3,278,380 and 2,703,667), the claude-accounts writes (822, 650), the hubs lock opens (191, 155), `.gitconfig` (885, 799), `machine.json` (1831, 1456), `~/.claude` lookups (6216, 4932),
  tmux connects (3352, 2702), successful creel connects (475, 378), supervisor connects (21), nscd connects (30, 26) and the placement's `journalctl` and `qdbus6` counts match the tables.
  The trace table matches both walks' `summary.tsv`.
- **The change description against commit f4973b1a7.**
  `FarmLease.Run` documents that a run ending with a result leaves the lease held, and `close` is a `sync.OnceValue`, so the added `Release` after any end is safe.
  `verify-1.log` shows `CancelsAStalledClientAndCarriesAPass` timing out, `verify-2.log` shows `TestFarmFlowsOnOneLiveFarm` passing after the fix,
  and gate run logs under the hub's gate runs directory from 2026-12-06 and 2026-12-07 show the same subtest failing, which bears out "earlier runs show it too".
