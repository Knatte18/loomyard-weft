# Fix 2

Nothing fixed and nothing committed.
The one failure left needs a commit in the tenter repository, which I may not make from this worktree.
Until then every further verify fails on the same test.

## Left: `TestAgentPolicy_MatchesTenterLymAgentTestData` in `internal/tenting`

**Cause.**
Card 9 (`b9958e8f9`) added the read-only grant `lym-state-peers` to `internal/tenting/agentpolicy/grants.yaml`, as the plan asks.
The test requires that policy to equal tenter's `cli/testdata/lym-agent/grants.yaml` at the version `go.mod` requires,
`v0.7.1-0.20261215110401-37bce16a5b99`, which lacks the grant.
A text diff of the two files shows this grant as the only difference outside comments.

**No existing tenter version clears it.**
No commit in the local tenter checkout holds `lym-state-peers`.
That checkout's `main`, `a6e0669`, is also the current `main` on origin, and the latest tag is `v0.8.0`.

**Why I changed nothing here.**

- Dropping the grant undoes the plan's "Tented gate calls" decision: a tented gate call could not read the sender record.
- Excepting the grant in the test weakens it, and breaks the rule in `pattern/PATTERN-tent-git-writes.md` that the two policies are equal.
- A `replace` in `go.mod` or a copied tenter would compare the policy with something tenter's escape tests never ran on.

## What the parent needs to arrange

1. In tenter, add this grant to `cli/testdata/lym-agent/grants.yaml`, run its escape tests, and push the commit:

   ```yaml
   lym-state-peers:
     kind: path
     path: ~/.local/state/lym/peers
     access: [read]
   ```

2. In this worktree, move the tenter requirement in `go.mod` and `go.sum` to that commit.

**Choose the commit's base first.**

- On top of `37bce16a5b99`, on a branch of its own, the grant is the only policy change, and step 2 clears the test.
  I recommend this one.
- On top of tenter's `main`, it also brings `dfd1564`, which moves the login outside the session.
  That adds the `login_file` placeholder, drops the `account-login` read-only entry and changes the `anthropic` route.
  lym would have to adopt all of it here.
  The message of `f71ae3017` assigns the v0.8.0 bump to the separate task `tent-login-outside-session`.

## Not run

I ran no test, since I changed no code.
