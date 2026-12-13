---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:182
    summary: "D10 refuses the lym fabric merge verbs inside a tent, but a merge task's darn writer is told to run merge-in, merge-stage and merge --continue in its tented worktree, and D4 (git merge refused), D6 (commit refused mid-merge) and D7 (one-parent commit) close every other way, so every merge task lym beam merge-parent files stops under tenting with the record silent."
    fix: "In D10, decide how a tented merge task merges and write it as a Decision with its bound. Either route merge-in, merge-stage, merge --continue and merge --abort to the host (a broker git operation or a gated kind run in the caller's worktree, placed as D6 places a caller), or state that merge tasks run untented and name what starts them so. Add an acceptance criterion for the chosen path. Evidence: internal/beamcli/mergeparent.go:154-155, the Merge section of internal/fabriccli/doc.go."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:183
    summary: "D10's premise that no in-tent lym verb but lym fabric writes the code store is false and unevidenced. Tented webster Master runs lym webster reset --to report-head, which reaches fabricengine's ResetPairCode, moving the remote task branch and then resetHardTo on the code store in-process; after D8 it fails midway, and D10 neither refuses nor routes it."
    fix: "In D10, name lym webster reset (at least --to report-head) and decide its in-tent path: route it to the host through the broker, or refuse it at the tent mark before the remote move with the way forward. Replace the claim's list with the search that backs it (the gitrepo and fabricengine write entry points whose callers can run in a tent), recorded in the support log's Interview as evidence. Evidence: internal/webstercli/doc.go Reset section, internal/webstercli/reset.go:150, internal/fabricengine/destroy.go ResetPairCode, contracts/stencils/webster/webster-template-master.md:197."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:86
    summary: "D4 runs pre-commit and commit-msg in the tent as git would, and git 2.53.0 gives both hooks GIT_DIR and GIT_INDEX_FILE, so a re-staging hook's git add is refused by D4's own location-variable rule, breaking the entry's demand that pre-commit hooks keep working; the hook environment and how a hook's index edits reach the host commit are unstated."
    fix: "In D4, state the environment the shim gives each hook and pin it with the observed result: on git 2.53.0 in a linked worktree, pre-commit and commit-msg ran with GIT_DIR=<common>/worktrees/<name> and GIT_INDEX_FILE=<common>/worktrees/<name>/index. Then either set no location variables for the hooks, or let a forwarded add whose variables name the caller's own admin dir and index pass the refusal. State that the host commit writes its tree from the index after the hooks ran. Add a row to the tier-2 criterion: a pre-commit hook that runs git add lands its staged change in the commit."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:127
    summary: "D6's embedded-repository refusal covers only a stage checked at fact time: the tent can create sub/.git after the check, plant a gitlink in the index it writes, or use commit -a (which D6 does not name), and an outer git add -u, commit -a or status over a tracked gitlink was observed to run the nested repository's own tent-written filter.evil.clean, which the host would run unconfined."
    fix: "In D6 and D7, close the host's entry into nested repositories for every operation that stages (stage and commit with the all switch): run the host git add with submodule entry disabled where git allows it, refuse when the index or worktree holds any gitlink or nested .git at the time of the host command (re-checked after the add, failing closed), or drop the all switch from D4's forwarded commit. Record the observed git behavior: the interactions lens's probe on git 2.53.0 saw the nested clean filter run on outer add -u, commit -a and status over a tracked gitlink, while the bound-breaker lens's probe saw no run for an untracked nested repository under add -A; state which forms enter and pin it with a test. Add the case to the host-execution criterion."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:104
    summary: "The stage operation's directory is caller text acting on the host filesystem: with wt1/lnk a symlink to ../wt2, git -C wt1/lnk add -- new staged into wt2's index on git 2.53.0, and D6 checks only that the directory lies inside the caller's worktree, not its resolved path at the time of the host command."
    fix: "In D5, drop the directory from the stage request and have the shim turn its effective directory into pathspecs relative to the worktree root, so the host runs git add from the worktree root it read from the identity record; or keep the directory and have D6 resolve it on the host at run time and refuse a symlinked component. Add the directory to D5's bound on caller text, and a Decide or host-execution row for a symlinked directory."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:148
    summary: "commit -a is not carried end to end: D5's commit has an all switch but D7's commit steps only write a tree from the index, with no stage of tracked changes; and the shim's in-tent hooks for -a see the index before the -a stage, while git runs them on a temporary index that already holds those changes."
    fix: "In D7, add the host step for the all switch: git add -u in the worktree root before the tree is written, under the same rules as a stage. In D4, order a forwarded commit -a as brokered stage, then hooks, then commit, or refuse -a with the add-then-commit way forward. Cover the choice in the shim-reading or host-execution criterion."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:85
    summary: "D4 does not say which message file the shim gives commit-msg or that it sends the text the hook left, so a hook that rewrites the message (git hands it <admin dir>/COMMIT_EDITMSG) is lost; prepare-commit-msg, which can abort a commit, is counted among the non-gating hooks."
    fix: "In D4, state that the shim writes the message to a file in the caller's admin dir, runs prepare-commit-msg and commit-msg on it in the tent, and forwards the file's text as left after the hooks; move prepare-commit-msg into the hooks that run, and keep post-commit and the others in the bound."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:130
    summary: "D7's compare-and-swap guards only the own branch's ref, not the floor, so the background pusher can push the tip and advance the origin tracking ref between Decide and the host reset, and the reset still rewinds below a commit now pushed, against D6's rule and the new PATTERN-tent-git-writes text."
    fix: "In D7, re-read the floor on the host under the lock the pusher takes for that branch (or under the remote-refs lock) and check the target against it immediately before the swap, refusing if it no longer contains the floor; state the lock and add the interleaving to the host-execution criterion."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:55
    summary: "D2's shared resolver skips the shim directory, but the record never says how it recognises it; the directory is keyed by the starting binary, so an agent-built lym (go build -o ./lym, go run) in the same session finds the session's shim first and its -c git calls are refused."
    fix: "In D2, state the rule the resolver uses: skip every directory under lymdirs' shim root (or any PATH entry holding a git that is a shim script), not only the one keyed by its own binary; add that case to the gitexec resolver criterion."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:150
    summary: "The host's unconfined git add and reset --hard checkout run in a tree the tent writes concurrently, and D7 states no bound for a directory swapped for a symlink between git's leading-path check and its use, which could let the host read a file outside the worktree into a blob or write outside it."
    fix: "In D7, state the bound the host execution holds against symlink swaps in the worktree (for example, the stage reads only paths git already holds as regular files at the root, or the operation runs with the tent's session paused), or state the residual risk explicitly in D7's Bound with why it is accepted."
  - id: F11
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:233
    summary: "The latency figure is to be measured in a tented task worktree of the run's own hub, but this hub runs untented (no shuttle tenting key in _bolt/_lym/config, no _bolt/_tenter), turning tenting on is a hub-wide config write and approving the policy is the operator's, so the run cannot make the measurement; and nothing shows the pass-through git rev-parse HEAD reached the shim."
    fix: "Rewrite the figure criterion to a case the run can measure: the shim on PATH in a task worktree without a tent for the pass-through, and the tier-2 end-to-end harness's tented strand for the brokered commit; and name the evidence that each pass-through run reached the shim (a shim log line or counter per invocation, compared with the run count). If the figure must come from a tented hub, raise it to the parent as a decision naming shuttle.tenting on and a re-approved _tenter/ for the operator to apply."
  - id: F12
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:66
    summary: "Facts D3 and D6 rest on are asserted, not researched: which LYM_* variable hands the session its code store (none exists in internal/agentname today) and from which lym record the broker reads a task, beam or prime worktree's own branch (the identity record holds only the worktree path)."
    fix: "In D3, name the variable (new or existing) and who sets it; in D6, name the record and field the own branch is read from for each worktree kind, with the file that holds it today, or mark it new and say who writes it."
  - id: F13
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:128
    summary: "D6 does not say whether reset --hard with no commit, the commonest reset in the transcripts, is ref-moving; read as ref-moving, it is refused on a detached HEAD left by the pass-through checkout --detach, so the agent cannot discard worktree changes."
    fix: "In D6, define a ref-moving reset as one whose target differs from the own branch's tip, and state that a reset to HEAD on a detached HEAD updates only the index and worktree on the host; add a Decide row for it."
  - id: F14
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:78
    summary: "D4 forwards the path form reset [<commit>] -- <paths>, which writes only the index in the tent-writable admin dir (observed exit 0 with objects, refs and logs read-only), so brokering it adds a host round trip and caller pathspecs for nothing."
    fix: "In D4, move the path form of reset to the pass-through forms and drop the paths field from D5's reset operation and the path-form rows from the criteria."
  - id: F15
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:81
    summary: "D4 refuses GIT_DIR and GIT_WORK_TREE but not the --git-dir and --work-tree global options on a forwarded subcommand, so routing by -C alone forwards a request whose options named another repository; and D3's alias expansion of a non-builtin needs a config read, against its no-extra-git-process claim."
    fix: "In D4, add --git-dir, --work-tree and --namespace on a forwarded subcommand to the refused forms; in D3, say that a subcommand that is not a builtin costs one config read for its alias."
  - id: F16
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:140
    summary: "D6's reflog trust starts only once D8 lands, but reflog lines a tent wrote before that survive the landing, and D1 leaves a script an older lym wrote at the same path unchanged even if the script's contract changes."
    fix: "In D6's bound, state that reflog entries older than the D8 landing are not trusted (or that the reset rule reads only entries whose new value is an ancestor or the tip), and in D1 have lym rewrite the script when its content differs from the one it would write."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:111
    summary: "D5's timeout message names git log and git status, but today's creel client answers a timed-out exchange after accept by naming lym shuttle join <id> (internal/creelengine/brokercall.go:62-63), and the record does not say the client's message changes for the git verb."
    fix: "In D5, state that the client's after-accept failure message is chosen per broker verb, with the git verb's naming git log and git status."
---

All four lenses returned a report.
The findings that span lenses were merged under the lens listed in `origin`:

- F1: existing-paths, walkthrough and bound-breaker.
- F2: existing-paths, walkthrough, interactions and bound-breaker.
- F3: interactions, walkthrough and bound-breaker.
- F4: interactions and bound-breaker.
- F7: interactions, walkthrough and bound-breaker.

The handler's own probe of git 2.53.0 pins the hook environment that F3 and F7 use and the pass-through forms that F14 uses.
That probe ran in a throwaway repository under `.scratch/`, since removed.

### [BLOCKING] Tented merge tasks cannot merge
**Location:** `_lym/discussion/decision-record.md:182`
**Issue:** D10 refuses inside a tent the `lym fabric` verbs a merge task's darn writer is told to run, and D4, D6 and D7 shut every git path that could conclude a merge. The record does not mention the flow.

### [BLOCKING] D10's in-tent claim is false for webster reset
**Location:** `_lym/discussion/decision-record.md:183`
**Issue:** Master runs `lym webster reset --to report-head` inside its tented run. That command resets the code store in-process after moving the remote branch, and D8 makes it fail midway. D10's verb list rests on no recorded search.

### [BLOCKING] Commit hooks refuse their own git add
**Location:** `_lym/discussion/decision-record.md:86`
**Issue:** git gives `pre-commit` and `commit-msg` both `GIT_DIR` and `GIT_INDEX_FILE`. D4 refuses forwarded subcommands while either is set, so a re-staging hook fails. The record does not state the hook environment, and does not say how a hook's index edits reach the host commit.

### [BLOCKING] Host staging can enter a nested repository
**Location:** `_lym/discussion/decision-record.md:127`
**Issue:** D6 checks for embedded repositories once, at fact time, and only for a stage. A later nested `.git`, a gitlink the tent plants in the index, or `commit -a` each lets the host's add or status run a filter that the tent wrote, unconfined.

### [BLOCKING] A symlinked stage directory stages into another worktree
**Location:** `_lym/discussion/decision-record.md:104`
**Issue:** The stage request's directory is resolved on the host. A symlink to a sibling worktree makes `git add` write that worktree's index, and D6 never checks the resolved path.

### [MEDIUM] commit -a is not carried end to end
**Location:** `_lym/discussion/decision-record.md:148`
**Issue:** D7 has no step that stages for the all switch. The shim's hooks also see the index as it stood before that stage.

### [MEDIUM] commit-msg message file and prepare-commit-msg
**Location:** `_lym/discussion/decision-record.md:85`
**Issue:** A message rewritten by a hook is not sent back to the host. `prepare-commit-msg`, which can abort a commit, is counted as a non-gating hook.

### [MEDIUM] The floor can move between Decide and the swap
**Location:** `_lym/discussion/decision-record.md:130`
**Issue:** The compare-and-swap guards only the own branch's ref. The background pusher can advance the floor in between, and the reset then rewinds below a pushed commit.

### [MEDIUM] The resolver's shim-directory rule is unstated
**Location:** `_lym/discussion/decision-record.md:55`
**Issue:** The shim directory is keyed by binary. A different lym binary in the same session would find the session's shim and be refused.

### [MEDIUM] Host filesystem operations have no bound against symlink swaps
**Location:** `_lym/discussion/decision-record.md:150`
**Issue:** The host add and checkout run unconfined in a tree the tent can change while they run. No bound is stated.

### [MEDIUM] The latency figure cannot be measured as written
**Location:** `_lym/discussion/decision-record.md:233`
**Issue:** This hub runs untented, and only the operator or a hub-wide config write can change that. The criterion also names no evidence that the pass-through calls reached the shim.

### [MEDIUM] D3 and D6 facts are asserted, not researched
**Location:** `_lym/discussion/decision-record.md:66`
**Issue:** The record names neither the variable that hands the session its code store nor the record the broker reads the own branch from.

### [LOW] Whether a reset to HEAD moves a ref is undefined
**Location:** `_lym/discussion/decision-record.md:128`
**Issue:** On a detached HEAD, `reset --hard` with no commit is refused under the likely reading of D6.

### [LOW] The path-form reset needs no broker
**Location:** `_lym/discussion/decision-record.md:78`
**Issue:** The path form writes only the index in the tent-writable admin dir, yet D4 forwards it.

### [LOW] Global location options are not refused
**Location:** `_lym/discussion/decision-record.md:81`
**Issue:** D4 refuses the environment variables but not `--git-dir` and `--work-tree`. Alias expansion also costs a config read, which D3 does not count.

### [LOW] Stale reflog lines and a stale shim script
**Location:** `_lym/discussion/decision-record.md:140`
**Issue:** Reflog lines a tent wrote before D8 landed survive the landing. D1 also never rewrites an existing shim script.

### [LOW] The timeout message disagrees with the existing client
**Location:** `_lym/discussion/decision-record.md:111`
**Issue:** Today's client names `lym shuttle join` after an accepted exchange times out. The record does not say that message changes for the git verb.
