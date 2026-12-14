---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed rule that the farm stays down until a newer release arrives has no way forward: a farm with no server running takes no push over farmwire, so no newer release can arrive. D4 instead has the farm drop the failed release and hold none, so its next start bootstraps the starting hub's build as for a farm without a release, skipping a refused build, and the first linked listener with a newer release pushes it; a start from a hub whose build is the refused one stops naming a newer signed deploy as the way forward. The bound that such a farm runs a non-release build until then is stated in D4."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed start that leaves a listener with active runs to drain and then starts a listener on the new binary cannot be carried out: the draining listener holds the hub's single listen address and forward (internal/farmlisten/run.go binds opts.Addr; internal/gatecli/pair.go:543-551 waits in awaitListenerDrain for that reason). D7 instead replaces a listener with no active run at once and, with active runs, returns without starting one, so the next gate call starts it. It also states that the listener records its binary identity as a new field and that a record without one counts as differing."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "Recording a run of the static lym's tree-sitter parse inside an older distribution's container needs a build and a container run that this round's write surface and process rules forbid. D2 now states that the recorded run reaches neither the tree-sitter parse nor another userland, so the claim is no stronger than its evidence, and a Review criterion requires the run (lym quarry toc on a mounted checkout inside an older userland's container), naming the command, image and output in the change description."
  - id: F12
    disposition: fixed-differently
    reason: "Refusing to sign whenever no farm is reachable, as proposed, would block every signed deploy with the farm off even when the release directory holds the last serial. D1 reads the farm's Hello serials only when the release directory holds no release, and refuses to sign only then, with no connected farm; it names the new state-record field the serials come from, which hubs' records the deploy reads, and lym gate farm pair as the step that starts the listener."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 1 fixer-report — discussion

Every finding's premise held against the code read:
`tools/deploy/main.go:292-297` skips an uninstalled plugin;
`internal/gatecli/farmssh.go` `renderFarmStartProgram` and `internal/gatecli/pair.go` `startScriptRun` rewrite and run the per-hub start script, which fetches on a differing build;
`internal/farmwire/messages.go` `Hello.BuildID` is the lymfarm hash, and `internal/farmserve/connection.go` `requestUpdate` is the farm's only source of a caller's build;
`internal/farmserve/update.go` `restorePrevious` runs `lymfarm.previous`;
the farm pairing carries no key field;
`startFarmListener` returns while a live listener matches;
`internal/selfexec/binary.go` resolves from `os.Executable`, and `tools/deploy` stamps `internal/buildinfo.Channel`;
`_bolt/design-tenting-na-without-landlock.md:9` names OSL46 as a Linux kernel older than 7.1.

## Changes

All in `_lym/discussion/decision-record.md` unless named.

- F1: D1 defines the plugin tree hash over a canonical listing (sorted path, mode, content hash, no mtime, uid or gid), computed the same way over the cache version directory; the verified-release definition covers the plugin, with an uninstalled plugin counting as matching. D6 leaves an uninstalled plugin out of the install condition and skips a step whose target already hashes to the manifest's value. The `lymrelease` criterion adds the skipped and once-mirrored trees.
- F2: D5 names the pre-change start script as a third swap path, which this build cannot change; the root-cause constraint names three paths; the migration constraint orders every paired machine onto this build before Neve's first signed deploy.
- F3: D4 has each listener report its verified release's serial and the farm offer to every listener whose machine holds no verified release of that serial, replacing the build-id test. The broad criterion adds the matching-lymfarm, differing-lym receiver.
- F4 (fixed differently, see frontmatter): D4 states what `lymfarm.previous` holds once the farm holds a release, and what happens when a release fails with no earlier one kept.
- F5: D4 states the repin frame over `farmwire`, the token-holding connection that may send it, the bound, and that a repin drops a release not verifying against the new pin and clears refused records. The broad criterion adds the repin.
- F6 (fixed differently, see frontmatter): D7 defines the replacing start as new.
- F7: D6 installs only from a production-stamped listener; D5's dev-build sentence matches.
- F8: D3 has a pin win over an own key, `key` refuse on a machine pinning another key, and states the remaining bound; the `machinecli` criterion adds the refusal.
- F9: D4's Hello carries refused serials and a listener pushes none of them, its down reason naming the refusal; the broad criterion adds it.
- F10: D2's rationale states OSL46 runs Linux older than 7.1; the Open risk keeps only its unread architecture.
- F11 (fixed differently, see frontmatter): D2's evidence is narrowed and a Review criterion added.
- F12 (fixed differently, see frontmatter): D1 states the way forward for a lost release directory.
- F13: a Review criterion for the `tools/deploy` package doc.
- F14: the dev-build Open risk is dropped; in `_lym/discussion/support-log.md` the ledger's Open for the parent line is dropped and the Turn 3 board-scope 1 line says the board entry settles it.

No test was added or changed, so no red-check applies.

## Gate repair

- pattern-change-over-cap: the `PATTERN-lym-release` rule text is shortened to 268 characters, under the 280 cap, with its meaning kept.
- citation-path-missing: D6 cited `internal/buildinfo.Channel` as a path; it now names the variable `Channel` in the package path `internal/buildinfo`.

## Self-check

Fork findings merged across lenses, then each given one disposition:

- fix-claims BLOCKING, fix-consistency MEDIUM, fix-way-forward MEDIUM (merged): the `lymfarm.previous` rule misses the old-frames migration — fixed: D4 removes a non-release previous when the farm first stores a release it already runs.
- fix-consistency MEDIUM: the Scope bullet and D5 heading promise an end to every non-release swap — fixed: the Scope bullet states the condition, and D5's heading names a farm that holds a release.
- fix-proposal MEDIUM, fix-way-forward MEDIUM, fix-consistency LOW (merged): D7's start both returns and starts a listener — fixed: the active-run branch returns without starting one, and the next gate call starts it.
- fix-claims MEDIUM, fix-way-forward LOW (merged): no recorded binary identity in the listener state — fixed: D7 names the field as new and a record without one as differing.
- fix-claims MEDIUM: the state record keeps no Hello serials and is per hub — fixed: D1 names the field as new and has the deploy read each farm-on hub's record.
- fix-consistency LOW: a pre-change farm's Hello on the first signed deploy — fixed: D1 counts it as connected with no serial.
- fix-way-forward LOW: the refusal to sign names no verb — fixed: it names `lym gate farm pair`.
- fix-consistency LOW: D1's garbled plugin sentence — fixed: rewritten as two clauses.
- fix-proposal MEDIUM: the migration ordering covers receiving machines only — fixed: every paired machine, linked or not, runs this build first.
- fix-proposal MEDIUM: the offer is resent to listeners that always decline — fixed: the offer carries only the manifest and signature, and a listener that installs fetches the rest.
- fix-proposal LOW: the broad test's receiver is unstamped — fixed: the criterion builds each listener's `lym` stamped production.
- fix-proposal LOW: the Hello's refused list grows without bound — fixed: it carries refused serials above the running one only.
- fix-claims LOW: D5's description of the old script omits the refused check — fixed.
- fix-claims LOW: `lym quarry toc` needs a repository — fixed: the criterion mounts a checkout and runs from it.
- fix-way-forward LOW: recovery after a failed release with no earlier one — fixed: the bootstrap skips a refused build, and the stop names a newer signed deploy as the way forward.

Every fork returned a report; none created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.
