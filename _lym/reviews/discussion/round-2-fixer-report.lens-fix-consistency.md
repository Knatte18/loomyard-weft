```yaml
lens: fix-consistency
outcome: reported
```

Task: check whether the round-2 fix's changes agree with the decisions, criteria and cross-references around them (fix-consistency lens).

1. **MEDIUM**: D6, the new Decide bullet "a reset that moves no ref while HEAD is a symbolic ref whose commit is not the target, since git would move that branch".
   This bullet contradicts the D6 sentence the fix left in place: "Stages and resets that move no ref are exempt from the HEAD, in-progress and floor rules."
   The new refusal is itself a HEAD rule applied to a reset that moves no ref.
   The exemption sentence needs to carve this rule out.

2. **MEDIUM**: D7, the rewritten bullet on a reset that moves no ref, which ends "and writes a detached HEAD to the target (D6)".
   D7 writes a detached HEAD unconditionally, but D6's rewritten text writes HEAD only "while HEAD is detached".
   Read as written, D7 would detach a HEAD that is a symbolic ref to the own branch on a plain `reset --hard` to the tip.
   The two places disagree.

3. **MEDIUM**: D10, the rewritten sentence "Every `lym fabric` verb that writes the code store, under `internal/fabriccli/`, refuses inside a tent when the common dir of the repository it acts on is `LYM_CODE_STORE`, whatever the role".
   The earlier text said "Every other"; dropping "other" makes this sentence cover `merge-in`, `merge-stage`, `merge --continue` and `merge --abort`.
   The first D10 bullet routes those verbs to the host as `fabric-merge`, so the two statements contradict.

4. **LOW**: D4, the toplevel refusal changed to "has a toplevel other than `LYM_WORKTREE`".
   This sits beside the new hook text, which says that under the hook's variables git answers the current directory as the toplevel, and that the shim takes the root from `LYM_WORKTREE`.
   The toplevel refusal names no exception for that `add`.
   Read literally, a hook's `git add` from `wt/sub` gets `wt/sub` as its toplevel and is refused by the first rule.

5. **LOW**: D10's opening sentence still says a verb "refuses inside a tent, before any git call".
   The new refusal is keyed on "the common dir of the repository it acts on", and that needs a read of the target repository's git data first.
   "Before any git call" no longer fits the keyed refusal; "before any code-store write" would.

6. **LOW**: support log, Turn 1.
   The bullet "In-tent lym verbs that write the code store: only `lym fabric` write verbs; gate, card verify, farm, loom decision, board and creel write none" was left as it was.
   The rewritten Turn 4 now lists webster and beam verbs (`record-batch`, `beam ready`, `merge-parent`) as in-tent code-store writers.
   The log contradicts itself without a note that round 2 superseded Turn 1.

7. **LOW**: D6's floor definition, "the floor is the tip of the branch's origin tracking ref…", was left as it was.
   D7's rewritten lock paragraph now requires the target to contain origin's tip as well as the tracking ref.
   D6's rule and its Decide criterion row describe the floor as the tracking ref alone, so the two definitions differ.

No throwaway repositories were created. I made no further tool calls; my context held every text checked.
