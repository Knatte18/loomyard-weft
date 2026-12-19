# Research: live trial of peer machines on Neve and Septim under WSL2

Adds a research report, `docs/research/peer-machines-live-trial.md`, and its index entry.
It records the first run of the peer-machines code on two real machines:
Neve (Kubuntu, sending) and Septim (Windows 11, serving from WSL2).
The fake-based tests prove the code paths; the trial checks the OS pieces they stand in for.
No code changes.

What the trial found:

- One tier 1 test run sent from Neve passed 47 of 47 tests on Septim, once Septim's approval of Neve named the hub.
  The first call was refused before it ran any test, so the call was made twice, past the planned one.
- A re-approve of a peer that names no hub prints a plain approval and warns of nothing.
  That Septim's first approval was such a re-approve is inferred from its output, not observed.
- The own-user start probe fails a native Linux machine:
  one of its two failing checks is WSL-only, and the other's way forward names only WSL settings.
  This is filed as a follow-up.
- There is no `lym version` verb.
- After a revoke on Septim, Neve's next call was refused, but for a release deploy, not for the revoke.
  A revoked peer's own refusal is still unproved on real machines.

Not exercised or not captured:

- Subordinate ids and the own-user tmpfs and home mask: Septim serves in farm-user mode,
  and Neve's own-user runner stopped at its start probe.
- The own-user start probe on Septim: not run, for the same farm-user reason, so none of its named checks is recorded.
- The restrictions of the forced commands and `permitlisten` lines in `authorized_keys`.
- OSL46, the planned second sender.
- Some command output, such as the names of the root steps taken; the report says which is missing.

To check by hand:

- Which machines the sshd drop-in claim covers, in the report's "Result" section:
  only a farm-user machine, here Septim, writes one.
- What the link coming up proves about the forced commands and `permitlisten` lines,
  in the report's "Result" section and step 1: it shows that the lines admit the link, not that they restrict it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
