```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change forces outside the lines it touches, checked for anything the diff left wrong.

**Per change, the set found, covered or not**

1. **`decision add --by answerer` caller rule** (`decision.go`, `decisionlabels.go`, `decisioncmd.go`, loomcli `doc.go`)
   - Covered: `decisionVerb`'s `--by` check (decision.go:869), `decisionCallerRefusal`, the arbiter rule moved to decisionlabels.go, the `add` help and flag text, the loomcli package doc, and the test rows in decision_test.go.
   - Covered: `decision replace` still refuses the label (decision.go:1327) and its flag text still lists three labels (decisioncmd.go:166). `decision rule` takes only parent or operator (ruling.go:109). The refusal text for an unknown `--by` names no answerer, which is right.
   - Not covered: `contracts/specs/loom-run-calls-spec.md:51` still says `` `--by` is an unverified label, since only `--by arbiter` is restricted. `` The `answerer` label is now restricted too.
2. **Answerer entries lift the red-first gate** (the discussion spec's sentence)
   - Covered: `contracts/specs/loom-discussion-spec.md:152`. The gate itself (redfirstgate.go:32, gateslot/redfirst.go:36) matches on the title alone, so an answerer entry passes it with no code change.
   - Not covered: `internal/shedrecipe/doc.go:86` says ``The parent may instead record a decision titled `No test seam` `` and `docs/overview.md:1559` says ``unless the parent recorded an added decision titled `No test seam` ``. Both still name only the parent.
   - Unaffected: darn-fragment-bug-entry.md:18 and `parentRecordAsk` (redfirstgate.go:284) tell the agent to ask its parent, and that question now reaches the answerer through the relay. bouncer.go:1777 is a parent-facing way forward.
3. **`decide` verdict and the relay recording it** (relayengine answerer.go, decision.go, doc.go, the answerer stencil, the reply-answerer stencil, overview.md:2782)
   - Covered: `readAnswererVerdict`, `settleAnswerer`, the relay doc's list of ends, the answerer stencil's verdict keys and "never do" list, and the reply instruction.
   - Covered: autonomy-hand-on.md and orch-role.md:199 describe hand-ons only, which are unchanged. The batched hub event reaches the orch through reportflush.go:170 on the same path wait.go:133 already uses.
4. **`boardEnvelope` renamed to `verbEnvelope`**: every use is in usernote.go and decision.go, and a search finds no other reference. Covered.
5. **PATTERN background** `pattern/PATTERN-run-relay.md`: the line is added, but placed so that the next sentence's "That line" now points at the wrong sentence (finding 4).
6. **Declared PATTERN changes**: the directive declares none, and `PATTERN.md` is untouched. Nothing to check.
7. **Commit messages**: there are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the change is no bug fix. Nothing to flag.

**Findings**

1. LOW, consistency, `contracts/specs/loom-run-calls-spec.md:51`: the spec says only `--by arbiter` is restricted, but `--by answerer` is now restricted to the run relay of an orch on the run's beam chain. Evidence: loom-run-calls-spec.md:51 against decisionlabels.go:257-270 and decision.go:648-654. Fix: make it "only `--by arbiter` and `--by answerer` are restricted".
2. LOW, consistency, `internal/shedrecipe/doc.go:86`: the red-first gate section says the parent records `No test seam`, while the spec now has the parent or the run relay's answerer lift the gate. Evidence: shedrecipe/doc.go:86 against loom-discussion-spec.md:152.
3. LOW, consistency, `docs/overview.md:1559`: the same stale wording, "unless the parent recorded an added decision titled `No test seam`", left beside the new answerer paragraph at overview.md:2787-2793. Evidence: overview.md:1559.
4. LOW, consistency, `pattern/PATTERN-run-relay.md:14-15`: the new sentence is inserted between "mails the orch one `[relay]` line signed …" and "That line names a forward file whose instruction carries the item's disposition". "That line" now follows the batched-report sentence and reads as referring to it. Evidence: the diff at pattern/PATTERN-run-relay.md, hunk @@ -11,6 +11,8 @@. Fix: move the new sentence after the forward-file sentences.

No throwaway repositories created.

Tool calls:
1. A grep for stale verdict, label and envelope wording across internal, contracts, docs and pattern, to find readers of the changed strings. It returned only unrelated matches.
2. A grep for files naming the answerer, `No test seam` mentions in contracts, docs and pattern, and shedrecipe/doc.go:80-90, to find docs describing who lifts the gate.
3. A grep of orch-role.md, autonomy-hand-on.md, loom-run-calls-spec.md and overview.md for answerer and `--by` label wording, plus overview.md:1555-1561. None of these was in the manifest.
4. loom-run-calls-spec.md:44-58 and orch-role.md:192-202 plus its relay lines, to confirm the stale `--by` restriction sentence and whether the orch role describes the answerer's outputs.
