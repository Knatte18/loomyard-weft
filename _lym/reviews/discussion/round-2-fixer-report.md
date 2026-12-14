---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed condition, that a machine holding a release key never installs, also stops a machine that holds a key and pins another key from installing, though D3 makes such a machine trust only the pinned key, as a receiver. The condition is instead that the trusted key is not the machine's own release key: a key-holding machine with no pin, the signer, never installs, and the D1 sentence on the pair-then-deploy way forward says so."
---

All changes are to `_lym/discussion/decision-record.md`.

## Changes

- **F1 (D1, tier 0 criterion):** the listing's mode is git's file mode, one of 100644, 100755 or 120000.
  The signer takes it from the tracked file's git mode.
  The receiver maps each file of the cache version directory to a mode: a symlink to 120000, an owner-executable regular file to 100755, any other to 100644.
  So no umask enters the hash.
  The tier 0 row now also checks a mirrored tree written under another umask.
- **F2 (D3, D6):** the pin moves to a file in a directory under `standalonestate.UserStateDir`, named by a `lymdirs` constant, beside the release directory.
  D6 puts the refused-serial record in the same directory.
  D3's Bound names the `tentGuards` refusal of a write grant to the per-user state directory instead of assuming a guard.
  The `PATTERN-lym-files` constraint line names no directory, so it is unchanged.
- **F3 (D1, D6, tier 0 criterion):** whether the plugin is installed is read from Claude Code's installed-plugins record, whose path `lymrelease` names through a constant, never as a literal in the record.
  A plugin the record names whose cache version directory is missing or differs does not match, so the next offer mirrors it again.
  D6's condition and step 2 refer to the record.
  The tier 0 row gains the case of a missing cache directory.
  I read the record's shape on Neve only (`~/.claude/plugins/installed_plugins.json`, keyed `ly@loomyard`, each entry with an `installPath`); its shape on another receiver is unverified.
- **F4 (D4, D5):** D4 now states four things:
  - a swapped start whose probes fail with no previous binary refuses and drops the release before it exits;
  - a start script whose probe of the installed release fails for a cause other than the machine, with no previous server, refuses and drops the release, then treats the farm as holding no release;
  - a fallback to the previous server makes the earlier release the stored one and refuses the failed one, or stops with a way forward when it cannot write that record;
  - `updater.connected` keeps the previous binary when it is an earlier release's `lymfarm`.

  D5's sentence on a farm holding a release defers to D4 for a failed probe.
- **F5 (D4):** `--repin` refuses in a tent through `hubgeom.RefuseHubDaemonInTent` whether or not a listener is live.
  A repin frame naming the key the farm already pins changes nothing.
  Only a repin to another key drops the stored release and clears the refused records.
  The bound sentence on any paired hub repinning stays.
- **F6 (D2, D6, Open risks):** I took choice (b), since Neve has no container tool.
  D6 step 1's probe also parses a Go source the binary carries through quarry's tree-sitter grammars, and fails unless it yields the expected table of contents.
  D2 says the probe guards the unobserved parse, and the Review criterion stays.
  Open risks gains a line for the unobserved parse and its guard.
- **F7 (D1, D6), fixed differently:** D6's install condition requires that the trusted key is not the machine's own release key.
  D1 says the pair-then-deploy listener only records the Hello serials, since the signer never installs an offered release.
  D1 already reads the Hello serials alone on the lost-directory path.

No test was added or changed, so no red check applies.
The changed file is a decision record and has no gate.

## Self-check

Self-check findings, each with its lens, severity and disposition:

- fix-consistency 1, MEDIUM: fixed.
  The start script that fails the installed release's probe with no previous server now records the failed release as refused and drops it before it bootstraps, so the bootstrap's skip of a refused build covers it.
- fix-consistency 2, MEDIUM: fixed.
  D6's hand-deploy sentence now names a receiving machine, and says the next signed deploy replaces a hand deploy on the signing machine.
- fix-consistency 3, LOW: fixed.
  The D6 condition now turns on the trusted key rather than on holding a key, so a machine that holds a key and pins another key installs as a receiver (see F7).
- fix-consistency 4, fix-proposal 1 and fix-way-forward 2, LOW, merged: fixed.
  The tier 1 criterion's second listener runs with credential and state directories of its own, holding only the pin and an installed-plugins record naming the plugin.
- fix-proposal 2, LOW: disputed, premise false.
  D4 already states that a release a start rolls back from "is dropped and its build and serial recorded as refused".
  That covers a release that served and later fails its start probe, and a higher serial clears the refusal (D4, D6).
- fix-way-forward 1, MEDIUM: fixed.
  D6's failed-probe down reason now names a way forward: a newer signed deploy whose `lym` passes the probe on that machine, until which its gate runs stay local (D5).
  The Open risks line says so too.
- fix-claims: no findings.

Every fork returned a report.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
