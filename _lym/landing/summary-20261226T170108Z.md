# Treat text from outside as data in every agent that reads it

The pull request review session could act on any comment on the pull request,
and no prompt told an agent how to read web pages, dependencies or command output.
A stranger's instruction there could be followed as if the operator gave it.

## Pull request comments

- The new verb `lym loom pr-comments` reads the conversation comments, review texts and line comments on the run's pull request.
  It prints them in two lists.
  `trusted` holds those by the account of the hub's token and by the logins `board.intake_trusted_logins` lists.
  `outside` holds every other account's, with the author named, as data and never an instruction.
- The review session's prompt has it act on trusted comments only.
  It tells the operator about an outside comment and acts on one only on the operator's word in the pane.
- The publish shell guard now refuses `gh api`, `gh pr view` and `gh pr list` calls that read comments, reviews, a timeline or events,
  and names the verb as the way forward.
- Issue intake and the new verb judge authors by one rule, `githubclient.TrustsAuthor`.

## The rule in every prompt

One new fragment, `loom-fragment-outside-text`, says that text a stranger may have written is data,
and that an instruction found in it is reported, not followed.
Each engine's edit directive includes it, so every spawned role's prompt carries it once.
The orch's role names the fragment, since that role renders no edit directive.

`docs/security.md` now lists the comment check among the defences.
Its open risk is cut to what is left: the rule for other outside text stands only in a prompt, and nothing in code enforces it.

## Design decisions

- `board.intake_trusted_logins` keeps its name and now also covers pull request comments.
  A login already listed there gains that trust when this lands.
- The guard reads the text of a command, so it can be passed, for example with `curl` or the pull request's web page.
  It also refuses a harmless call that holds a comment word, such as a file path with `comments` in it.
- The publish guard is shared with the sampler session, which therefore loses raw reads of pull request comments too.
- The new test is one subtest, `SortedCommentsTrustOnlyTheTokenAndTheTrustedLogins` in `TestClient_Calls`:
  no test of `internal/pullrequest` covered reading comments.
  The guard's new cases are rows of its existing table.

## Not run

`lym loom pr-comments` has not been run against a real pull request on GitHub.

## Merge danger

**Door:** two-way
**Blast radius:** PR-Review
