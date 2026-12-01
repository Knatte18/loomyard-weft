---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed test seeded the stored-entry and project-owner cases through UpsertTask and Save with owner_machine on a task. A task's recorded owner is ignored (its effective owner comes from its beam project or the prime), so the test seeds board.json with a beam project owned elsewhere and a member task, and gives the Board a ParentOf that maps the member to the project."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer-report, round 1

F4 is a `decision`-class finding held by the parent and is left out.

## What changed

- **F1** (`claudeengine/accountconfig.go`, `transcriptread.go`, `transcriptread_test.go`, change description): `retiredAccountConfigDirs` reads the `config_dir` of each entry of the machine file's retired `accounts` list, with a leading `~/` expanded against home, and `addAccountConfigDirs` hands each to the search.
  A retired key that is no list, or an entry that is no mapping, is skipped.
  Two `TestLocateSessions` rows pin an absolute and a `~/` directory.
  The change description's design bullet and its transcript-search bullet now state the new behaviour.
  Red-checked: with the retired directories not added, both rows fail with `LocateSessions() ids = []; want ["w.jsonl"]`.
- **F2** (`beamsetting.go`, `runprofile.go`, `boardengine/task.go`, `boardcli/runsettings.go`, `claudeengine/accountconfig.go`, `accountenv.go`, `accountverbs.go` and three claudeengine test files): `AccountKey`, `AccountDefault` and `AccountAuto` are declared once in `beamsetting`.
  `runprofile.AccountSettingKey`, `boardengine.AccountDefault`/`AccountAuto` and `claudeengine`'s `defaultAccountName`/`autoAccountName` are gone, and every use reads the `beamsetting` names.
  No import cycle: `beamsetting` imports nothing.
- **F3** (`boardcli/cli.go`): the upsert help lists the per-task keys as the base text did.
- **F5** (`boardengine/owners_test.go`): `TestBoard_EntryOwnedElsewhere` has three rows: a held entry owned elsewhere, a new entry whose payload names a project owned elsewhere, and a new entry with no project and no prime owner.
  Red-checked: with the project case of `EntryOwnedElsewhere` disabled, `ANewEntryReadsItsPayloadsProjectOwner` fails with `= false; want true`.
- **F6** (`boardcli/account_test.go`): two upsert rows, `1.5` and `true`, want the refusal texts and no stored task.
  Red-checked at tier 1: with the fraction check disabled, `TestCLI/Account/upsert_refuses_a_fraction` fails with `exit 0, want 1`.
  The `true` row was not red-checked separately.
- **F7** (`claudeengine/config_test.go`): the retired-keys subtest sets `registered_accounts.3={}` on the machine layer and wants account 3 held at its zero value.
  Not red-checked: the set is yamlengine's and configengine's behaviour, and no code of this change can be broken to make it fail.
- **F8** (change description): the blast radius reads `hub`; `lym loom validate-description` passes.
- **F9** (`claudeengine/config_test.go`): the "old list alone" row, flagged by its own `rewarns` field, rewrites the file with the pins added and wants a new warning naming both `--unset` keys.
  Red-checked: with the warning's cache key reduced to the path, the row fails with `log after the key set changed = ""`.
- **F10** (`shuttleengines/shuttleengines_test.go`): both messages say "under a registered numbered account".

Gate repair: the gate flagged two comment lines of 120 characters or more, in `owners_test.go` (F5) and `transcriptread.go` (F1).
It then flagged the `transcriptread.go` split as a wrapped break.
The `owners_test.go` comment is now two sentences, and the `transcriptread.go` comment holds one sentence per line.
The gate passes again.

Verify repair: the restored per-task keys of F3 pushed the upsert help to 2068 bytes, over the 2000-byte cap of `TestCLIForm_EveryCommand`.
The help keeps those keys and gains bytes back: the run_settings continuation lines are indented less, the `--body-file` note and the `front` line are shorter, and the example drops its brief.
The test passes at 2000 bytes or fewer.
The verify run also reported `internal/gatecli` killed by the memory guard (4195 MB over a 4096 MB limit) in `TestAKillAtTheCarriedSessionCapFailsTheShellAndIsReported`.
This round changes nothing in that package, so that failure is left undone and needs the parent's look.

Gate: tier 0 for `claudeengine`, `boardengine`, `boardcli`, `shuttleengines`, `runprofile` and `beamsetting` passes, and tier 1 `TestCLI` in `boardcli` passes.
The change description lies under `_lym`, which no commit covers.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW, a retired `accounts` key that is no list makes the search warn on every call: fixed in `accountconfig.go`, which now skips a non-list key and a non-mapping entry.
- fix-proposal, LOW, the re-warn check keyed on `wantAbsent`: fixed with a dedicated `rewarns` field on the row.

## Disputed

None.

## Deferred

None.

## Rulings

None.
