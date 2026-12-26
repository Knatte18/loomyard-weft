```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the committed diff to the board entry's goal points.

**Decisions (decision record alone; no `Added after Discussion` entries)**
- **G1:** the PR review session acts only on comments of the operator and trusted accounts, checked in code. Every other comment arrives as data with its author named.
- **G2:** the prompts of agents that read web pages, dependencies or command output say once, in one shared fragment, that outside text is data. An instruction found there is reported, not followed.
- **G3:** the `docs/security.md` Open risks item is rewritten to what is left.

**Changes and what they trace to**

| # | Change | Traces to |
|---|---|---|
| 1 | `internal/pullrequest/comments.go`, `internal/loomcli/prcomments.go`, `cli.go`, their docs, and the subtest with its scripted answers | G1 |
| 2 | `githubclient.TrustsAuthor`, with `hubissues.trusts` delegating to it | G1 ("as intake does for issues"); behaviour kept |
| 3 | `landing-template-pr-review.md` | G1 |
| 4 | Publish guard refuses raw comment reads (`publish.go`, `rows.go`, `doc.go`, test rows) | G1 for the PR-Review session; none for the sampler session (finding 1) |
| 5 | `intake_trusted_logins` wording in `config.go` and `template.yaml` | Forced by 1 |
| 6 | `role-pull-request.md` line for the orch | Forced by 1 and 4: it names the new route for the same comments |
| 7 | `cmd/lym/ghguard_test.go` allowlist reason, `landingshed/doc.go`, `docs/overview.md`, `PATTERN-landing.md` | Forced by 1 and 4 |
| 8 | `loom-fragment-outside-text`, its registration, marker row and job-phrase row | G2 |
| 9 | Both edit-directive copies, and `editdirective.go` with its doc | G2 |
| 10 | `orch-role.md` pointer and `PATTERN-stencil-ownership.md` | G2 |
| 11 | `docs/security.md`, Open risks item | G3 |
| 12 | `docs/security.md`, new defence bullet | Forced by 1 and 4 |

**Decisions and what builds them**
- **G1:** changes 1–7.
- **G2:** changes 8–10, with gaps (findings 2 and 3).
- **G3:** change 11.

**Findings**

1. **MEDIUM, scope, `internal/shellguard/publish.go:131`** (alternatives at lines 131–133). The new refusal also binds the sampler session, which no goal point asks for, and that session has no way forward.
   - The publish row hangs on `DenyPublish`, which `internal/samplerengine/spec.go:92` also sets.
   - `lym review`-style tasks for another author's pull request run the sampler recipe: `internal/reviewtask/file.go` `taskFields` sets `RecipeSampler` and `ReviewPullRequestKey`.
   - That agent can no longer read the comments on the pull request it reviews.
   - The steer sends it to `lym loom pr-comments`, which reads only the run's own pull-request record. At `Sampler-Session` the run has none, because PR-Review comes later in the recipe, so the verb refuses with "wait until the PR-Review row has opened the pull request" (`internal/loomcli/prcomments.go:25`, `:39`).
   - The change description lists the loss as a design decision; the entry does not license it.
   - Fix: limit the comment patterns to the PR-Review session, or let the verb read the pull request a review task names.

2. **MEDIUM, scope, `contracts/stencils/loom/loom-fragment-outside-text.md:7`.** The rule does not reach the fresh subagents that do much of the outside reading.
   - `engine/claude/subagent-lookups.md` and `engine/claude/darn-subagents.md`, and their Codex copies, tell a writer to hand lookups to fresh subagents.
   - They say such a subagent "sees none of this session", and they list what each brief must carry. The outside-text rule is not on that list.
   - G2 asks for the rule in the prompts of the agents that read this text.
   - Fix: have the fragment, or those blocks, require the rule in each fresh subagent's brief.

3. **LOW, scope, `contracts/stencils/loom/loom-fragment-outside-text.md:8`.** G2 names command output as such, but the fragment covers only "what a command prints from any of these": a web page, a dependency, or an issue or comment on GitHub.
   - Left unnamed are a pull request's title and body, another author's branch or commit text, and a CI log.
   - `docs/security.md:105-107` nonetheless says the prompt rule covers command output without that limit.
   - Fix: widen the fragment's list to match the goal, or narrow the security item.

No other change is unrequested, and every goal point has a change that builds it.

One item outside this lens: the fragment's "What lym itself prints is not such text" sits badly with the `outside` list that `lym loom pr-comments` prints.

**Tool calls (1)**
- `internal/reviewtask/file.go` and a search of the recipes under `contracts`: my context showed the review task's body, but not which recipe it runs or where PR-Review stands in it.

No throwaway repository was created.
