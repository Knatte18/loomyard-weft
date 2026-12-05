---
verdict: BLOCKING
findings:
  - id: F10
    severity: BLOCKING
    class: design
    location: docs/research/platform/account-dir-trial-2026-12.md:319
    summary: "Section 5 still has no row for several config-directory paths that section 1 lists or that session 6's digest shows looked up under the launch flags, though an area process can write each of them under the recommended design. Section 1 lists `state/hybrid-settings.json`, `state/mcp-discover-verdicts.json`, `mcp-needs-auth-cache.json`, `policy-limits.json.stamp.json` and `.config.json`. `session-launch-flags-digest.tsv` shows every one of them but `state/mcp-discover-verdicts.json` looked up in `<account>`. The digest also shows `<account>/ide` (list and stat, 12 calls each, start and turn) and `<account>/dev-mods/<session>` (list), both missing from section 1 and section 5. `<config>/ide/` is a second lock-file directory beside `~/.claude/ide/`, which section 1 marks as read. The leaves-open list and the brief's list of open routes name none of these paths. Question 5 asks for an answer on every file from question 1, and the Aim asks for routes by which an area process can change what the next session loads."
    fix: "In `## 5. Each file under the recommended design`, add rows after the `projects/<project>/memory/MEMORY.md` row (line 319). (a) A row for `state/hybrid-settings.json`, `mcp-needs-auth-cache.json`, `policy-limits.json.stamp.json` and `.config.json` in the config directory. Replace or remove: `yes`. Loaded: `looked up, not read: session-launch-flags-digest.tsv shows each looked up under the flags and absent; not planted, so the load was not tried`. (b) A row for `state/mcp-discover-verdicts.json` in the config directory. Replace or remove: `yes`. Loaded: `looked up by sessions 1 to 5, not by session 6; not tried`. (c) A row for `ide/` in the config directory. Replace or remove: `yes`. Loaded: `looked up, not read: session 6 listed it under the flags and found it absent; an IDE lock file placed there was not tried`. (d) A row for `dev-mods/<session>` in the config directory with the same answers as (c), naming it as listed and absent. In section 1's first table, add `ide/` and `dev-mods/<session>` to the absent entries of the config directory row at line 113. Under `## What the design leaves open`, extend the `keybindings.json` and `themes/` item at line 372 so that it also names `ide/`, `dev-mods/`, `state/hybrid-settings.json`, `.config.json`, `mcp-needs-auth-cache.json` and `policy-limits.json.stamp.json` as looked up under the flags and not planted. Unverified: whether any of these paths changes what a session loads. The trial planted none of them, so each row says `not tried` and claims no load."
  - id: F11
    carries: F4
    severity: MEDIUM
    class: decision
    location: docs/research/platform/account-dir-trial-2026-12.md:62
    summary: The Cap says each trial binary runs twice. The session binary ran once per layout, and the recommended design rests on session 6 alone. Commit f7215605f took the first of the two options and added a sentence under `## Runs` (lines 62 and 63) saying so. The decision record holds no added entry that rules between the two options, so the choice remains the parent's.
    fix: "Leave the report as it stands and defer this finding to the run's parent, who chooses between two options. Option one: accept one run per layout, which the sentence at lines 62 and 63 already states, and record that ruling. Option two: allow a second run of the `launch-flags` layout beyond the six-session cap, whose output the report then compares with session 6."
prior:
  - id: F1
    status: resolved
    answer: "Rows (a) to (e) are in section 5 at lines 319 to 323. The fixer's `looked up, not read` wording for (a) and (b) matches the digest, which shows only a `stat` of each. The leaves-open list now covers the hub root above the worktree at lines 358 to 362. The config-directory paths that are still missing are not ones F1 named, and F10 raises them."
  - id: F2
    status: resolved
    answer: "The brief (lines 42 to 46) and the summary's paragraph under `## What the report finds` both say the design does not meet the Aim in full. No sentence in the report, the summary or the index entry claims that it does."
  - id: F3
    status: resolved
  - id: F4
    status: open
    answer: The record holds no added entry since the previous round, so the parent's ruling is still missing. F11 carries this finding.
  - id: F5
    status: resolved
    answer: "All four statements now say they were observed by hand and are not recorded in the data: lines 97 to 100, the `history.jsonl` row of section 3, the last row of session 6's table, and the summary's design decisions."
  - id: F6
    status: resolved
    answer: "Both headers match `buildTree` and `environment`. `buildTree` links `plugins` to `filepath.Join(t.shared, pluginsName)`, and `t.shared` defaults to `~/.claude`, which run.sh does not override. Only the restricted layouts grant that path read-only in `runRestricted`. `environment` sets no updater variable."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

### [BLOCKING] Section 5 has no row for config-directory paths that session 6 looked up under the flags

**Location:** `docs/research/platform/account-dir-trial-2026-12.md:319`

**Issue:** Question 5 asks, for every file from question 1, whether an area process can replace or remove it under the recommended design. Under that design the config directory stays writable with every right.

Section 1's config directory row (line 113) lists five absent files: `state/hybrid-settings.json`, `state/mcp-discover-verdicts.json`, `mcp-needs-auth-cache.json`, `policy-limits.json.stamp.json` and `.config.json`. Section 5 gives none of them a row.

`session-launch-flags-digest.tsv` shows session 6 looking up four of those five in `<account>` under the flags. The exception is `mcp-discover-verdicts.json`, which only sessions 1 to 5 looked up. The same digest shows `<account>/ide` listed and stat'ed 12 times each at start and turn, and `<account>/dev-mods/<session>` listed. Neither of those two appears in section 1 or section 5.

Section 1 tells the reader that IDE lock files come from `~/.claude/ide/` whatever `CLAUDE_CONFIG_DIR` says, and section 5 marks that path as unwritable. The digest shows the session also looks for an `ide/` directory in the writable config directory.

The leaves-open list covers `keybindings.json` and `themes/` as looked up and not planted, but none of these paths. The list of open routes in the brief does not cover them either.

The previous round's F1 rows did land. This is the same kind of gap at paths F1 did not name.

### [MEDIUM] Session binary ran once per layout against the Cap's two runs, still unruled

**Location:** `docs/research/platform/account-dir-trial-2026-12.md:62`

**Issue:** This finding carries F4. The report now states the one-run choice under `## Runs`. The decision record has no added entry that rules between one run per layout and a second `launch-flags` run, so the finding stays with the parent.

## Rejected

- The subject of commit `26dce3afd`, "no Landlock layout protects a Claude account directory, launch flags do", overstates the design as meeting the Aim. A commit message cannot be fixed in the diff, and the report, the summary and the index entry all state the limit. An incremental round takes no new finding below BLOCKING, so this one is not raised.
- Focus 1 asked whether the leaves-open list covers the hub root above a worktree. It does: line 358 names the directories above the worktree, the hub root first, and line 361 names `CLAUDE.md` and `.claude/skills/` in the hub root. The directories above the hub root lie under `$HOME`, which D6 makes unwritable.
- Focus 4: the D10 bullets name the plugin update path (line 333) and the user-setup reader (lines 340 and 341), and both match D10's text in the closed area's record. The figures quoted from the digests match the data files. I checked the 9 renames of `.claude.json` in session 1, the 11 `.storage-write.lock` refusals in sessions 2 and 3, the 36 `history.jsonl.lock` refusals in session 2, and the single refused `.last-complete-round` unlink in sessions 2 to 4.
