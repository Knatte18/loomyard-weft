```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a goal point under the record's `## Goal`.

**Goal points, and the changes that build them** (the record has no `Added after Discussion` entries)

- **G1. The record is written at add only, never at resume, replay or relaunch.** Built by `identity.go` `writeStrandIdentityLocked` and the call before the launch at `strand.go:425`. No resume, replay or relaunch path calls it.
- **G2. The record is removed with the strand, beside `removeLaunchScripts`, including the dead-name reclaim.** Built at `strand.go:506` in `removeStrandLocked`. The reclaim reaches it through `removeStrandLocked` (`strand.go:259-292`).
- **G3. Records are filed as `<socket key>/<guid>` under a new `lymdirs` directory under `UserStateDir()`.** Built as `lymdirs.ReedIdentityDirName` and `StrandIdentityDir`, but filed as `<anchor hash>/<guid>`. The `Pattern-Departure: PATTERN-lym-files` trailer on abe22f33 explains the difference. PATTERN-lym-files says each directory of a worktree's state that a confined session must not reach holds one directory per anchor (`pattern/PATTERN-lym-files.md:87-90`), so the entry forbids the record's layout and the departure holds. No finding.
- **G4. Records are written by atomic rename under `withOpLock`.** Built: `state.WriteJSON` and `state.UpdateJSON` write atomically, and every caller is a `*Locked` path under the op lock.
- **G5. The binding is set in `launchStrandLocked`, only on a record this engine owns.** Built at `spawn.go:105-106` with `ownsIdentity`.
- **G6. The binding is cleared at reconcile's gone pane, `killStrandPanes`, the hold and a server rebirth.** Built at `reconcile.go:283`, `strand.go:845` and `hold.go:54`. The rebirth clear is `clearAllPaneBindingsLocked`, called from `lifecycle.go:689` and `:797` and from `generation.go:153`.
- **G7. `clearConflictingPaneBindings` leaves the record alone.** Built by leaving it unchanged; `doc.go` and `reconcile.go` state this.
- **G8. The panebin enforcement test names any new bind site.** No new `split-window` or `new-window` site was added, so nothing was owed.
- **G9. D5: the broker run directory is named in `lymdirs`.** Built as `lymdirs.BrokerRunDirName`.
- **G10. D8: with `shuttle.tenting` off, no D7 check runs.** Built by the early returns in `codeRunConfinement` (`tenter.go:125`), `reviveLine` (`:348`) and `launchWithTenter` (`:411`).
- **G11. No hubgeom import; creel's socket directory comes from `SocketDirName` and `CreelSocketRootName`.** Built in `tenterreach.go` `creelHubSocketDir`. The imports hold no hubgeom.
- **G12. The tmux socket directories come from exported resolvers over `socketfile.go`.** Built as `TmuxSocketDirs` and `ServerSocketPath`.
- **G13. The probe is a hidden `lym` verb in reedcli, run through tenting's check beside `probeScript`.** Built by `reedcli/socketprobe.go`, `tenting/sockets.go` and the shared `runCheck`.
- **G14. `RevivalWrap`'s signature stays, with no reedcli, battencli or areacli edit for it.** Built: the signature is unchanged. The reedcli edit is the probe verb only.
- **G15. The `lymdirs` package doc names both directories.** Built in `lymdirs/doc.go`.
- **G16. The guarded paths hold the identity, broker, both tmux, reed socket and creel hub socket directories.** Built in `tentGuards`, which replaces `guardedPaths`.
- **G17. The canary, listing and probe run at every launch, revival and code run outside a tent, and revival and code run pass their guarded paths.** Built through `checkStart` and `outsideTentGuards` in `codeRunConfinement` and `reviveLine`, and through `tentGuards` in `checkSessionStart`.
- **G18. The refusal names the path or socket and the `_tenter/` grant to narrow.** Built: `checkStart`'s reached-socket error names each path and `confinement.GrantsFile()`.
- **G19. No canary for a confinement resolved inside a tent.** Built: `tentGuards` and `outsideTentGuards` gate on `insideTent()`.

**Changes, and what they trace to**

- Identity record keeping (`identity.go`, the reedengine `doc.go` paragraph, `identity_test.go`): G1, G2, G4, G5, G6.
- `capPaneMemoryLocked` now returns the pane pid (`panememory.go`): forced by G5, since the binding needs the pid.
- `generation.go` and `lifecycle.go` switched to `clearAllPaneBindingsLocked`: G6.
- Orphan-record deletes on a failed launch or save (`strand.go` add, `AddStrandUnless`, `replace.go`): forced by G1/G2, mirroring `removeLaunchScripts`.
- `Down` deletes the identity directory (`lifecycle.go`) and pair teardown deletes it (`pairteardown/reedsession.go`): forced by the anchor layout under the departure trailer. PATTERN-lym-files requires pairteardown and reed's `Down` to delete each such anchor directory, and the trailer names both.
- `lymdirs` constants and doc: G3, G9, G15.
- `socketfile.go` resolvers: G12.
- `tenterreach.go`, plus the `tenter.go` rework (`checkStart` gains a guard and seams, `refusedStart`, the writable refusal for every start): G11, G16–G19.
- `tenting/sockets.go`, the `runShellCheck` → `runCheck` rename and stdout added to the non-zero-exit refusal text: G13. The rename and the stdout are forced by the lym-verb checker.
- `reedcli/cli.go` and `socketprobe.go`: G13.
- `PATTERN-lym-files.md` bullets: forced, since the rule document describes the new directories.
- Test edits in `fixture_test.go`, `tenter_test.go` and `tentcredentials_test.go`, and the new `tenterreach_test.go` and `sockets_test.go`: forced by the traced changes.
- `docs/research/run-time-savings-study.md` link fix (23345e94): **traces to none**.

**Findings**

1. **LOW, scope.** Location: `docs/research/run-time-savings-study.md:290`. Summary: the weaver-parallel-study link fix traces to no goal point, and no traced change forces it. Evidence: the diff piece `001-docs-research.diff` lines 9-10, and commit 23345e94, whose message names only the link. `git ls-tree` at base 764fd4141 shows only `docs/research/weaver-parallel-study.md` exists, so the link was broken at the base. `git log` shows base commit 764fd4141 is the last to touch the study before this branch. A landing link check may therefore have forced the fix; the handler judges whether that excuses it.

No goal point is left unbuilt.

Created no throwaway repositories.

Tool calls:
- `git ls-tree` and `git log` at the base for the research study and its link target: the manifest lacked whether the link was already broken at base, which decides if the edit is forced.
