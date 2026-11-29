```yaml
lens: fix-consistency
outcome: reported
```

Fork lens fix-consistency: checked whether the changed text in cards 1, 5 and 6 still agrees with the cards, rows and cross-references around it.

- MEDIUM — card 5, `_lym/plan/05-takeover-write-rule.md:99-102`, the new "After the replay the rule rereads the base and the status file … the namespace is not read again". The reread names no `Field` and no phase. The card's only read of the base and status file is `FieldTakeoverBranch` in `PhaseUnderLock`, and line 82 defines that read as "the namespace, the base tip, and the status file". So the reread either reads that field and also reads the namespace, which the new text forbids, or it is a mid-flow read with no field. The second disagrees with the card's own field-per-read pattern and with D3, which the review quotes as "every mid-flow re-read a boundary or a phase". Either the new sentence names the field and phase the reread uses, such as a narrowed `FieldTakeoverBranch` reread or a new field in `Create`, or line 82's definition says the namespace is read only on the first read. The `TakeoverLandFacts` list at line 80 then also needs to say where the reread facts land.
- LOW — card 1, `_lym/plan/01-takeover-status-bytes-test.md` `**Uses:**`. The new sentence at line 24 calls `gitkit.HermeticGitEnv()` and `tmuxkit.Main`, but neither `internal/gitkit#HermeticGitEnv` nor `internal/testkit/tmuxkit#Main` is listed, while sibling cards list every symbol they call, for example card 5's `**Uses:**`. A reader of the Uses list would notice the gap; `validate-plan` passes without it.

Everything else agrees with its siblings:
- Card 6's new "Only when the request names both a pair and a parent" fits line 55's facts of which locations the request names.
- Card 6's own-merge rows cover every case of the new rule sentence at lines 79-80.
- The first row's three tags fit the kept rows and the two rows deleted as held elsewhere.
- Card 4's moved tests and `pattern/PATTERN-run-fsm.md` held-by line (card 4:114) still name `TestHandOverTips` and card 1's file unchanged.
- The overview's seam-test decision (00-overview.md:65-80) is unaffected.

Tool calls:
- grep over `_lym/plan/*.md` for the changed terms (TestMain, own-merge, `ActionParentReset`, holds no status record, tag counts), to find their siblings across cards my context lacked.
- grep over `_lym/plan/00-overview.md` and `_lym/plan/04-takeover-shed-cut.md` for card 1 and shedengine references, since my context held neither file.
