```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged each proposal the fixer carried out as proposed (F1, F2, F3, F4).

**LOW: F1's bound sentence covers only chained darns, not chained arras parts cut by size.**
- **Changed text:** `contracts/stencils/raddle/raddle-template-agent.md`, the `File at most three parts.` bullet, which now says "Chained darns the size cut forces count toward the bound, so such a split past three states in `parts_reason` that its parts are cut by size."
- **Case:** the stencil's arras bullet still tells the agent to "Cut an `arras` part past about 4,000 changed lines … at a seam into chained parts." Take two arras parts that are each cut by size into two. That is four parts, and the new sentence's guidance does not cover them, because it names only darns.
- **Effect:** `partCount` in `check.go` still refuses a split past three parts with an empty `parts_reason`, so nothing ships wrong. A reader still has to infer that a size cut is the reason to give for arras parts as well.
- **Possible change:** say "Chained parts the size cut forces" instead of "Chained darns".

**Proposals I found sound:**
- **F2 (first run count only):** I checked every cost-line fixture against the first-match rule, from the grep output already in context: `fixture_test.go:61` "2 runs of two arras parts", `loomshed/raddlecheck_test.go:67`, `loomcli/raddleverbs_test.go:44` "1 run: …", `check_test.go:181` "3 runs", the `addParts` helper's "%d runs", and the spec example "1 run of one arras part; its cell reads too few runs". Each states its run count first. A line that opens with a cell's sample count now fails, which is what the review intended. Both the stencil and the refusal text now say to state the count first. A proposal in flight but not yet approved is already covered by the review's Rejected section, and filing runs skip this check.
- **F3:** the new approval text agrees with F1's guidance, since a size cut is a valid reason why a part cannot merge.
- **F4:** the text renders as "past the bound of 3", and the argument is unchanged.

I made no further tool calls and created no throwaway repository.
