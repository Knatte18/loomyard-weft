```yaml
lens: interactions
outcome: reported
```

Task: lens `interactions`. I ran each pair of the record's decisions that share state against each other, and checked criteria and constraints against the decisions they touch.

All line numbers without a file are in `_lym/discussion/decision-record.md`.

## Pairs checked

1. D7 (test waits for code) × D12 (only pilot blocks before approval): **broken** (F1)
2. D14 (wave order) × D12 (pilot spread over the tree): **broken** (F1)
3. D15 (attempt kept on a continuation) × D16 (refresh reopens a closed area) × D4 (output file): **broken** (F2)
4. D13 `redo` / D17 `--leave-out` × D14 cross-package renames and D13 cross-area repairs: **broken** (F3)
5. D14 recorded green × D13 `redo` / D16 `refresh`: **broken** (F4)
6. D13 area pass × D16 `refresh`: **broken, unstated** (F4)
7. D7 (a file's anchors split over blocks) × D9 (whole-file bytes): **broken** (F5)
8. D10 ownership check × D10 rejection releasing the claim: **broken** (F6)
9. D5 `set` × D12 approval lapse × Guard-key constraint: **broken** (F7)
10. D10 stuck block or D13 stopped area × D14 wave gate × D17 `--leave-out`: **broken** (F8)
11. D7 anchor order × D6 two passes and comment moves: **broken** (F9)
12. D3/D10 (coordinator commits an unexplained file) and D5 (exclude after settling) × D17 whole-range proof: **broken** (F10)
13. D3 (worker stencil) × D8 (Skill call in the prompt) × stencil-ownership constraint: **broken, unstated** (F11)
14. D14 (gate and renames) × D17 `finish` conditions: **broken** (F12)
15. D11 `none` kind × the D11 criterion: **broken** (F13)
16. D2 × D5 (task `run_settings` against the start copy): held
17. D4 worker limit × D7 claim rules: held
18. D5 replanning × D7 area ownership and ids: held
19. D8 × D9 (start context after the last skill load): held
20. D8 lead skill check × D15 resume: held, whole transcript read
21. D10 formatter × D11 proof: held, only clean files are formatted
22. D10 lint × D18/D19 with two passes: held, only the block's own comments count
23. D10 empty commit × D15 settled-by-commit: held
24. D10 commit then crash × D15: held
25. D13 repair scope × D11 anchors in text: held, every comment in the files is allowed
26. D13 base × D16 refresh: held for the parent's changes
27. D12 `--compare` × D9 measurement and D15: held, those blocks are never accepted
28. D16 refresh × D7 anchors: held, blocks are replanned
29. D17 pass bound to `HEAD` × D15 records commits: held, the records branch is separate
30. D17 × `sampler-done` on a dirty tree: held

## Findings

**F1 — BLOCKING, design. D12 with D7 and D14 (lines 145, 263–276, 319).**
The code campaign's pilot cannot run its `test` blocks.
- D12 marks three blocks of each kind, and before approval `next` hands out pilot blocks only.
- D7 holds a package's `test` blocks until its `code` blocks are settled. The non-pilot `code` blocks of that package cannot be handed out before approval, so a pilot `test` block waits unless every `code` block of its package is also in the pilot.
- D14 also holds blocks of a later wave until the earlier wave is green, and pilot blocks are "spread over the tree".
- No exemption is stated for pilot blocks, so approval waits on a pilot that cannot finish.
- Fix: state how pilot blocks are chosen or exempted from both rules.

**F2 — BLOCKING, design. D15 with D16 and D4 (lines 349, 363–368).**
A lead cannot be started on an area that `refresh` reopened after its lead had finished.
- The lead's output file holds the area and attempt. Only `redo` raises the attempt; "a continuation keeps the attempt".
- The earlier lead already wrote its closing report at that path. Shuttle refuses a run whose output file exists: `internal/shuttleengine/spec.go:269-274`.
- D16 step 3 prescribes exactly this path: the last refresh, then redoing what it reopened.
- Fix: raise the attempt on every reopen of an area whose lead has ended.

**F3 — BLOCKING, design. D13 `redo` and D17 `--leave-out` with D14 renames and D13 repairs (lines 301–304, 321–323, 386–387).**
Putting an area back to its base also reverts edits other work made in it.
- Rename blocks may write any file in scope, and gate repairs may write named files in any area.
- A later `redo` or `--leave-out` of one area restores the old name there while other areas keep the new one, so the tree no longer builds.
- The `redo` bound promises only that the parent's changes survive. The `--leave-out` bound says it "skips the work and checks of the named area alone".
- `finish` has no gate condition, so it passes on that tree and only Finalize's gate sees it.
- Fix: refuse both once a cross-area block has written in the area, or reopen that block and require a new gate.

**F4 — MEDIUM, design. D14 and D13 with D16 and `redo` (lines 293–297, 318–319, 363–366).**
Nothing says that reopening blocks voids a recorded wave green or an area's passed check.
- `refresh` replaces whole packages in areas of waves already recorded green, and `redo` does the same to an area.
- The later wave stays open on a tree that was never gated.
- An area that passed its spot check and was then reopened can satisfy D17's "every area has passed its check" with no new sample.
- Fix: state that a reopen clears the area's pass and its wave's green.

**F5 — MEDIUM, design. D7 with D9 (lines 149, 188–192).**
Splitting one large source file by anchors cannot meet the target under D9's sizing.
- D9 divides growth by the bytes of the block's whole files, "also when the block holds only some of a file's anchors".
- Every part of the split file then has the same predicted size as the whole file. The rule gives no number of parts and never reaches the target.
- Fix: give the split a rule of its own, such as anchors per block, or a growth measure per anchor.

**F6 — MEDIUM, design. D10 (lines 209–210, 221–222).**
A foreign write can be committed under the wrong block.
- Worker A writes file F while block B holds it. A settles first and is rejected, so A's claim ends.
- D10 says B "is rejected at its own settle", but the check there reads only "no other *live* claim's worker".
- B then passes. In the code campaign no proof catches it, so A's edit lands in B's commit.
- Fix: record the foreign write against B when A settles.

**F7 — MEDIUM, design. D5 with D12 and the config-layers constraint (lines 96–100, 277, 448).**
The spot-check numbers are protected in config and then left open.
- The constraint makes them Guard keys that `run_settings` cannot set. D5 says a task's `run_settings` can change the defaults, with no exception.
- D5 also lets `lym rewrite set` change any setting in the state file, spot-check numbers included.
- D12's lapse list omits them, so the share or error limit can be weakened after approval with no operator step and no stated bound.
- Fix: add them to the lapse list, and state the exception in D5.

**F8 — MEDIUM, design. D14 with D10 and D17 (lines 218, 297, 318–319, 382–387).**
A block that stays stuck in an early wave stops every later wave, and no mid-run verb drops it.
- D14 records green when the wave's areas are settled, and a block rejected twice is not settled.
- The only way to drop work is `finish --leave-out`, but `finish` passes only when all blocks are settled or left out.
- The record does not say that the leave-out takes effect when `finish` itself refuses.
- Fix: make leaving out an area a step of its own, or state that it takes effect without a pass.

**F9 — MEDIUM, design. D7 with D6 (lines 146–155).**
Anchors do not hold through both passes when several comments share one token.
- An anchor is a token index "plus the comment's order there". The first pass may delete a comment, merge two, or move an end-of-line comment above its line, where another comment already has the same token.
- The order, or the block's extent, then changes for the second pass. The rationale covers only "the code does not change".
- A Go file header and its package doc commonly share the `package` token.
- The second block then addresses the wrong comment, or the proof rejects a correct edit.
- Fix: recompute the pending anchors of a file after each settle, or give one token's comments to one block.

**F10 — MEDIUM, design. D17 with D3, D10 and D5 (lines 65, 107, 223, 383–384).**
Allowed steps can leave `finish` with no way to pass.
- D3 lets the coordinator commit an unexplained dirty file on the operator's word. If that file is outside the scope or changes code, D17's text proof fails.
- The same happens when an exclude pattern is set after a file has settled: D5 keeps the file in its area, while D17 fails "a changed file outside the campaign's scope".
- `redo` and `--leave-out` act on areas, so neither removes a file that belongs to none.
- Fix: state the way out, or limit what may be committed.

**F11 — MEDIUM, design. D3 and D8 with the stencil-ownership constraint (lines 66, 159, 440–441).**
The record gives worker and checker prompts stencils and also has them name Skill calls, which an existing test refuses.
- `contracts/stencils/roleskills_test.go:23` and `:59` flag "Skill tool", a backticked `Skill`, or a load verb with a skill name in every shipped stencil, with no exemption for subagent prompts.
- The constraint asserts the exemption but does not say where the text lives, and no PATTERN change is declared.
- Fix: have the Claude engine package supply the lines through a marker, or declare the PATTERN change and the test's exemption.

**F12 — LOW, design. D17 with D14 (lines 320–325, 382).**
`finish` checks neither the last gate nor open rename requests.
- D14 has the gate run again after the renames, and has the text gate run once "before `finish`".
- D17's conditions name neither, so `finish` passes with the gate never run or a raised request unanswered.
- Finalize's gate bounds the first case; nothing bounds the second.

**F13 — LOW, consistency. The D11 criterion (line 482) with D11's table.**
The criterion has one table test pass a comment-only change "over every language kind". The `none` kind refuses every source file. Fix: except `none`, and assert its refusal.

## Tool calls

1. One grep over `internal/shuttleengine`, `shuttlecli/run.go`, `roleskills_test.go` and the decision record. My context had shuttle's stale-output refusal only as CLI help text, not as the engine rule, and it lacked line numbers for the test's scan.

I created no throwaway repository.
