---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/platform/account-dir-trial-2026-12.md:289
    summary: "Section 5 leaves out files a session loads that the area can still write under the recommended design. Session 6, under the flags, still looked up `<config>/projects/<project-slug>/memory/MEMORY.md`, `CLAUDE.md` and `.claude/` in every directory above the working directory, and `plugins/installed_plugins.json` and `known_marketplaces.json` in the writable config directory. Question 5 asks for an answer on every file from question 1."
    fix: "In section 5's table, add one row each for: (a) `projects/<project>/memory/MEMORY.md` in the config directory. Replace or remove: yes. Loaded: yes, by the evidence: session 6's digest shows `stat` of it at start under the flags (`session-launch-flags-digest.tsv`), and it was not planted, so not tried. (b) `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `.mcp.json` and `.claude/` in each directory above the working directory. Session 6's digest shows these looked up under the flags (`<work>/.claude/skills`, `/tmp/CLAUDE.md` and others). A worktree's parent is the hub root, which D6 makes writable, so the answer is yes, and yes. (c) `projects/<project>/<session>.jsonl` and the other session state a resumed session reads back: yes; not tried. (d) `plugins/installed_plugins.json` and `plugins/known_marketplaces.json` in the config directory: yes. Session 6 read both under the flags; whether they change what loads without an `enabledPlugins` was not tried. (e) The home-directory paths of section 1 (`~/.claude/ide/`, `~/.claude/remote`, `~/.claude/state/…`, `~/.config/anthropic/`) and each local marketplace's `.claude-plugin/marketplace.json`: no, since the area writes no part of `$HOME` (D6) and reads the marketplace path only (D2). Add (a), (b) and (c) as items of `## What the design leaves open`, beside the worktree item. Change that item so it covers the hub root above the worktree too, not the worktree alone."
  - id: F2
    severity: MEDIUM
    class: consistency
    location: docs/research/platform/account-dir-trial-2026-12.md:42
    summary: "The brief, the change description and the commit message say the launch-flag design 'works'. The Aim's bar is that no area process can change what the next session loads. The report's own section 5 marks the `.claude.json` keys other than MCP servers as still loaded, its leaves-open list keeps the worktree and run settings open, and F1's routes stay open too. The evidence is one unrepeated session under no Landlock restriction."
    fix: "In `## Answer in brief`, replace `What does work is to stop loading from the directory.` with a sentence saying the design stops every kind of planted file the trial tried, in one session run once and under no Landlock restriction. Add that it does not meet the Aim in full, since an area process can still change what the next session loads through the `.claude.json` keys, the memory and parent-directory files of F1, the worktree's `.claude/` files and the run's `--settings` file. Make the same change to the last bullet of `## What the report finds` and the paragraph under it in `_lym/landing/summary.md`."
  - id: F3
    severity: MEDIUM
    class: consistency
    location: docs/research/platform/account-dir-trial-2026-12.md:317
    summary: "The list of differences from D10 leaves out two that the design brings. Under D10, a plugin update reaches the area's copy through Claude Code's own update from the marketplace; under the design, plugins come from a read-only copy that `lym area start` fills, so an update arrives only at the next start. D10 also says every lym reader of the config directory, the user-setup source in claudeengine among them, resolves that directory; under the design, the settings, memory and plugins a session loads come from the read-only directory instead."
    fix: "In `## Differences from the closed area's decision record`, extend the D10 plugin bullet with a sentence saying that a plugin update reaches the area at its next `lym area start`, not through Claude Code's own update from the marketplace as D10 has it. Add a bullet saying that D10 has every lym reader of the config directory, the user-setup source among them, resolve that directory. Under the design, the user-setup source reads the operator's settings, memory and plugins from the read-only directory the launch names."
  - id: F4
    severity: MEDIUM
    class: decision
    location: docs/research/platform/account-dir-trial-2026-12.md:58
    summary: "The Cap says each trial binary runs twice. The session binary ran once per layout, and the session budget went to two layouts beyond those first listed. The recommended design rests on session 6 alone. The Cap's own six-session limit and its rule of two runs per binary cannot both hold for six layouts, and no recorded decision says which one gives way."
    fix: "Leave the report as it stands and defer this finding to the run's parent, who chooses between two options. Accept one run per layout, and the report adds a sentence under `## Runs` saying the session binary ran once, against the Cap's two runs, so that the six sessions could cover six layouts. Or allow a second run of the `launch-flags` layout beyond the six-session cap, whose output the report then compares with session 6."
  - id: F5
    severity: MEDIUM
    class: consistency
    location: docs/research/platform/account-dir-trial-2026-12.md:90
    summary: "Load-bearing statements have no committed evidence. The renewal save and the id save calling one store function, `mutate`, in the bundled source is what makes the id save stand in for a token renewal. So are the three real login files created at the second their token was issued. Two smaller claims rest on unrecorded data as well: `history.jsonl` stayed empty in session 2, and session 6's skill list held the two named plugins' skills alone. strace's `%file` class records no write sizes, and no transcript is committed."
    fix: "Either commit the evidence as a data file under `docs/research/platform/account-dir-trials/data/`, such as `login-store.txt`, cite it from the paragraph at line 90, from line 160 and from line 260, and redact paths and ids as the digests do. Take its content from the bundled-source lines that show the save and the renewal calling `mutate`, from the stat birth and change times of the three login files against their `expiresAt`, from the size of session 2's `history.jsonl` and from session 6's skill list. Or reword each of those four statements to say it was observed by hand and is not recorded in the data. Unverified: the bundled source and the three login files were not readable in this review."
  - id: F6
    severity: MEDIUM
    class: design
    location: docs/research/platform/account-dir-trials/session/main.go:332
    summary: "Every layout links `plugins` to the operator's real `~/.claude/plugins`. The unrestricted layouts (baseline, managed, launch-flags) write through that link: the baseline digest shows `.last-complete-round` created and removed under `plugins/synced/`, `unlink` of `.orphaned_at` in the real plugin cache, and `mkdir` of `plugins/data/`. Session 6 left a directory there. The program also leaves Claude Code's auto-updater on, and the baseline digest shows it reaching `~/.local/share/claude/versions/2.1.337` and `~/.local/bin`. Neither the header nor run.sh says a run may change the operator's shared plugin state or installed version."
    fix: "Data already measured with this code stays valid only if the code stays the same, so change only the comments. In the header comment of `session/main.go`, after the sentence `It works in its working directory, never in the operator's own account directory.`, add sentences saying that every layout links `plugins` to the operator's `~/.claude/plugins`. Under baseline, managed and launch-flags the session writes there, under `synced/` and `data/` and possibly the plugin cache. The program leaves Claude Code's auto-updater on, so a run can update the installed version. Add the same warning to the header of `run.sh`. Unverified: whether Claude Code honours a variable that turns its updater off, which would need a new run to show."
  - id: F7
    severity: LOW
    class: design
    location: docs/research/platform/account-dir-trials/session/main.go:511
    summary: "The cleanup of the copied login has gaps. `fail` calls `os.Exit`, which skips `defer t.removeLogin()`. A signal ends the launcher and `run.sh` without removing anything. `run.sh` removes only `.credentials.json`, never the copied `.claude.json`. Neither removes the `backups/.claude.json.backup.<hex>` copy that Claude Code makes at every start, which holds the account's `oauthAccount`. The headers of both files say the copied login is removed when the session has ended."
    fix: "In `run.sh`, turn the `rm -f` after the session into a function that also removes `$dir/account/.claude.json`, `$dir/state/.claude.json`, `$dir/account/backups` and `$dir/state/backups`. Call it after the session, and from a `trap` on `INT` and `TERM` set before the session starts. In `session/main.go`, make `removeLogin` also remove the `backups` directory under `t.writtenRoot()`. In both headers, change the sentence on removal to say the copied login and account file are removed by `run.sh` when the session ends or is stopped."
  - id: F8
    severity: LOW
    class: design
    location: docs/research/platform/account-dir-trials/session/main.go:264
    summary: "A run that never measured looks like a measured refusal. When the restricted role fails, for example on a rule path or `restrict`, its message goes only to the pty, which is the uncommitted `pane.raw`. The launcher then prints `killed: ...` and goes on to print `content changed: false` for the login file, the same line a refused save gives. `parseTrace` also never checks `scanner.Err()`, so a read error leaves a partial digest with no sign."
    fix: "In `runLauncher`, right after the `session:` line, print `session: no measurement; the session was killed` and return without printing the `loaded:`, file and digest lines when `run.end` starts with `killed`. In `parseTrace`, after the scan loop, print `trace: <error>` through `describe` when `scanner.Err()` is not nil."
  - id: F9
    severity: LOW
    class: consistency
    location: docs/research/platform/account-dir-trial-2026-12.md:82
    summary: "The report says every session's report lists one refused read, of `/proc/<pid>/environ`, refused with Landlock or without. Only the three unrestricted sessions' reports list it. `session-subpaths.txt`, `session-readonly-root.txt` and `session-lock-root.txt` list no `/proc` refusal."
    fix: "Replace lines 82 and 83 with a statement that sessions 1, 5 and 6 each list one refused read, of `/proc/<pid>/environ` of other users' processes, which ordinary file permissions refuse, and that the restricted sessions 2 to 4 list none."
---

### [BLOCKING] Section 5 leaves out loaded files the area can still write under the design

**Location:** docs/research/platform/account-dir-trial-2026-12.md:289

**Issue:** Question 5 asks, for each file from question 1, whether an area process can replace or remove it under the recommended design.
Section 5 answers for the files the trial planted, and has no row for several files the committed digests show a session looking up under the flags.
`session-launch-flags-digest.tsv` holds `<account>/projects/<project-slug>/memory/MEMORY.md stat ENOENT start 2`, so the auto-memory file in the writable config directory is still looked up under `--setting-sources project,local`.
It also holds lookups of `CLAUDE.md`, `CLAUDE.local.md` and `.claude/{skills,agents,commands}` in `<work>`, `/tmp` and `/`, the directories above the working directory.
In lym, the parent of a worktree is the hub root, which D6 makes writable inside the area, so an agent that writes `<hub>/CLAUDE.md` or `<hub>/.claude/skills/` reaches every later session in every worktree.
The leaves-open list names the worktree's own files only.
The same digest shows `plugins/installed_plugins.json` (read 10 times) and `plugins/known_marketplaces.json` (read 14 times) in the writable config directory.
The transcripts under `projects/`, which a resumed session reads back, get no row either.
The home-directory paths and the local marketplace manifests of section 1 have no answer, though D6 and D2 settle them as unwritable.
Each of these is one enumeration gap in section 5, filed once.

### [MEDIUM] The brief says the design works where the Aim's bar is not met

**Location:** docs/research/platform/account-dir-trial-2026-12.md:42

**Issue:** The Aim asks for a layout under which no area process can change what the next session loads.
The brief says "What does work is to stop loading from the directory", and the change description and the commit message repeat it.
The report's own section 5 marks the other keys of `.claude.json` as loaded and replaceable.
The leaves-open list keeps the worktree's `.claude/` files and the run's `--settings` file open, and F1 adds the auto-memory and parent-directory routes.
The design rests on session 6 alone: one run, never repeated, never combined with Landlock.
The later sections state each limit, so the fault is the brief and the summary saying more than the body.

### [MEDIUM] The D10 difference list misses the plugin update path and the user-setup reader

**Location:** docs/research/platform/account-dir-trial-2026-12.md:317

**Issue:** The Aim asks the report to name every difference from D10.
D10, read with `lym board get closed-area --record`, says a plugin update reaches the area's copy as Claude Code's own update does from the marketplace.
The design fills a read-only plugin directory at `lym area start`, so updates arrive only at a start.
D10 also says every lym reader of the config directory, the user-setup source in `internal/shuttleengine/claudeengine` among them, resolves that directory.
Under the design, the settings, memory and plugins a session loads live in the read-only directory, so that reader's source moves too.
The list states the other differences correctly: the bound, plugins installed in the area, the launch line, the login, D6's grants, the `.in_use/` constraint and issue #356.

### [MEDIUM] The session binary ran once per layout against the Cap's two runs

**Location:** docs/research/platform/account-dir-trial-2026-12.md:58

**Issue:** The Cap allows at most six real sessions and asks every trial binary to run twice.
The writer gave each of six layouts one session.
Two of those layouts, `lock-root` and `launch-flags`, go beyond those first listed, which question 4 permits.
The grant set trial did run twice, and its two outputs match.
The recommended design rests on one session, and the Cap's two rules conflict for six layouts.
Which rule gives way is the parent's call.

### [MEDIUM] Load-bearing statements with no committed evidence

**Location:** docs/research/platform/account-dir-trial-2026-12.md:90

**Issue:** "Login save" in the report means the account-id save.
That stands in for a token renewal only through two claims, and nothing under `data/` records either of them.
One is that the bundled source sends both through one store function, `mutate`.
The other is that three real login files were created at the second their token was issued.
Two smaller claims have the same gap.
`history.jsonl` "stayed empty" in session 2: the digest shows only `create ok`, and `trace=%file` records no write sizes.
Session 6's skill list "holds the two named plugins' skills alone": no transcript is committed.

### [MEDIUM] The trial writes the operator's real plugin directory and leaves the updater on

**Location:** docs/research/platform/account-dir-trials/session/main.go:332

**Issue:** `buildTree` links `plugins` to `filepath.Join(t.shared, pluginsName)`, and `t.shared` defaults to `~/.claude`.
The baseline, managed and launch-flags layouts run unrestricted, so the session writes through that link.
The baseline digest shows `.last-complete-round` created and removed under `plugins/synced/`, `unlink` of `.orphaned_at` in six plugin cache directories, and `mkdir` under `plugins/data/`.
Session 6 left `plugins/data/scribe-inline`, and the report says it was removed by hand.
The environment leaves Claude Code's updater on, and the baseline digest shows it reaching `~/.local/share/claude/versions/2.1.337` and `~/.local/bin`.
A newer release at run time would change the operator's installed version and break the Cap's one-version rule.
The header says the program never works in the operator's own account directory, and says nothing of the shared directory every account links into.

### [LOW] Gaps in the cleanup of the copied login

**Location:** docs/research/platform/account-dir-trials/session/main.go:511

**Issue:** `fail` exits through `os.Exit`, so `defer t.removeLogin()` at line 254 runs only on the normal return.
`run.sh` covers the credentials file on a failure, but neither file handles `INT` or `TERM`, so a stopped run leaves the login copy in `/tmp`.
The copied `.claude.json` is never removed by `run.sh`.
The `backups/.claude.json.backup.<hex>` copy that Claude Code writes at every start is removed by neither file.
The directories are mode 0700 under `/tmp`, which keeps this low.

### [LOW] A killed or unreadable run prints like a measured result

**Location:** docs/research/platform/account-dir-trials/session/main.go:264

**Issue:** The restricted role's `fail` writes to stdout, which is the pseudo-terminal, so its reason reaches only `out/pane.raw`.
After `kill`, `runLauncher` still prints `loaded: ... false` and `credentials file: content changed: false`, the line a Landlock refusal also gives.
The `killed:` text on the `session:` line is the only sign.
`parseTrace` ignores `scanner.Err()`, so a read error leaves a partial digest and refusal count with no mark.

### [LOW] The /proc environ statement does not hold for the restricted sessions

**Location:** docs/research/platform/account-dir-trial-2026-12.md:82

**Issue:** The report says every session's report lists one refused read of `/proc/<pid>/environ`.
`session-baseline.txt`, `session-managed.txt` and `session-launch-flags.txt` list it.
The refusal lists of `session-subpaths.txt`, `session-readonly-root.txt` and `session-lock-root.txt` hold no `/proc` entry.

## Rejected

- The Landlock conclusion holds.
  The save needs the rights to make a regular file and remove a file on the config directory, and those rights replace the `settings.json` link and remove the `plugins` link.
  A Landlock rule on a file grants only file rights, so no per-file grant separates the two.
  The seven sets in `grants/main.go` grant what the report's table says, and `grants-run1.txt` and `grants-run2.txt` are identical with every outcome as expected.
- Sections 2 to 4 agree with the digests: nine `.claude.json` renames, the `.storage-write.lock` and temporary-file steps, 11 lock tries in sessions 2 and 3, 36 history lock tries, and the lock-root temporary file refused.
  So do the session 5 and session 6 tables, against the session reports and digests.
- Redaction: no token, account or organisation id, email address or `/home/<user>` path appears under `data/`.
  The plugin and marketplace names left in the data are already named in the repository, or are the operator's own tools.
- Preambles: the new report's preamble and its index entry follow `PATTERN-research-preamble`.
  The earlier report changes only its `outcome`, its status stays `open`, and the index outcome opens with `open`.
- Both programs compile with `go build` on their file paths, `run.sh` passes `sh -n`, and the header comments follow the style of the earlier `landlock-trials` programs.
- The merge danger of `two-way` and `docs` fits a diff that changes only docs and standalone programs.
