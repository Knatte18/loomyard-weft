---
round: 1
focus:
  - "Add flow reads (internal/fabriccore/add.go, internal/fabricengine/add.go and the files add calls): compared with the review base, does every stop keep its order, error type, wrapping and text, does no path start a read or git process the base did not, are the origin probes waited for on every return, and does opts.Hold cover the same span, the regeneration included?"
  - "Add rollback: for a failure at each action and for a failed origin-record read, do the inverse actions the core lists and their engine runners undo what the base rollback undid, keep what it kept, present the creating call's tokens to destroy.go, continue past a failed inverse step, return the first failure's error and record the same mutation entries?"
  - "Clone flow (internal/fabriccore/cloneflow.go, internal/fabricengine/cloneflow.go and clone.go): does every exit after the hub is created, failed reads and stops included, run the teardown with a non-nil cause and the creation token, do the three argument forms keep their refusal and read order, and are the result, the seed mark, AbandonSeededClone's token and the mutation entries as before?"
  - "Checkout flow (internal/fabriccore/checkout.go, internal/fabricengine/checkout.go): do the guards, switches, inverse list, error identity, regeneration exits and the handling of a detached records worktree or a failed refresh match the base?"
  - "Shared flow mechanics: do the new flows use runRule and the snapshot in a way that keeps outcome classes, lock release, read errors that are not transport failures and kept errors correct, and does any change to executor or shared types alter a verb moved earlier?"
  - "Pure rules moved from junction, scratchlink, unwire, gitexclude, warpexclude, junctionnames, add pre-flight, clone rules and hub workspace layout: does each engine caller still read in the same order, return read errors before the rule decides, and feed the rule facts that cannot silently default to the zero value? Compare each message and branch with the base."
  - "Pair-branch flow: do the reads stop at the first answering name, ask origin only where the base did, and keep the ambiguity error and the behaviour of every caller outside pairbranch.go?"
  - "Workspace builder seam: check the nil-builder behaviour, the Check-before-lock order and unwrapped text, lymWrittenInPrime, the beam-mark splice, settings fallbacks in internal/ideengine/workspacefile.go, and whether every process or test that needs a workspace file installs the builder."
  - "Dependency cuts and seams: do the files the answer key names drop internal/shedrun and internal/vscode, does internal/fabriccore keep its closed import set, and is an unsupplied run-records seam refused before any lock file or effect?"
  - "Test code against the added entry 'The restructure cuts fabric's test code': measure the line balance of the test code this part touches over the range, per package, and judge each new core table and moved or kept tier1 test against it and against the Test economy rubric items."
  - "Deleted and narrowed tests: for each deletion in the commit messages, does the named holder assert the same behaviour no looser, is each loosened assertion named by a Loosened-Check trailer with a measured cause, and does each moved verb with effects have a literal mutations-list test whose entries match the base behaviour?"
  - "Per-card mechanical checks: for every Delete and rename group in cards 1 to 11, is no caller, comment, doc, allowlist or PATTERN background still naming the removed symbol or its old file, and do fabriccore/doc.go, fabricengine/doc.go and pattern/ describe the code as the diff leaves it?"
  - "Merge commit 987bf7e01: does anything the parent tip brought in need the branch's moved or seamed code to follow it?"
---

Seed pass: no round has been judged yet.
The entries follow the plan's flows and seams, where the move can change read order, rollback or error identity without a compile failure,
and the test-code requirement the answer key adds.
