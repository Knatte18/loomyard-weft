# lymbin: build lym without VCS stamping so its cost matches across hosts

`lymbin` now passes `-buildvcs=false` to its `go build` of `./cmd/lym`,
so the test binary it builds carries no VCS information and the build starts no git.

By default `go build` starts git to stamp VCS information when the module root lies in a checkout with a `.git` directory,
and starts none from any other root, such as a linked worktree.
The process and git-call counts of `lymbin`'s tests therefore depended on the host:
20 processes and 12 git calls on a host that stamped, against 8 and 0 on one that did not, before this change.

The recorded process and git-call budget for `lymbin` had been raised to get past that difference.
It is kept outside the repository, so the diff does not lower it.
It is set to be reset to the counts measured when this change lands;
check after the merge that it came down to counts both kinds of host share.

The build-identity test now also asserts that the binary's build info holds no `vcs` setting.
That assertion can fail only on a host whose checkout `go` would stamp from;
elsewhere it passes with or without the flag.
There is no test seam that forces stamping,
since it would take a copy of the whole module in a repository of its own for each test.

## Merge danger

**Door:** two-way
**Blast radius:** tests
