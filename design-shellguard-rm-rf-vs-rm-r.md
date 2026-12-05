# Shell guard denies rm -rf of a tmp path whole but allows rm -r

`shellguard-rm-rf-vs-rm-r` · Task · bug, process · running · Code-Burler-Review

Imported from [issue #397](https://github.com/Knatte18/loomyard/issues/397).

The shell guard denied a whole Bash command because it contained `rm -rf` of a directory under `/tmp` or under `~/.cache`.
The unrelated parts of the same command were denied with it.
`rm -r` of the same path was allowed.

This is abnormal because the two forms remove the same thing, so the guard's verdict depends on a flag and not on the target,
and a compound command loses its harmless parts to one refused part.
Make the guard treat `rm -rf` and `rm -r` of the same literal path alike,
and name the refused part in its refusal so the writer can resend the rest.

Provenance: task `area-account-dir-trial`, note `Darn-Write.md`.
