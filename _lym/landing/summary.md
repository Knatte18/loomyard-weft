# Read repository config and remote URLs in process

The production git layer started extra git processes to look things up before the commands it was asked to run:
`git config --list` to build the `-c` overrides of a repository's program-running keys,
and `git remote get-url` to find a remote's URL.
`docs/research/test-git-call-sources.md` counts these two as about a fifth of all git processes
in the seven git-heavy test packages it studies, and they run in production too.
This change reads both answers in process and leaves the cases that read does not follow to git,
apart from the documented bounds under Design decisions.

## What changes

- `internal/dotgit` gains `ListConfig`, which lists the config git sees in a directory,
  as `git config --list --show-scope` does.
  It finds the repository as git does, stops at `GIT_CEILING_DIRECTORIES`,
  and reads the system, global, repository and worktree files in git's order.
  It follows `include.path` and the `gitdir:`, `gitdir/i:` and `onbranch:` conditions of `includeIf`,
  through a port of git's wildmatch.
- `ListConfig` fails with `ErrConfigUnsupported` on a config it does not follow, and the caller asks git.
  The documented bounds are read without that failure.
  Examples of what it refuses are a `hasconfig:remote.*.url:` condition, a file git refuses, an unknown repository format,
  and a tab between the words of an unquoted value, which git releases read differently.
- The worktree list reads its repository settings through the same parser.
  Unlike before, it fails for a config file git refuses or a boolean setting git cannot read.
- `internal/gitexec` builds its overrides from the in-process read, still kept per directory under file stamps.
  git lists the config instead under an environment the read does not follow, such as `GIT_CONFIG_COUNT`.
  The system config file's place comes from the environment, or else from one `git var` per process.
- `gitexec.RemoteURL` answers what `git remote get-url` prints, `pushurl` and URL rewrites included.
  It runs that command where the read cannot answer,
  including a name no local or worktree entry configures and a remote with no URL.
  The host wait's URL lookup uses it.
- `gitrepo`'s push destination uses `gitexec.ConfiguredRemoteURL`, the half that starts no git.
  It asks git through the handle's own runner where that half cannot answer,
  or when the handle runs git through a wrapper.
- Writing config and every network call still go through git.

## Design decisions

- Where the read is unsure it leaves the answer to git, rather than reproducing every corner of git.
- A config file's parse is kept for one call only.
  The worktrees of one repository therefore do not share a parse across calls;
  what `gitexec` keeps across calls is each directory's config, under its file stamps.
- `ConfiguredRemoteURL` never starts git, so that `gitrepo` starts git through its own runners alone.
  The cost is that a push takes the `git remote get-url` fallback
  while the process has not yet asked git where the system config file is, unless the environment names it.
- Documented bounds: a key git refuses only where a command reads it fails no read here,
  git's repository owner check and its stop at a mount point are not followed,
  and a file rewritten in place within one clock tick, at its old size, keeps the kept answer.

## Tests

`TestListConfig_MatchesGit` and `TestRemoteURL_MatchesGit` compare the in-process answers with git's own,
using a new `gitkit.GitWithEnv` helper.
`TestConfiguredRemoteURL_StartsNoGit` pins that the push destination's read refuses rather than start git.

## Result

Git processes and git calls of the seven packages' heaviest test runs.
The before figures are each package's recorded cost baseline, which other landings may have moved;
they are not a run of the merge-base code.
The after figures are from a run of this branch before its last fixes, and were not taken again.
Those fixes send more remote URL reads to git, so the current figures may be higher.

| package | processes before | processes after | git calls before | git calls after |
|---|---|---|---|---|
| `fabricengine` | 13,164 | 10,003 | 13,161 | 10,000 |
| `battencli` | 13,199 | 10,557 | 13,199 | 10,557 |
| `boardengine` | 7,111 | 5,773 | 7,111 | 5,773 |
| `pairteardown` | 6,637 | 5,253 | 6,628 | 5,244 |
| `fabriccli` | 6,057 | 4,981 | 6,057 | 4,981 |
| `beamcli` | 4,742 | 3,777 | 4,742 | 3,777 |
| `landingshed` | 3,604 | 2,845 | 3,604 | 2,845 |
| all seven | 54,514 | 43,189 | 54,502 | 43,177 |

That is 11,325 fewer processes, 20.8 percent, which exceeds the 10,807 lookups the study counted.
The runs cannot show why; drift in the recorded baselines is the possible cause.

## To check by hand

- The lifetime of the config parse cache, in `internal/dotgit/configparse.go`:
  a parse must not outlive the call that made it.
- The before figures in the Result table are recorded baselines, not measurements of the merge-base code,
  so the size of the cut is not established by a like-for-like run.

## Merge danger

**Door:** two-way
**Blast radius:** git
