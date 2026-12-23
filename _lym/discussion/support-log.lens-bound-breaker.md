```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's bounds, guarantees and claims about existing code with counterexamples.

**Findings**

1. **BLOCKING, D10/D15: `settle` cannot tell a finished block from an abandoned one.**
   - A worker loads its skills, edits 3 of 40 files, then stops on an API error, a full context or a lazy "done".
   - Model, effort, skills, ownership, formatter, proof and lint all pass, so the block is committed as settled.
   - A worker that does nothing also passes, because "A block nothing changed in settles without a commit".
   - D15 has the same hole: a dead lead's claims are first settled "from its finished transcript", and "finished" is undefined.
   - Missing: a completion rule, such as a closing statement per file or anchor in the worker's last message. Missing docstrings also need a check that they now exist.

2. **BLOCKING, D13/D16/D17: "the rewrite's base" is undefined after a refresh, so `redo` and `--leave-out` can delete the parent's work.**
   - `start` at commit S, `refresh` merges parent P, which changed `a.go`, then `redo` puts `a.go` "back to the rewrite's base".
   - If the base is S, P's change is reverted and the revert lands. This breaks the bound "discards only this rewrite's own commits".
   - The base must be the file as the last merged parent tip holds it, with files the rewrite created removed.

3. **MEDIUM, D7/D16: "stays valid because the code does not change" fails at a refresh.**
   - The parent's change to `b.go` merges cleanly, so D16 reopens nothing, but the code tokens shift and every pending anchor in `b.go` points at another comment.
   - Files the parent adds belong to no area, and files it deletes leave blocks with nothing to edit. The record covers none of these.

4. **MEDIUM, D11: the proof rejects an edit the skills demand.**
   - Scribe 1.1.0 says "No end-of-line comments" and wants them moved above the line.
   - An end-of-line comment is anchored to the next line's first token. Moved up, it gets an earlier anchor, possibly outside the block's list, so the block is rejected. After two rejections it is stuck.

5. **MEDIUM, D10: a foreign write can be committed under the wrong block.**
   - Worker A writes into B's file, B settles first and commits A's text, then A settles.
   - "Puts that file back" restores to `HEAD`, which now holds A's edit. B is no longer claimed, so it is never rejected.
   - `settle` would have to look for foreign writes to the block's files in every other live worker's transcript.

6. **MEDIUM, D10: "A worker never commits" has no guard.**
   - A worker that runs `git commit -a`, `git stash` or `git checkout .` in Bash hits up to 119 other workers' unsaved edits. The transcript's written paths do not show it.
   - The exploration found no path or commit guard for a writable session.
   - The record states neither a guard nor a check that every commit since `start` carries a block trailer or comes from a named verb.

7. **MEDIUM, D12: the approval gate has a way round.**
   - Only `lead` refuses without approval. The coordinator starts pilot workers itself through `next`, so after a full `divide` it can run the whole campaign through `next` unapproved.
   - `next` must refuse any non-pilot block without approval.

8. **MEDIUM, D15: "Running `lym rewrite lead <area>` again therefore continues the area" fails while the old lead lives.**
   - The coordinator's session dies and takes its background `lead` call with it, but the lead's pane and its workers live on.
   - A second `lead` call finds a claim whose process is alive, so nothing is released. The record does not say whether it attaches, refuses or starts a second lead in the area.

9. **MEDIUM, D17: `finish` can be stale when `sampler-done` reads it.**
   - `finish` passes, then a `refresh`, a fixing commit or an edit follows, then `sampler-done`.
   - The rewrite still counts as finished although its proof covers an older `HEAD`. The pass must be bound to the `HEAD` it judged.

10. **MEDIUM, D15: a commit trailer can belong to another rewrite.**
    - Block ids are not said to be unique per rewrite. If the code campaign lands unsquashed (`beam.pull_request: merge-in` never squashes), the text run's branch holds its trailers.
    - An equal id then counts as settled "whatever the state file says". Put the rewrite's id in the trailer and read only commits past `start`.

11. **LOW, D14: the wave gate rests on a claim.**
    - `verdict --wave` records green on the coordinator's word, and the decision states no bound. Read the gate's own result, or state the bound as D12 does.

12. **LOW, D3/D16: the coordinator "edits no repository file itself", yet D16 leaves it other files' conflicts to resolve.** One of the two must give way.

13. **LOW, D18: "Grown" is matched by declaration.** Renaming a function makes its untouched 60-line legacy docstring new, and so a finding.

**Claims attacked**

| Claim | Result |
|---|---|
| D2: the board guard refuses a run's agent; both `run_settings` keys work | held |
| D4: lead and worker limits, if counted under the lock | held |
| D7: one worker per file through claims | held |
| D7: anchors stay valid | broken (3) |
| D8: the model on every message | held; none of the last 1,500 subagent transcripts holds a synthetic-model message |
| D8: skills before the first edit | held |
| D9: measured size; passing the target is only a cost | held |
| D10: a commit by path leaves other work alone | held; `CommitPaths` takes literal paths and leaves other staged paths out |
| D10: acceptance, ownership, no worker commits | broken (1, 5, 6) |
| D11: equal code streams, raw strings included | held |
| D11: comments outside the anchors stay identical | broken by required edits (4) |
| D12: nothing runs before approval | broken (7) |
| D13, D17: the discard bounds | broken (2) |
| D14: green before the next wave | rests on a claim (11) |
| D15: restart and trailers | broken (1, 8, 10) |
| D16: `refresh` discards nothing of the parent's | held for the merge itself |
| D17: `sampler-done` waits for a valid finish | broken (9) |
| D19: only qualified names are findings | held |

**Tool calls**

- Recent subagent transcripts, for synthetic-model messages: my context showed only a few of them.
- `internal/gitrepo/gitrepo.go`, `internal/samplerengine/spec.go` and the uses of the waiting-process annotation: my context had only the names of the first two.
- `internal/fabricengine/merge.go`, `internal/fabriccli/merge_verbs.go` and `internal/loomshed/samplersession.go`: my context lacked how a merge and the clean-tree check behave.
