# Move lym's GitHub, Slack and area tokens out of every tent's reach, and route tented GitHub calls through the policy

`tent-credentials-out` · Task · feature, git, cwd, shuttle, slack · starting · Worktree-Create

Decision record: [Sketch](decision-tent-credentials-out.md)

Depends on: [`tent-account-dir`](design-tent-account-dir.md)

Filed from the Sketch `area-network-policy`.

Takes: D4 and D5 whole, and the revival path tent-account-dir lands. The token cache is githubclient/cache.go (`cacheDir`, `CredentialDir`), resolved through `standalonestate.UserConfigDir`; `hubgeom.SlackMachine` (slackgeom.go) builds `slack.json`'s path from `githubclient.CredentialDir`, and its lock, presence and peers files stay put; `areaengine.TokenFile` (file.go) and areacli's `places.tokenDir` feed `Geometry.TokenDir`, which areaengine/ruleset.go grants, as open risk 4 names. `Confinement.Check` (tenting.go) reports writable paths only; `checkStart` in shuttleengine/tenter.go serves the launch, code-run and revival checks. githubclient's leaf import allowlist (leaf_enforcement_test.go) gains what the move and the mark need, with no import cycle through tenting.
Delivers: a credential directory beside lym's per-user config directory, named in internal/lymdirs and resolved in standalonestate; the migration under a lock from internal/lock; githubclient, hubgeom and areaengine resolving token files there; the read probe in the three checks with its refusal; githubclient inside a tent calling `LYM_GITHUB_API_URL` with no `Authorization`, no token read and no `gh`, refusing when the variable is unset.
Exports: the credential directory resolver, whose production callers are githubclient's cache, `hubgeom.SlackMachine` and areacli's `places.tokenDir` in this part; the read field of `tenting.Check`, whose production caller is shuttleengine's `checkStart` in this part.

The part changes these packages:

- internal/lymdirs (about 5 changed lines)
- internal/standalonestate (about 40 changed lines)
- internal/githubclient (about 450 changed lines)
- internal/hubgeom (about 30 changed lines)
- internal/areaengine (about 40 changed lines)
- internal/areacli (about 40 changed lines)
- internal/tenting (about 200 changed lines)
- internal/shuttleengine (about 150 changed lines)
- internal/slackengine (about 5 changed lines)
