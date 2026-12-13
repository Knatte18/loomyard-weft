# Tented broker test writes an approval entry into the user's real tenter store

`broker-test-tenter-store` · Task · enhancement, creel, shuttle · running · Code-Burler-Review

Imported from [issue #450](https://github.com/Knatte18/loomyard/issues/450).

## What happened

A tmux-tier test of the tented broker path has to write into the approval store of the user who runs it.
The friction note:

> Tenter's approval store lies under the password database's home, so the test writes one approval entry there per run, and skips where that directory is read-only or the kernel lacks Landlock ABI 9.

## Why it is abnormal

Each test run leaves an entry in the real approval store, outside the test's temporary directories.
Where that directory is read-only the test skips, so the path goes unverified there.

## What to do

Provide a test seam that points tenter's approval store at a temporary directory without letting a sandboxed process redirect it in production.
Failing that, have the test remove the entry it wrote.

Provenance: tented-verbs-via-broker/weaver-11-broker-docs-pattern-tmux-a1.md
