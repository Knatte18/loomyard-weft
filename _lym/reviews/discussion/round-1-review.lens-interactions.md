```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked every pair of decisions that act on shared state, and each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D4 runs the hooks in the tent × D4 refuses location variables: **broken** (F1).
- D4 runs the hooks × D5 commit message text: **broken** (F3).
- D5/D7 commit with the all switch × D6 embedded-repository stage rule: **broken** (F2).
- D6 embedded-repository check × D7 host stage, check-to-run gap: **broken** (F2).
- D6 floor rule × D7 compare-and-swap, with the background pusher moving the tracking ref: **broken** (F4).
- D2/D10 "in-tent lym writes nothing in the code store" × D8 dropped grants: **broken** (F5).
- D4 forwards path-form reset × D8 (path form needs no common-dir write): held, but not needed (F6).
- D6 HEAD rule × D7 commit that does not follow HEAD: held; a race commits the index onto the own branch only.
- D6 in-progress refusal × D7 one-parent commit with a planted `MERGE_HEAD`: held, and consistent with the criterion.
- D6 floor and reflog trust × D8 dropping `refs`/`logs`: held, since D6 says they land together.
- D1 shim directory under the user state dir × D8 `[read, exec]` grant × D9 probe: held. `tentGuards` already treats that dir as not writable.
- D1 code runs without the shim × D8 grants: held. Gate reads of the code store only, per `verifytree/verify.go`.
- D3 common-dir routing × D4 `-C` refusal into another checkout: held.
- D3 alias expansion × D4 refusals: held.
- D2 shared resolver × D4 `-c` refusal: held.
- D5 exchange cap × D7 compare-and-swap: held, bounded by D5's message to check `git log`.
- D5 "no file name" × D4 shim reading `-F` in the tent: held.
- D4 checkout/switch to an existing branch passes × D6 HEAD rule: held; the commit is refused with a message.
- D9 refusal × D8 tenter pin × Open risks: held.
- D11 records store kept writable × D3 Bolt passing through: held.
- D1 Claude env file prepend × D1 shim ahead: held.
- D10 fabric refusal × D4 "lym's run for merges" way forward: held between themselves.
- Constraint `PATTERN-gitrepo-client-boundary` (`add -f`) × D7 `add -A`: held.
- Criteria × decisions: no criterion covers a hook that stages, or a commit with the all switch reaching a gitlink (see F1, F2).

**Findings**

F1. **BLOCKING · design** — `decision-record.md` D4, lines 81 and 86.
- D4 runs `pre-commit` and `commit-msg` "as git would", and git gives those hooks `GIT_DIR` and `GIT_INDEX_FILE`.
- D4's own rule refuses any forwarded subcommand run with those variables set. So a hook that re-stages files (`git add` in lint-staged or the pre-commit framework) is refused by the shim it reaches.
- This breaks the board entry's demand that pre-commit hooks keep working.
- The record names neither the environment the shim gives hooks nor the observed git result.
- Evidence: git 2.53.0 in `.scratch/hookenv`. In a linked worktree, both hooks got `GIT_DIR=<common>/worktrees/wt` and `GIT_INDEX_FILE=<common>/worktrees/wt/index`, and `commit-msg` got `<admin dir>/COMMIT_EDITMSG`.

F2. **BLOCKING · design** — D5 line 105, D6 line 127, D7 lines 146–150.
- D6 refuses an embedded repository or gitlink only for "a stage". D5's commit carries the all switch, which makes the host stage every tracked path with no D6 check.
- The tent writes the index directly, since the admin dir stays writable under D8, so it can plant a tracked gitlink.
- D7 closes the check-to-run gap only for refs, through compare-and-swap. The embedded-repository fact checked in D6 can change before the host's `git add` runs: the tent can create `<dir>/.git` after the check.
- Either way the host's `add` enters the nested repository and runs a filter that the repository's own config defines. That config is tent-writable, and the filter runs unconfined.
- Evidence: throwaway repo `.scratch/gitcheck-interactions` (removed), git 2.53.0. A nested repo with `.gitattributes` `* filter=evil` and its own `filter.evil.clean` was tracked as gitlink `160000 sub`. The clean program ran on outer `git add -u` (5 runs), `git commit -a` (9) and `git status` (11).
- The facts lym's handler gathers on the host could also enter the nested repository. `gitexec/doc.go` says "an add and the diff plumbing still enter a gitlink".

F3. **MEDIUM · design** — D4 lines 85–86 × D5 line 105.
- The shim reads the `-F` file or stdin and sends that text. `commit-msg` gets a message file and may rewrite it, as git expects.
- The record does not say which file the shim gives the hook, or that the message sent to the host is read back after the hook. A hook's rewrite of the message, such as adding a Change-Id or trailer, is otherwise lost.
- Evidence: in the same `.scratch/hookenv` run, `commit-msg` got the path `<admin dir>/COMMIT_EDITMSG`.

F4. **MEDIUM · design** — D6 lines 129–130 × D7 lines 149 and 152.
- The floor is the origin tracking ref when the facts are read. D7's compare-and-swap guards only the own branch's ref, not the floor.
- The background pusher (`PATTERN-pair-remote`) can push the tip and advance the tracking ref between the check and the host reset. The reset's swap still matches, since the tip is unchanged, and it rewinds below a commit that is now pushed.
- That breaks D6's "never below its pushed tip" and the new PATTERN entry's text (line 241).
- Evidence: D7 lines 148–152; PATTERN overview line 37 (`PATTERN-pair-remote`, background push on milestone or max age).

F5. **BLOCKING · design** — D10 lines 182–183 × D8 line 163 × D2 line 59.
- D10 claims no in-tent lym verb writes the code store, and D2's rationale rests on that. Webster's Master runs `lym webster reset --to report-head` inside its run.
- That verb resets the code checkout in-process through `fabricengine`'s `ResetPairCode` (`resetHardTo`). It is not a `lym fabric` verb, so D10's refusal misses it, and D8 makes it fail midway on a permission error.
- Evidence: `internal/webstercli/doc.go` lines 37–38 ("except report-head, which Master runs inside its run"); `contracts/stencils/webster/webster-template-master.md:197`; `internal/webstercli/reset.go:150`; `internal/fabricengine/destroy.go` around line 2869 (`resetHardTo` on `f.code`).

F6. **LOW · design** — D4 line 78; D5 line 106.
- The path form `reset [<commit>] -- <paths>` writes only the index in the admin dir, which stays tent-writable. Forwarding it adds a broker round trip and caller pathspecs on the host for no protection gained.
- Evidence: in `.scratch/hookenv`, with `objects`, `refs` and `logs` read-only, `git reset -q -- g` exited 0, while `git reset -q --hard` failed on `refs/heads/wt.lock`.

**Tool calls**
- Bash, refused by the guard (a computed `rm`); nothing ran.
- Bash: built a throwaway repo to see whether an outer `add -u`, `commit -a` or `status` runs a gitlink's nested filter. My context had no observation of this.
- Bash: removed `.scratch/gitcheck-interactions`.

Throwaway repository created and removed: `.scratch/gitcheck-interactions`.
