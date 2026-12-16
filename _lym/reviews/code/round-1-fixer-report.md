---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review offered rows in the integration subtest or a table test of missingPackages in package farmserve; the fix is the table test TestMissingPackages in internal/farmserve/provision_test.go over testdata/dpkg/neve-status plus inline status texts, with MissingPackages exposed in export_test.go. Expected lists are literals from the fixture's stanzas (gcc provides c-compiler, git provides git-core, linux-image-7.0.0-14-generic is config-files and provides kvm-api-4)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The fix key said site not found and named a Control hook on the default net.Dialer. The site is Options.Dial's nil default, which Run built in serve.go; Run no longer builds it, and dialer.pass uses the new dialer.dialGuarded when Dial is nil, because the hook needs the pairing's pinned port, which only a dialer holds. barsRemote stays as the check for an injected Dial."
---

# Round 1 fixer-report

## Changes

Each finding is its own commit.

- **F1** `3dca38b6b`: `TestMissingPackages` in `internal/farmserve/provision_test.go`, with `MissingPackages` in `export_test.go`.
  Rows: a name an installed package has or provides is held; a `config-files` package holds neither its name nor what it provides;
  a lacking name comes back once in the order named; a `not-installed` package holds neither its name nor what it provides; a status file with no stanza lacks every name.
  No `Loosened-Check` trailer was added, since the commit moves no assertion and loosens none.
  Red-checked: removing the `fields[2] == "installed"` test in `missingPackages` made the rows for `config-files`, `not-installed` and the lacking-name order fail under `lym gate test --tier 0 ./internal/farmserve -- -run TestMissingPackages`.
  The no-stanza row still passes with that code broken, since it covers stanza parsing alone.
- **F2** `d13a9b4ba`: `Approve`, `Revoke` and `SetServing` in `internal/peerengine/record.go` call `writeSetupScript` before `writePolicy`.
  `renderSetupScript` reads only `next`, so a render or write failure leaves the policy untouched.
- **F3** `fd0d0c7d5`: `setForward` in `internal/farmlisten/forward.go` keeps the recorded port when the port argument is 0.
  The existing row `APortAskThatFailsIsTheCause` still holds, as no port was recorded before its ask, so no row was added.
- **F4** `be477ec6b`: `openLink` replaces a nil `cmd.Wait()` error with `the session ended before it gave a pairing`, and `askHubs` builds `the answer holds no hub list` when the answer decoded and holds no hub list.
- **F5** `c221523dc`: the `hubs` branch of `runLink` in `internal/peercli/link.go` lists only a short name that exactly one live hub holds.
- **F6** `e6ef21a50`: `dialer.dialGuarded` in `internal/farmserve/dial.go` dials with a `Control` hook that refuses a resolved loopback address other than the pinned port, and `pass` uses it when `Options.Dial` is nil.
  `serve.go` no longer sets a default `Dial`, and its doc says what nil does.
  New subtest `TheDefaultDialNeverConnectsToAnUnpinnedLoopbackPort` in `serve_test.go`: a listener on a free loopback port is named as `localhost.:<port>`, and it must accept no connection.
  Red-checked: with the hook's condition made false, the subtest failed with `the listener accepted a connection`.
- Self-check follow-ups: `f6bebb939` rewords the dial loop section of `internal/farmserve/doc.go`, and `8d63dd98c` makes the F6 subtest skip where `localhost.` does not resolve.

Every restore was checked with an empty `git diff` before the commits that followed.
Gate: `lym gate test --guards` over `./internal/farmserve ./internal/farmlisten ./internal/peerengine ./internal/peercli` passed before the commits, and over `./internal/farmserve` after the follow-ups.
`lym loom lint-comments --base f893022d35f57b39169bfec0b68b4e1101d31fef` reported ok both times.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `internal/farmserve/doc.go` dial loop text stale after F6: fixed (`f6bebb939`).
- fix-proposal, LOW, F2: the swap leaves the policy write failing after the script was written: disputed, every fix worse (see Disputed).
- fix-proposal, LOW, F3: a stale port stays after a failed ask: disputed, every fix worse (see Disputed).
- fix-proposal, LOW, F6: the new subtest passes vacuously where `localhost.` does not resolve: fixed (`8d63dd98c`), the subtest skips there.
- fix-proposal, LOW, F6: `pinnedPort` warns on every call with an unreadable policy: disputed, premise false (see Disputed).

## Disputed

- **F2 self-check finding, every fix worse:** two files cannot be replaced atomically together, so any order leaves one file ahead when the second write fails.
  Both writes are one temporary file and a rename (`internal/peerengine/policy.go:112`, `internal/peerengine/setup.go:120`).
  Rendering both texts first, as the review's alternative says, closes only a render failure, which the swap already closes (`writeSetupScript` renders before it writes, `setup.go:112`).
  Writing the policy last keeps the script ahead on a policy I/O failure; writing it first, as before, keeps the policy ahead on a render failure that is far likelier, so no order closes both.
- **F3 self-check finding, every fix worse:** `forwardCandidates` reads the port the record holds (`forward.go:213`), and a claim failure already records the port asked (`forward.go:122-125`), so a recorded port without a session behind it exists by design.
  The alternatives are erasing the port, which is the review's defect, or gating the candidate on `Forward.Up`, which hands no address while a session restarts between rounds.
  A farm that dials a re-pinned port fails the token handshake with `ErrProof` (`internal/farmserve/dial.go:313`).
- **F6 self-check finding on the warning repeat, premise false:** the repeat is not new.
  Before the fix, `barsRemote` called `barsLoopback`, and so `pinnedPort`, on every dial that reached a loopback address (`dial.go` at the commit before `e6ef21a50`), and `pass` calls it again for a loopback host name before the dial (`dial.go:198`).
  The hook adds the call only for a host name resolving to the loopback, in place of the `barsRemote` call it replaces.

## Deferred

None.

## Rulings

None.
