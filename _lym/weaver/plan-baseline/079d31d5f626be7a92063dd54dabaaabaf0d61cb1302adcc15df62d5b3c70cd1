# Card 21 — area-github-token

**Create:**
- `plan:internal/githubclient#areaTokenFile` -> `var areaTokenFile string`
- `plan:internal/githubclient#InstallAreaToken` -> `func InstallAreaToken(path string)`
- `plan:internal/areacli#gitCredentialCmd` -> `func gitCredentialCmd() *cobra.Command`

**Edit:**
- `internal/githubclient#resolveToken`
- `internal/githubclient#TestResolveToken_Chain`
- `plan:cmd/lym#installAreaSeams`
- `plan:internal/areacli#Command`
- `plan:internal/areacli_test#TestArea`

**Extends:**
- `internal/githubclient/doc.go`
- `internal/areacli/doc.go`

**Uses:**
- `internal/areaengine#TokenFile`

**Intent:** D11: inside an area GitHub access uses only the area's token file, for the API and for git's HTTPS credential.

`areaTokenFile` is the area's token file path, empty outside an area; `InstallAreaToken` sets it, and `cmd/lym`'s `installAreaSeams` (card 15) calls it with `areaengine.TokenFile` of the user's lym config directory and the hub key once `HostProc().Self()` finds the process inside an area.
Empty, as under `go test` where the pre-run block is skipped, it reads as outside, so the existing rows answer the same when a gate runs them from a pane of an area.
`resolveToken`, with `areaTokenFile` set, reads that file alone: no `GH_TOKEN` or `GITHUB_TOKEN` (which the area's environment drops anyway), no on-disk cache and never `gh auth token`.
A missing or empty file is `ErrTokenUnresolvable` naming the file and the way forward: the operator writes a fine-grained token limited to the hub's repositories there from a host shell.
The operator's `gh` login, `~/.config/gh` and lym's credential directory stay denied by the ruleset.

`lym area git-credential` (hidden) is the git credential helper the area's environment names through `GIT_CONFIG_*` (card 6):
for `get` with `protocol=https` and `host=github.com` it prints `username=x-access-token` and `password=<token>` from the same file; `store` and `erase` do nothing; any other host gets no answer.
It refuses outside an area, since its file is chosen by the inside test.
Bound: it reads only the area's token file and answers only for GitHub over HTTPS; the token grants what GitHub grants it.

Tests:
`TestResolveToken_Chain`, tier0, gains rows under 0.05 seconds with `areaTokenFile` set to a temp file and restored in cleanup: a token file's content is the token even with `GH_TOKEN` set and the `gh` seam answering, which the row asserts is never called; a missing file is `ErrTokenUnresolvable` naming it.
`TestArea` gains a subtest (D11): with a token file written, `git credential fill` for `https://github.com` from a pane, and from a process a pane started with `setsid`, answers the token through `lym area git-credential`, and git's helper list holds none of the host's helpers.

**ImpactSummary:** githubclient's one token resolver gains an inside-area branch through a package seam; the area module gains one hidden verb; outside an area the chain is unchanged.
