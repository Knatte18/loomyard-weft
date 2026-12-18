# Teardown archive fails when gitrepo reads a ref file mid-write

`gitrepo-empty-ref-race` · Task · bug, git, cleanup · draft

Depends on: [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md)

## Seen

On 2026-12-18 the remote teardown of farm-skipped-tests-hide-failures, after its landing b4513d4a4, failed at the archive of its records:
`list the branches of ".../loomyard-weft": gitrepo: list branches: ref file is empty`.
A check moments later found no empty ref file under the weft repository's `.git/refs`,
so the file was empty only while some other git process wrote it.
Pushing the archive tag by hand and running `lym fabric remove --remote` again finished the teardown.

## Idea

gitrepo's branch listing treats an empty loose ref file as a transient write in progress:
it retries the read briefly, or lists through `git for-each-ref`, rather than failing the whole teardown.
