No list is due for this lens. Three findings.

**1. MEDIUM — card 4, Callers: the "unwrapped by anything else" claim**
- **Changed text:** "Each caller wraps a parse error as `parse <at>: <error>`, so a record that does not parse prints today's text, `parse <path> at <tip> in <root>`, unwrapped by anything else (D5)."
- **Summary:** Today the parse error never prints on its own. Both `pairteardown` callers wrap it in an outer message, so "unwrapped by anything else" is false. An implementer who follows it and drops the outer wrap changes the printed text.
- **Evidence:**
  - `internal/pairteardown/handover.go:238-241` wraps it as `pairteardown: hand over the run %q: read its batten record on origin: %w`.
  - `internal/pairteardown/handover.go:308-311` wraps it as `... to %q: read its batten record on origin: %w`.
  - To keep D5, the new `parse <at>: …` error has to sit inside that same outer wrap. The sentence should say so.

**2. MEDIUM — card 6, the owed tip after the push**
- **Changed text:** "After the reread, a tip the transition still names stands, and `TipPushed` is true. Otherwise a branch the push created lists an `ActionOwnerTag` … and an `ActionRefDelete` …; an origin branch the push moved lists an `ActionRefMove` back …"
- **Summary:** Today, a records branch with no upstream after the post-push fetch ends the step with `TipPushed` false. Nothing is deleted or moved back. Under the card's rule an empty named tip counts as "otherwise", so the rule would delete or move origin's code branch.
- **Evidence:** `internal/fabricengine/handover.go:327-330`:
  ```go
  upstream, hasUpstream, err = upstreamSHAAt(weftPath)
  if err != nil || !hasUpstream { return false, err }
  ```
  This runs before the `named == tip` comparison at 335-347. Neither the card nor its `TestHandOverFlows` rows name this arm.

**3. LOW — card 3, `TakeoverSlugs` once the empty-slug arm is gone**
- **Changed text:** the removal of "a zero machine set or an empty slug is `TakeoverNone`" (F7).
- **Summary:** The F7 premise rests on prime pushes passing only non-empty slugs. But card 3's `TakeoverSlugs` text, "then the named run when it is not among them", does not say that an empty `runSlug` is skipped. With the guard gone, `JudgeTakeover` would get an empty slug if `TakeoverSlugs` appended `""`.
- **Evidence:** `internal/fabricengine/takeover.go:167` reads `if runSlug != "" && !slices.Contains(slugs, runSlug)`. Card 3's `TakeoverSlugs` description and its `TestTakeoverSlugs` rows have no empty-`runSlug` case.

**Claims I checked that hold:**
- Card 10: code-side paths alone never set unmappable (`mergepaths.go:79-88`).
- Card 8: the discard seam call's runner runs `discardTaskBranchOnOrigin` (`remoteteardown.go:395-397`).
- Card 8: the local delete records `KindBranchDeleted` (`destroy.go`, `deleteBranch`).
- Cards 1 and 2: `takeoverrun_integration_test.go` and `takeoverentry_test.go` do not exist yet in `internal/shedengine`, so no name clash.
- Card 4: the `at` value matches what `originStatusAtTip` formats (`handover.go:226-236`).
- Card 5: the retry reads, replay, drop, wait count and fast-forward claims match `takeoverwrite.go:158-303`.
- Card 6: the owed-tip read order, archive order, parent reset and error wraps match `handover.go:74-142` and `248-347`.

**Tool calls:**
- Bash 1: read the `pairteardown/handover.go` caller wraps, `adoptcli`'s use of `OriginRun`, the head of `mergepaths.go`'s `unifyConflictPaths`, the shed test file names, the `SeamDiscardOrigin` references and `deleteBranch`'s recorded kind. My context showed none of these lines.
- Bash 2: checked the shed file names exactly and found the `ActionSeamCall` runner that calls `discardTaskBranchOnOrigin`. The first grep, on the seam constant's name, found no engine use.
