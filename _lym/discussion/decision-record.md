## Goal

```markdown
Grounds: `docs/research/cherny-workflow-study.md`, item 3. The operator left the choice to the orch on 2026-12-26.

## The page

`docs/security.md`, short, linking to the rules and restating none of them:

- **What lym defends against**, such as mistakes by its own agents, text from strangers in issues and mail, and machines that are not approved peers. Each names the code or the PATTERN entry that does it.
- **What it does not defend against.** Since the tent was removed (`60beb0e38`), an agent and what it builds run with the user's own rights, and the shell guards are guardrails and no barrier (`internal/shellguard/doc.go`).
- **Accepted risks.** List a risk as accepted only where a doc, a commit or a board entry records that the operator accepted it, and name that source.
- **Open risks.** Every other risk found stands here, as not yet accepted. Never write that the operator accepted one of these.

Read the code for each claim. The page publishes nothing an outsider could use against a named machine: no machine names, addresses or accounts.

## Beside it

- One link from the network entries in `PATTERN.md`, within the file's size cap.
- The study's `status` and `outcome` say what was taken over: items 1 and 4 as recurring board notes, item 2 in the project `goal-driven-projects`, item 3 as this page, and of item 5 only its first part, passages rendered only where they apply. The bench of a shorter prompt is turned down for now.
- When the page lists open risks, file one note of type `user` that asks the operator to accept or refuse each.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - config-write-defence-overstated (class design, severity MEDIUM, open in rounds 1)
  - open-risks-omits-recorded-bounds (class design, severity MEDIUM, open in rounds 1)
  - undefended-risks-neither-accepted-nor-open (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
