---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/areacli/survey_linux_test.go:683
    summary: "The git-network step's ssh -T git@github.com reads keys and known_hosts from the home the password database names, so with the area off it authenticates to GitHub with the real user's own key, and the comment at line 241 that ssh signs with no key of the real user is false."
    fix: "In gitNetwork (internal/areacli/survey_linux_test.go:683) add to the ssh command the options -o IdentitiesOnly=yes -o IdentityFile=$HOME/.ssh/id_ed25519 -o UserKnownHostsFile=$HOME/.ssh/known_hosts, so ssh in the pane uses only the rig home's files (the pane's $HOME is the rig home; the rig writes known_hosts there in newSurveyWalk and no key, so ssh offers no key of the real user). Then rewrite the comment above the agent socket at line 241 so it states that the rig's own agent socket and these options keep the real user's keys out, in the walk and in the shakedown alike. Leave the committed tables and the report as they are: they record what the walks did."
  - id: F2
    severity: MEDIUM
    class: decision
    location: docs/research/area-outside-needs-survey.md:91
    summary: "The entry caps the study at 2 walks with no other runs, and the added Shakedown calls entry says exactly 2 walks, but a third walk ran inside the area, past the claude-login step that starts the real claude, until it was stopped by hand in darn-run; the report discloses it and keeps its records out of the tables."
    fix: "Leave the report and the code as they are and defer this finding to the run's parent, who either accepts the disclosed third, partial walk as it stands or rules what the study must do about it. No change to the diff closes it."
  - id: F3
    severity: LOW
    class: scope
    location: _lym/landing/summary.md:6
    summary: "Commit f4973b1a7 changes internal/gatecli/farmrun_integration_linux_test.go, a test outside the study that the entry does not name, and the change description lists every other part of the diff but not this one."
    fix: "The change itself is sound (FarmLease.Run leaves the lease held after a result, so startLeaseRun now releases it, and no assertion is loosened). Add one bullet to _lym/landing/summary.md under the design decisions, naming the farm test's lease release and the reason it is on this branch, such as the gate run it unblocked. That reason is unverified: no commit message or file of the range states it, so the fixer takes it from the run's gate log or, if none names it, moves the commit out of this branch."
  - id: F4
    severity: LOW
    class: consistency
    location: docs/research/area-outside-needs-survey.md:171
    summary: "The ~/.bashrc denial row names its step as pane-shell and each interactive bash, but both walks' denials.tsv hold 2 of its 3 denials under beam-start-before-login and 1 under pane-shell."
    fix: "In the Step cell of that row write `beam-start-before-login` and `pane-shell`, the steps denials.tsv files the 3 denials under in each walk (2 and 1), in place of `pane-shell`, and each interactive bash."
  - id: F5
    severity: LOW
    class: consistency
    location: docs/research/area-outside-needs-survey.md:271
    summary: "The report says lym creel daemon alone made 1.86 and 1.48 million of the cgroup reads, but the committed outside-needs.tsv names every such reader only as lym, and the report does not say how the daemon's share was counted."
    fix: "After that sentence, state how the creel daemon's share was counted from the raw trace (which files or which process lineage were summed), and that the committed tables cannot split it; or drop the per-daemon figures and keep the totals, which outside-needs.tsv bears out (3,278,380 and 2,703,667 opens of /proc/<n>/cgroup)."
  - id: F6
    severity: LOW
    class: design
    location: docs/research/area-outside-needs-survey.md:121
    summary: "The table builder drops both halves of a call strace split into unfinished and resumed lines (parse.go returns lineUnfinished), so a split clone or vfork leaves its child with no parent and no domain and a split denied call leaves no row; summary.tsv counts 21 and 16 such lines, but the report's table shows only the unparsable lines."
    fix: "In the report's trace table add a row `Lines split by strace and skipped | 21 | 16`, from each walk's summary.tsv, and add a fifth bullet to the limits below it saying that such a call adds no row and, for a fork, leaves its child counted outside the area with no name; change `Four limits` to `Five limits`."
---

### [MEDIUM] The survey's ssh step authenticates as the real user with the area off

**Location:** `internal/areacli/survey_linux_test.go:683`

**Issue:** OpenSSH takes `~/.ssh` from the password database, not from `$HOME`, as the report itself notes.
The rig's agent socket is a bare listener, but ssh does not need it: with no Landlock, it reads `$REALHOME/.ssh/id_ed25519` and signs with it.
Every shakedown run's `git-network.txt` under `.scratch/area-survey/` ends `Hi Knatte18! You've successfully authenticated`, so all eight shakedown runs logged in to GitHub as the operator.
Inside the area only the Landlock denial stopped it.
The comment at line 241 says the reverse, and the focus asks that nothing reach a real remote with the user's own identity.
The access was read-only, so this is MEDIUM, not BLOCKING.

### [MEDIUM] A third walk ran inside the area against the two-walk cap

**Location:** `docs/research/area-outside-needs-survey.md:91`

**Issue:** The entry says "Run the whole walk 2 times, 2 walks in all; no other runs", and the added Shakedown calls entry says "exactly 2 walks".
The test runner restarted the call when a builder file changed, and that began a third walk, which ran through `claude-login` and started the real `claude` a third time.
The report is honest about it and excludes its records.
The breach is in how the run went, not in the diff, so only the parent can settle it.

### [LOW] The farm test change is outside the entry and missing from the change description

**Location:** `_lym/landing/summary.md:6`

**Issue:** The entry allows only the study's own test files and report.
`startLeaseRun` now calls `lease.Release()` after `lease.Run`.
This is correct per `FarmLease.Run`'s contract that a run ending with a result leaves the lease held, and it only sets `err` when the run gave none, so no check is loosened.
But neither the commit message nor the change description says why a gatecli test fix rides on this branch.

### [LOW] The bashrc denial row names the wrong step for most of its count

**Location:** `docs/research/area-outside-needs-survey.md:171`

**Issue:** The focus asks whether every denial in the tables appears in the report under its step.
In both walks `denials.tsv` has `beam-start-before-login … $HOME/.bashrc … 2` and `pane-shell … $HOME/.bashrc … 1`.
The row's count, 3 and 3, is right, but its step column hides that the first denials come at beam start, when the prime's panes first start a shell.
Every other denial row matches the tables: the launcher log 1/1, `/dev/tty` 19/18, `machine.lock` 5/5, `~/.local/state/claude` 1/1, the ssh files 3/2/1, Go telemetry 15/5, `.bash_history` 3/not reached, and `/proc/<n>/cwd` 268/272.

### [LOW] The creel daemon's share of the cgroup reads has no source in the committed data

**Location:** `docs/research/area-outside-needs-survey.md:271`

**Issue:** The totals agree with the tables: 3,278,380 and 2,703,667 opens, all by `lym`, which is 80 and 82 percent of the lines read.
The 1.86 and 1.48 million figures for `lym creel daemon` cannot come from `outside-needs.tsv`, whose process column names only the executable.
The report gives no way to reproduce them.

### [LOW] Split strace lines are dropped silently from the report's account

**Location:** `docs/research/area-outside-needs-survey.md:121`

**Issue:** `parseLine` returns `lineUnfinished` for any line holding `<unfinished ...>` or `resumed>`, and neither pass rejoins the halves.
A split `clone` or `vfork` therefore makes no fork event, and `replayLineage` turns the child into a root at depth 0.
That is the same misattribution the padding fix removed.
The counts are small, 21 and 16, and walk 1's outside execs all match supervisor work.
But the report states the unparsable count alone and names no limit for these lines.

## Verdicts on the focus directives

- The report against the tables: every denial row appears, and the counts I checked agree with the tables.
  These are the denials above, `.gitconfig` 885/799, `machine.json` 1831/1456, the hubs locks 191/155, the claude-accounts writes 822/650, `~/.claude*` lookups 6216/4932, tmux connects 3352/2702, creel connects 475/378 (the `ok` rows), supervisor connects 21, nscd 30/26, and `journalctl` and `qdbus6` 20/80 and 26/104.
  F4, F5 and F6 are the departures.
- The report against the amended entry: every row carries grant, supervisor, stop needing or keep.
  Nine design questions are named.
  The not-observed steps and their cause (fresh rig user, `machine.lock` denial, prime not claimed) are stated.
  The host-side `lym beam start` and stop setup for a driver-profile trial is proposed.
  Not a defect.
- The parser and table builder: the lineage replay, the padded-result fix, the descriptor-path scan, relative path resolution and the domain-by-depth rule read correctly.
  The fixture test covers them end to end.
  No `<cwd>` rows and no `EXDEV` results appear in either walk's tables.
  The one gap found is F6.
- Private data: the committed tables name the real home only as `$REALHOME`, and the hub key and the machine name.
  They hold no token, no account identifier and no e-mail.
  The two `.oauth_token` rows are failed lookups under `/home/claude`.
  Not a defect.
  The GitHub user name appears only in `.scratch`, which is not committed.
- The walk test's isolation: both tests are `tiergate.Require(t, 3)`, which no gate runs.
  The real `claude` gets an empty `{}` credential and is interrupted at its first screen.
  The Slack relay goes through the refusing proxy with made-up tokens.
  `end` stops the area, kills the hub's tmux server and every process under the rig and the hub, and waits for strace.
  The exception is F1.
- The walk test against the report: each step does what the Method table says.
  The untraced fallbacks for a failed traced start (`startArea`) and attach (`attach`) are there as the report and commit `cc824bc1b` describe.
  Neither fired in the committed walks.
- Scope: Go code under `docs/research` follows the established pattern of the study probes beside it (`landlock-trials/*/main.go`, `area-access-probes/*/main.go` and others), so the table builder is no scope breach.
  The farm test change is F3.

## Rejected

- Naming the tasks `area-shell-bashrc` and `area-claude-login-print` in the report: the entry itself names them as waiting on this study, and other reports under `docs/research` name tasks the same way.
- The `by:` field naming the darn writer: it follows the preamble convention every recent report uses.
- The farm listener binding `0.0.0.0` in the walk: it is the walk's measured setting, and the report records it as a TCP port on every interface.
