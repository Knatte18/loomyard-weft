```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked every claim the fix added or rewrote against the code at HEAD.

**[MEDIUM] D1, `github-api` route, as rewritten: "allowing, under the hub's own repositories only, the `GET` reads `internal/pullrequest` and `internal/hubissues` make."**
- **Summary:** not every read `hubissues` makes lies under the hub's repositories. A route limited to repository paths refuses the token-login read, so intake's issue reads fail inside a tent.
- **Evidence:**
  - `internal/hubissues/hubissues.go:162` `TokenLogin` calls `githubclient.Login`.
  - That function calls `client.Users.Get(ctx, "")` (`internal/githubclient/githubclient.go:63`), which is `GET /user`, outside `/repos/<owner>/<repo>`.
  - `ReadIssue` and `ReadOpenIssues` read the login first (`hubissues.go:175` and `hubissues.go:194`, whose comment says "The login is read first").
- **What would close it:** the route also allows `GET /user`, or the sentence names that read as refused, with its consequence for intake.
- **Not a finding:** the rest of the reads hold up. `pullrequest` sends its only GraphQL call, a `POST /graphql`, from `SetDraft` (`client.go:293`), and that is a write, so a route of `GET` reads only loses nothing there. `GetRulesForBranch` is a repository-scoped `GET`.

The other claims I checked hold:
- `resolveSender` accepts a program claim from an orch pane and from a process in no pane (`identity.go:82` and `identity.go:94`).
- `RunState.Tented` exists (`rundir.go:170`), and `orchengine.State.RunDir` exists (`state.go:98`).
- `RevivalWrap`'s callers are reed, batten and area (`reedcli/cli.go:137`, `battencli/wire.go:1376`, `areacli/inside.go:273`).
- A process in a tent starts no pusher (`runpusher/start.go:175`). Landing pushes directly through `PushRun` (`landingdeps.go:586`). Intake calls `CommentAndClose` (`intake.go:486` and `intake.go:532`).
- The body selector stops at a value that is not an array, such as a string `content` (`guard.go:130`).
- tenter v0.2.0 clones `CLONE_NEWNET` (`cli/namespace_linux.go:30`).
- The machine-wide account registry exists (`claudeengine/accountregistry.go`).

I created no throwaway repositories.

Tool calls beyond my context:
1. A grep of the HTTP methods and paths used in `pullrequest`, `hubissues` and `githubclient`, because my context did not show which endpoints the "GET reads" claim covers.
2. Reads of `TokenLogin`, the rules calls in `pullrequest` and tenter's `namespace_linux.go`, to check the login read's endpoint, the rules reads' scope and the `CLONE_NEWNET` claim.
3. A read of `githubclient.Login`'s body, to confirm the endpoint it calls.
