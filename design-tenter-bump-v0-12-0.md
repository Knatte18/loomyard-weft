# Bump the tenter module to v0.12.0: private /tmp and home per start

`tenter-bump-v0-12-0` · Task · enhancement, shuttle · running · Code-Burler-Review

## Change

Raise `github.com/Knatte18/tenter` in `go.mod` from v0.11.0 to v0.12.0 (tag on tenter commit 87867c1), with `go.sum`.

v0.12.0 carries:

- a private `/tmp` and a private home per tent start, each an empty tmpfs binding only what the grants and `read_only` entries name beneath it;
- the lym-agent fixture reading `~/.nuget/packages` read-only, with no host `NuGet.Config`,
  and NuGet's config and http-cache in the private home.

Adapt every lym call site and test the new tenter API or fixture changes break,
in `internal/shuttleengine` and wherever else the build names.
Remove any lym-side grant or workaround the private `/tmp` and home make needless, such as a `/tmp` grant for MSBuild's worker-node pipe.
