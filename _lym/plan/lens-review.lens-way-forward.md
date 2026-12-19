```yaml
lens: way-forward
outcome: reported
```

Way-forward lens: I checked each refusal, stop and recovery step the cards add for a next step that can succeed from the state it leaves. The cards add no production refusal: cards 11 and 28 keep today's errors, and the shell guard's tier2 deny matches only `go test`, so the `go run` command passes it.

1. **MEDIUM — Card 32, the recovery after the figures.**
   - **Summary:** When an after-figure breaks the goal, the fix the card names cannot be made from its own targets.
   - **Evidence:** The card says a broken figure "is fixed in this card, by folding the risen package's remaining steps". The figure most likely to rise is a `loomcli` or `planglyph` one: card 7 adds two bootstraps' git calls to `TestLoomVerbsOverABadReedPair`. But card 32's only target is `internal/burlerengine#`, and the overview's "package-wide targets" decision bounds it to that package. So the fold cannot happen there, and no other step takes it.
   - **Fix:** Measure and fix inside each package's own deletion card. Or take the after-measurement out of card 32 into its own card that names the six package glyphs. Either way, name the parent as the next step when a rise cannot be folded away.

2. **MEDIUM — Card 9, setting `builderCallCap` to the count left after the last parent merge.**
   - **Summary:** The card counts the sites "after the run's last merge of its parent branch", but at card 9 no one can know which merge is the last.
   - **Evidence:** Card 9 runs ahead of cards 10–32, and parent merges can still land after it, at batch or Finalize. If such a merge adds a `hubforge` or `gitkit` call site to `internal/loomcli`, `TestLoomcliTests_StayWithinTheBuilderCallCap` fails at a later gate, and no card names what to do then.
   - **Fix:** Recount and reset the cap in the last card. Or state the next step at that failure: recount with `scankit.RequireFixtureBuilderCap`'s count and raise the cap only by the sites the merge added.

3. **MEDIUM — The ledger shared decision (D5 and D6 review criteria).**
   - **Summary:** No step gets the ledger's figures and per-test lists into the change description.
   - **Evidence:** The plan says "The change description takes the per-package lists and figures from it". But `landing-template-describe.md` never mentions `.scratch` or a ledger; a grep for both found nothing. The file is a transient, uncommitted draft, so the describe session will not read it, and D5's and D6's criteria go unmet.
   - **Fix:** Name the step that carries the content across. For example, the last card commits the ledger's content where the describe session reads it, such as the run's own notes, or the plan tells the operator or parent to pass it on.

4. **LOW — The deletion cards (9, 13, 17, 22, 26, 32), a failed redundancy run.**
   - **Summary:** No card says what to do when the run exits 1 or lists tests as failed.
   - **Evidence:** A package that fails to list or build exits 1 (`cmd/testtiming/main.go:70` area), and with `-out` freshly removed there is no old section to fall back on. A failing test goes under "No coverage" as failed (`cmd/testtiming/redundancy.go:273`).
   - **Fix:** Say that a failed or partial run means fixing the build or the failing test first and running it again. Say too that a test listed as failed is never a deletion candidate.

5. **LOW — Cards 1 and 32, the D6 measurement.**
   - **Summary:** No step covers a `tier1` package whose matched entry shows `latest.processes` of zero.
   - **Evidence:** Both cards say such a package "counts only with a non-zero `latest.processes`", but neither says what to do when it does not count.
   - **Fix:** Rerun the same `--no-carry` call and read the report again. If it stays zero, report the package as unmeasured to the parent.

6. **LOW — Cards 1 and 32, how the gate call is run.**
   - **Summary:** The call has no `--wait`, so from an agent strand it can answer `done: false` (exit 75), and the card names no next step for that.
   - **Evidence:** `lym gate test --help` says that without `--wait`, an agent strand's call runs detached and answers done false once its keep-warm cap passes.
   - **Fix:** Add `--wait`, or say to run the same command again until it answers done.

Tool calls beyond my context:
- I grepped `internal/shellguard` for tier2, tmux and `go run`, to check whether the deletion cards' `-tags tier0,tier1,tier2` `go run` is refused.
- I read `internal/shellguard/rows.go:545-575`, to see that the tier2 deny matches `go test` only.
- I grepped `cmd/testtiming` for its refusal and failure behaviour, and `landing-template-describe.md` for `.scratch` or ledger, to check the recovery ends and whether the describe session reads the ledger.
