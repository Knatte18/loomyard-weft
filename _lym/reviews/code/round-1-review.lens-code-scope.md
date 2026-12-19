```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each diff change to the decisions and checked each decision for a change that builds it.

**Per change**

- **C1, new `docs/research/peer-machines-live-trial.md`**: traces to the Cap's "commits a report of what ran and what it recorded", and through it to every goal point below.
- **C2, the index entry in `docs/research/README.md` (diff lines 9–10)**: forced by C1. `docs/research/README.md:38-40` and `PATTERN-research-preamble` hold every listed report to an index entry, and a report left unlisted goes unchecked.
- No change traces to no decision. No `Pattern-Departure:` trailer is needed.

**Per decision**

- **G1, the OS pieces to prove** (subordinate ids, own-user tmpfs and home mask, sshd drop-in, forced commands and `permitlisten`, one served tier run): partly built by C1.
  - Report lines 52–56 say the ids and the mask were not exercised.
  - Lines 24–26 cover the drop-in and the tier run.
  - The forced commands and `permitlisten` lines are neither proved nor stated as not exercised. See finding 3.
- **G2, Machines/WSL2 checks plus Step 1** (mode, SSH port, each root step named, re-run until none, Septim's own-user probe checks): partly built. See finding 1.
- **G3, Step 2** (join on each side, what each lacks, the offer, the peer record each side holds): partly built. See finding 2.
- **G4, Step 3** (where it ran, time, result): built by report lines 74–86.
- **G5 plus `Added after Discussion: Step 4 revoke runs after all`**: built by report lines 88–99. The refusal is recorded, and line 98 says the revoke's own refusal is unproved.
- **`Added after Discussion: Step 4 revoke dropped`**: superseded, so it needs no change. None is made, which is correct.
- **G6, OSL46 as second sender**: line 20 states it was not tried, under the cap. Built.
- **G7, the Cap** (one gate call per step, no repeats): Step 3 made two gate calls. See finding 4.

**Findings**

1. **BLOCKING · scope · `docs/research/peer-machines-live-trial.md:45-56`**: Step 1 and the WSL2 checks leave items the entry says to record unrecorded, and do not say they were not run or not captured.
   - The Septim row says only "the root steps it named" and never names them.
   - The Neve row does not say which root steps were named, or whether `lym peer start` was re-run until it named none.
   - Septim's own-user start probe and each of its named checks are not recorded. Lines 54–55 imply it never ran but do not say so.
   - Line 41 says `uname -r` and `lym machine` stood in for `lym version`, but records no output from them or from `lym machine start`.
   - Evidence: the board entry's Steps 1 and Machines/Septim (decision-record.md:15-16, 23-26), and diff lines 66–75.
2. **BLOCKING · scope · `docs/research/peer-machines-live-trial.md:52-72`**: Step 2 leaves three items unrecorded and does not say they were not run or not captured.
   - Only Neve's `lym peer join septim` is recorded. Septim's `lym peer join neve` and what it says each side lacks are missing.
   - The offer is not recorded beyond fault 2's "named no host" (line 34). The report does not say which side ran `lym peer offer` or what its offer held.
   - Septim's peer record is only "listed `neve`", with no slots, hubs, link or mail state, while Neve's record is given in full.
   - Evidence: decision-record.md:27-29, and diff lines 71–72 and 89–91.
3. **MEDIUM · scope · `docs/research/peer-machines-live-trial.md:24-26`**: the entry names the forced commands and `permitlisten` lines in `authorized_keys` as pieces to prove. The report shows only that the link came up, which does not show that those lines restrict anything. It neither records a check of them nor states, as lines 54–56 do for the ids and the mask, that they were not exercised. Evidence: decision-record.md:5-7, diff line 45.
4. **LOW · scope · `docs/research/peer-machines-live-trial.md:76-82`**: the Cap allows one gate call per step and no repeats, but Step 3 made two calls, at 10:14:37Z and 10:16:03Z. The report records both but never says the cap was crossed or why. Evidence: decision-record.md:37, diff lines 97 and 101.

I made no tool calls; my inherited context held everything this lens needed. I created no throwaway repositories.
