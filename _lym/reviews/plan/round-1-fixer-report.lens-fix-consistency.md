```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the plan edits.

**Findings**

1. **MEDIUM** — card 6 `HostConcludeRefusal(record MergeRecord, mergeHeads []string)`, and card 8's `runMergeConclude`, which surfaces it.
   - The signature cannot produce the refusal the card promises.
   - Card 6 says it carries "`HostMergeRecordRefusal`'s host-shell way forward". That is `git reset --hard <own tip>`, with the tip taken from `HostMergeFacts`, and the card says the refusal trusts nothing of the record.
   - `HostConcludeRefusal` gets no own tip. It needs a tip parameter or `HostMergeFacts`.

2. **MEDIUM** — card 12, "records sync" bullet and "Confined git".
   - Unconfined git still reads the code worktree and its index during the host reset.
   - The sync goes through `Fabric.commit`. With no merge record, it calls `readForeignProbes`, which runs `f.code.MergeHeadPresent()` and `f.code.ConflictedFiles()`, and then reads the code HEAD for the `Warp-SHA` trailer.
   - Card 12 sets only `UseHostRecords`, which leaves `f.code` unconfined. Only card 8's `host` field swaps in the confined handle.
   - F2's premise covered "PlanReset and the steps after the reset", but the new text bounds confinement to "every git child of the plan".
   - This also disagrees with the overview's "`HostGit` holds the confined handle for every read and write of the worktree and its index".

3. **MEDIUM** — card 12, "The records push … its own bookkeeping files are not opened no-follow".
   - This contradicts card 8's "D7 has a host run follow no link there" and the new overview bullet on D7's no-follow rule.
   - `PushPairAnchored` calls `ensureWeftLockDirAt`, which rewrites `info/exclude` and takes a following lock. That is the same access F1 flagged and card 8 closed.
   - The stated ground, "as D10 leaves it", is D10's sentence about the records side of a merge. It says nothing about the reset, and no record entry declares this exemption from D7.

4. **LOW** — card 5, "`fabricengine` (card 7) answers it too when a wrapped git exits `RefusedExitStatus`, tenter's refusal of a config directory not approved".
   - This is stale. Card 7 now catches an unapproved policy with `CheckLine` at open.
   - Under the freeze, a 125 comes back as `*gitexec.FreezeRefusedError` (cards 2 and 7), not as `HostGitRefusal`.

5. **LOW** — card 7, `OpenHostGit`'s new `CheckLine` refusal.
   - It returns after the stage directory and its `.lock` have been made.
   - No caller gets a handle to `Close`, and the card does not say the directory is removed. D7 has the host remove it "on every path it returns by".

I found no stale `tenterkit` or `merged` references in the plan cards.

Extra tool calls:
- One grep over the plan cards for `tenterkit`, `merged`, `HostRecords` and `SweepHostStageDirs`, because cards 1, 9, 15 and 16 were not in my context.

I created no throwaway repositories.
