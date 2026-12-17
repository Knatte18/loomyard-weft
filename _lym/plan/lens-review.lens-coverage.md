```yaml
lens: coverage
outcome: reported
```

Task: coverage lens over the plan, judged against the decision record's decisions and acceptance criteria.

**1. BLOCKING: PATTERN changes / card 18. The plan states that its own gate refuses it.**
- The overview's `overview-headroom` decision says card 18 grows `PATTERN.md` past the headroom line. It leaves the shortening to a `changes` decision "the parent records", and the record holds no such decision.
- No card shortens another entry. All three declared PATTERN changes therefore sit on a card that fails `pattern-headroom` and `pattern-card-headroom`.
- The way forward is a question to the parent that is answered and recorded before the plan ends. A note in the plan does not settle it.
- Evidence: `PATTERN.md` is 15568 bytes by `wc -c`. `internal/pattern/headroom.go:28` refuses growth past the line. The record's `## PATTERN changes` declares three entries and shortens none.

**2. BLOCKING: card 14 against card 12. The own-user tests in `internal/farmlive` panic.**
- Card 14 folds two tests into flows over `farmserve.Run` inside the test process.
- Card 12 makes `servedLanguages` panic when no facts were handed in. Only `farmserve`'s own `TestMain` and `runFarm` call `UseLanguages`.
- Card 14's `testmain_test.go` is described as "the hermetic entry point" alone, and nothing says it hands in languages.
- An in-process `Run` reaches `servedLanguages` through the Hello and toolchain reads.
- The same options need the new `TempDir` and `Floors` fields. Card 14 does not mention them for these tests.
- Evidence: `internal/farmserve/provision.go:220` and `:388`; `internal/farmserve/ramroot.go:78`; the in-process `Run(ctx, opts)` in `TestAReleaseOfTheServersMachineInstallsOnTheMachineItServes`.

**3. MEDIUM: D3 and the Goal's Delivers. The boot id file's path is dropped without a recorded decision.**
- The record's Delivers for this part lists "plain start data for base dirs, settings, machine name, lym path and boot id file". D3 lists the boot id file's path among the facts handed in at start.
- The overview's `one-interface-here` decision defers it to the peer service part. The record defers only the hub facts reader, its stand-in and its contract half there.
- The plan's factual claim holds: the only reader is `internal/proc/proc_linux.go:58` (`BootID`), and no moving package calls it. The drop still needs the parent's recorded word.

**4. MEDIUM: D6 / card 17. The container's contents omit the files the forced command needs.**
- The card lists the root's contents as `/usr`, `/etc`, `/run/sshd`, the login user's home and `/var/lib/lymfarm/lym`.
- The wrapper script "executes the test binary", and the entry reads the policy file that `EntryFlags` names. Neither file is bound into the new root.
- Nothing says that `lymfarm`, a mapped subordinate id, can traverse to them. The module's run directories are mode 0700 (`lymnet/internal/tempdir/tempdir.go`, `openRoot`).
- As written, the `port` and `forward` assertions of `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` cannot pass.

**5. LOW: D3 / card 10. `Job` has no toolchain field.**
- D3 says a job goes in "as a tree, its commands and its toolchain", and the card's own opening repeats it.
- The listed fields give a toolchain program only inside `Prebuild`, which is nil for most jobs. Otherwise the toolchain arrives through `PATH` in each command's environment.
- The card should either carry the toolchain or state this mapping.

**6. LOW: D2 / card 9. The channel name does no work on the link.**
- D2 says a link carries consumer channels by name. In the plan `Name` is only logged and checked for duplicates, and dispatch is by `FrameType` number.
- Two later consumers must therefore agree on numbers "from 64 up", and no registry holds those numbers.

**7. LOW: D2 / card 16. The hub-side lease client leaves `gateslot`.**
- The Goal says "the CLI packages and gateslot's hub side staying in lym", and D2 says `internal/gateslot` stays in lym for the hub side.
- Card 16 moves `internal/gateslot/farmlease.go` to `lymnet/farmlisten/lease.go`. `pattern/PATTERN-gate-farm.md` describes `gateslot` as the package that "holds the lease and talks to the listener".
- The overview gives its reason in `lease-client-in-the-module`. The record does not license the move, so the parent should confirm it.

**8. LOW: acceptance criterion D6. The tier0 skip test does not show that the tests skip.**
- `TestTheSSHDTestsSkipWithAReasonTheFarmReruns` checks only that `sshdSkip` passes on the text its own fake lookup returned.
- It would still pass if `StartSSHD` never called `sshdSkip`, or if the skip line wrapped that text differently.
- The criterion is that "the sshd tests skip with a reason the farm reruns", so the test should drive the skip through the starter's entry. The expected literal should be the form `missingToolSkip` matches (`internal/gatecli/counters.go:89`).

**Tool calls**
- One grep and `cat` batch read the boot id users, `internal/pattern`'s headroom check, the size of `PATTERN.md`, `lymnet/spawn/spawn_test.go` and the skip patterns in `internal/gatecli/counters.go`. My context held none of these texts.
- One grep and `sed` batch read the callers of `servedLanguages` and the bodies of the two own-user release tests card 14 folds. My context held only summaries of them.
