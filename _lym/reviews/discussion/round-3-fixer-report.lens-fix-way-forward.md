```yaml
lens: fix-way-forward
outcome: reported
```

Lens checked: fix-way-forward, covering the refusals, next steps and rows this round's fix introduced.

1. **MEDIUM.** D6's new refusal bullet, "a `--soft` reset while a merge is in progress or the index holds an unmerged entry", names no way forward.
   - Every other refusal the fix added names one, and D6 says "Each refusal names its rule and the way forward". `PATTERN-refusal-way-forward` requires one too.
   - The way out from that state is one of two steps: `lym fabric merge --continue` or `lym fabric merge --abort`, or a brokered `git reset --mixed`/`--hard`, which now clears the merge state (D7).
   - The bullet states neither, so the agent gets a refusal that leads nowhere.

2. **LOW.** The new webster-reset admission in D10, "any other caller refuses", names no way forward.
   - The only way forward the fix states, the operator's `lym webster reset --to report-head` from a host shell, is attached to refusals by the host run. The broker's admission refusal has none.
   - The new "HEAD is a symbolic ref to the own branch" refusal gets the host-shell route only. `git switch` to the own branch is the in-tent step that makes progress, as D6 names for its symbolic-HEAD rule.

3. **LOW.** D10's new bound: "a tented shed driver's repair verbs refuse: its guide prescribes `lym fabric remove`, `cleanup --apply` and a mid-run `merge-in` …, and the operator runs them from a host shell".
   - The guide (`contracts/stencils/shed/shed-template-driver-guide.md:25-35`) still prescribes those verbs as the driver's one action. Neither Scope nor any criterion updates it, so a tented driver runs a repair verb, gets refused, and moves on only by inference.
   - Guide line 32, "one no `lym` verb can repair, escalates by design", makes escalation reachable but does not say so for these verbs.
   - The guide needs a line saying that inside a tent these repairs escalate to the operator's host shell, or the bound should name the escalation as the driver's way forward.

The rows the fix added to the criteria can each be reached from the states they name, and each leads somewhere that makes progress:
- the symlink `index` row;
- reset `--hard` after a conflicted merge, then `merge --continue`;
- the conflicted `merge-in` stages;
- HEAD pointed at another task's branch during a run;
- a `webster-reset` from a session other than Master;
- `lym fabric remove` refusing;
- the tented `MergeTree`;
- the D9 probe of the host-git config directory.

The host-git policy's refusal ("copy the shipped policy into that directory and approve it") can be carried out from a host shell, provided the message names the per-hub directory's full path.

Throwaway repositories created: none.

Tool calls:
- One grep, for a `tenter` or `approve` cobra verb (none found under `internal/` or `cmd/`) and for the driver guide's escalation lines. My context had neither the escalation wording nor whether `lym tenter approve` exists as a verb.
