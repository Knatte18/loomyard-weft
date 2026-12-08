---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: consistency
    location: internal/areaengine/ruleset.go:70
    summary: The arbiter's ruling on the creel directory's write rule is only half carried out, since the code keeps the rule but _lym/landing/summary.md under Design decisions still calls it a little wider instead of stating its width
    fix: "Leave internal/areaengine/ruleset.go:70 as it is; the change is in _lym/landing/summary.md, under ## Design decisions, in the bullet **Access by name only.** Replace its line \"With no Landlock right in lym, two derived rows are a little wider than lym's removed ruleset gave:\" with \"With no Landlock right in lym, two derived rows grant more than lym's removed ruleset gave:\", and replace its first sub-bullet \"- the hub's creel socket directory takes `write` where it had only make-socket and remove-file;\" with \"- the area may make any regular file, directory, symbolic link or fifo in its hub's creel socket directory, where the removed ruleset allowed only make-socket and remove-file;\". Keep the `/dev/ptmx` sub-bullet and the closing `CheckWrites` line as they are."
prior:
  - id: F1
    status: resolved
    answer: area_test.go:871 now expects probeOK for a file write in the creel directory, and the comment at line 868 says the directory takes the daemon's socket and the files the area writes there; that agrees with tenter v0.1.0's write mask, 1<<16-2, which TestRuleset pins on the directory.
  - id: F2
    status: open
    answer: The ruling chose option (a). The code keeps the rule and F1's assertion, but the summary still says "a little wider" and was not changed in this round; carried as F1 of this round, class consistency.
  - id: F3
    status: resolved
    answer: hostInputs at internal/areacli/geometry.go:351 now lists p.grantsFile() beside p.areaFile().
  - id: F4
    status: resolved
    answer: The beam start help at internal/beamcli/cli.go:364 and the beamcli package doc no longer say the start refuses.
  - id: F5
    status: resolved
    answer: The change description's Merge danger section reads **Door:** one-way.
  - id: F6
    status: resolved
    answer: docs/overview.md, internal/areacli/doc.go and the ConfigAreaFromHost doc comment all say it refuses every other form but a write of the grant list.
  - id: F7
    status: resolved
    answer: TheGrantListIsSetFromAHostShellOutsideTheHub now runs a refused write with access [own] and checks that the grant extra still holds [read].
  - id: F8
    status: resolved
    answer: ShowPrintsTheGrantsAndTheirContract is gone, and the grant list subtest checks for the "contract" key in its lym area show output.
  - id: F9
    status: resolved
    answer: The fixer's account holds. hubOfWorktree in internal/areacli/hub.go passes a lymcwd.AnchorGateError through with only the area prefix, and keeps the worktree way forward for other resolve errors. lym area init now shares that helper.
  - id: F10
    status: resolved
    answer: grantsFileWayForward in internal/areaengine/grantsfile.go is now a var built from ConfigModule and GrantsKey.
---

### [MEDIUM] The creel directory's width is still described as a little wider

**Location:** `internal/areaengine/ruleset.go:70`; the text to change is in `_lym/landing/summary.md`, under Design decisions.

**Issue:**
The arbiter ruled on round 1's F2 with option (a).
Under that option the rule at `ruleset.go:70` stays, and the change description must state the rule's full width instead of calling it "a little wider".
The code side is done: the rule is unchanged, and `area_test.go:871` expects a file write in the creel directory to succeed.
The description side is not.
`_lym/landing/summary.md` still says "two derived rows are a little wider than lym's removed ruleset gave", and still says the creel directory "takes `write`".
It never says what that write allows.

What the rule allows, as tenter v0.1.0 builds it: `internal/grants/grants.go:22` maps `write` to `HandledAccess &^ AccessResolveUnix &^ AccessExecute`, which is bits 1 to 15 (`1<<16-2`).
On a directory rule nothing is stripped, so the area gets more than the removed make-socket and remove-file.
It may also make regular files, directories, symbolic links and fifos there, remove directories, rename across directories, and truncate.
Making char or block devices is in the mask too, but without CAP_MKNOD the kernel refuses it anyway.
The ruling's wording, which the fix proposes, describes this width accurately.

## Focus answers

- **Do the probes in `APaneWritesOnlyTheGrantedDirectories` agree with tenter v0.1.0 for the creel rule?**
  Yes.
  `ruleset.go:70` grants `write` on `geom.HubCreelDir` as a directory rule.
  That is `1<<16-2` (tenter `internal/grants/grants.go:22`, `internal/landlock/ruleset.go:6-24`), and `TestRuleset` pins exactly that on `/tmp/lym-1000/creel/lym-hub-0123abcd`.
  The bind probe needs make-socket (bit 9), and the file write needs make-regular-file (bit 8) and write-file (bit 1).
  Both rights are in the mask, so both `probeOK` expectations at `area_test.go:870-871` are right.
  The denied probes agree too.
  The other hub's creel directory falls under the `creel-approved-hubs` grant, which is connect only (bit 16), so a write answers EACCES.
  The temp root, home, config dir and host Go caches have no write rule.
  `go test` of `./internal/areaengine` through `lym gate test` passed (197 passed, 1 skipped), `TestRuleset` included.
  This review did not boot `TestArea` itself.
- **How wide is the creel rule against its stated intent, and does the summary say so?**
  The stated intent is the daemon making its socket there and removing a stale one, which needs only bits 5 and 9.
  The rule grants every non-execute, non-connect right; the list is under the finding above.
  The summary understates this, which is this round's one finding.
- **Can a write grant that passes `CheckWrites` let the area rewrite a host file its next start reads?**
  For this hub's own start, no case found.
  The start reads the area file and the grant list file, both now host inputs (`geometry.go:351`).
  It also reads the state dir, the hub registry under `HubDir`, the lym binary's directory, the toolchain, the `PATH` directories and the area file's exec rows, all inputs as well.
  The machine record is an input through the default `machine-record` read grant, since `hostInputs` adds every non-writing path grant.
  A write grant on any directory that holds one of these files refuses too (`within(input, grant)` in `startchecks.go:80`).
  Under the default config dir all of `~/.config` is a home dot entry anyway.

## Rejected

- Raising a gap for other hubs' area and grant list files was considered and not raised.
  With `XDG_CONFIG_HOME` outside the home directory, `hostInputs` lists only this hub's area and grant list files.
  So an operator-set write grant on another recorded hub's `area-<key>.grants.yaml` would pass `CheckWrites`.
  It is not raised because only the operator sets the grant, from a host shell.
  The area files of other hubs had the same exposure before this change, and an incremental round raises a new finding only at BLOCKING.
- Raising the literal `area` in `grantsWriteWayForward` and `configAreaWayForward` (`internal/areacli/configarea.go`) was considered and not raised.
  Round 1's F10 made the areaengine text use the `ConfigModule` constant, so these two strings are inconsistent with it.
  The strings predate this round's hunks and the inconsistency is not BLOCKING.
- `switchValue`'s new refusal text, "...and no other flag, beside a write of the grant list", reads awkwardly but is accurate.
