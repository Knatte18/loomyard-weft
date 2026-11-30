```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (F2, F3; F4 was reworded, so it is outside this lens).

**LOW** — `contracts/stencils/burler/burler-step-fix.md:54-56` (F3's proposed text). The new sentence assigns `fixed-differently` to any `fix` key with a messaging part and some other change. That conflicts with the ordered disposition rule above it.
- **False premise:** take a `fix` of "change X, and ask the parent to record Y" whose premise the code disproves. Lines 33-36 make that `disputed`, but the new text says "make the rest of its change and give the finding the disposition `fixed-differently`".
- **Rest cannot be made in full:** if the remaining change needs to leave the write surface in part, lines 39 and 45 make the finding `deferred`. The new text defers only when "none of whose change you could make", so a partly made change reads as `fixed-differently`.
- **Why it matters:** `internal/shedadapters/bouncerverify.go` (`fixedBlockingFindings`) treats a BLOCKING `fixed-differently` as a claimed fix and sends it to the verifier. It is not listed as deferred.
- **Possible wording:** the dropped part alone makes a finding that would otherwise be `fixed` into `fixed-differently`, and `disputed` and `deferred` still apply to the rest.

F2: no findings. The commit's `git log` output shows the `Root-Cause:` line parsed as a trailer.

Tool calls (2 of 6):
- `grep` for `fixed-differently` consumers: my context had no code showing what reads the disposition.
- `sed` read of `internal/shedadapters/bouncerverify.go` lines 140-215: my context did not hold how the Bouncer treats a `fixed-differently` BLOCKING finding.
