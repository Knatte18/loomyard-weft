# Check where a review fix places a new file or directory

A code review of a tenter version bump proposed a fix that put a stand-in login file under a temp root the agent policy grants.
tenter refuses to start in that case,
and the agent applying the fix found this out only by reading tenter's protected-file check.

The burler review format now lists one more fact to verify before a review writes a `fix`.
When the fix puts a file or directory in a new place,
the reviewer checks every rule that could refuse that place, and the `PATTERN` entry that places it.
The login-file rule is given as the example:
tenter refuses a start whose policy grants reach a login file, so a stand-in for one never goes under a granted root.

The change is reviewer guidance only.
tenter itself enforces the rule, `internal/tenting` already places its stand-in file accordingly,
and no test pins the added wording.

Closes #509

## Merge danger

**Door:** two-way
**Blast radius:** burler
