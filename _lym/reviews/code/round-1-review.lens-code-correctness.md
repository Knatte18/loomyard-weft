```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes against concrete inputs.

**The list**

- **`changeStop`**
  - A stray halt returns before `autorunStop` runs. Correct, since the operator fixes one halt and resumes.
  - With no stray, it falls through to `autorunStop`, as before.
- **`strayLymStop`, unwired seam or an anchor equal to the root**
  - `AnchorPath` is `root + "/."`: `Clean` makes it equal to the root, so the check is skipped. Correct.
  - With `ChangedPaths` nil it returns nil. Correct, and production wires every seam it reads (`landingdeps.go:222`, `:349`, `:356`).
- **`strayLymStop`, a read fails**
  - A `TaskHead`, `BranchPoint` or `ChangedPaths` error returns `fail`, and the driver steps the landing again. Correct.
  - An `Lstat` error other than not-exist returns `fail`. Correct.
  - A `parentHoldsWork` error halts with the owner reason, as `autorunStop` does. Correct.
- **`strayLymStop`, path `_lym/landing/summary.md` added on the branch, file present in the worktree**: halts, naming the quoted path. Correct.
- **`strstrayLymStop` is not a symbol; `strayLymStop`, path `_lym/x` added and committed, then `rm _lym/x` run without committing**
  - The path is in `ChangedPaths(base, head)`, but `Lstat` finds nothing, so it is skipped and the landing goes on with `_lym/x` still in the head commit.
  - **Wrong**: finding 1.
- **`strayLymStop`, path `_lym/x` the parent tracks, deleted on the branch with `git rm --cached` (left untracked), or `.lym/x` deleted from the branch but left as an ignored file**
  - `Lstat` finds the file, so the landing halts although the branch adds nothing.
  - The way forward's `git rm` fails, because the path is not tracked.
  - **Wrong**: finding 1.
- **`strayLymStop`, path `_lym/conf` the parent already tracks at the root, changed (not added) by the task**
  - It halts, and the message says "the change adds".
  - The goal speaks of a commit that adds a path. **Wrong for a modified path**: finding 1.
- **`strayLymStop`, path `_LYM/x` on Linux, a directory distinct from `_lym`**
  - `EqualFold` matches, so the landing halts on a directory that is not lym's.
  - Harmless on case-folding filesystems. Finding 4.
- **`strayLymStop`, path `_lymx/a`**: `Cut` gives `_lymx`, which does not match. Correct.
- **`strayLymStop` at its second call site (`finalize.go:688`)**: on a halt, `keepOutOfBatches` gives the entry the failed outcome first, as for autorun. Correct.
- **`Rows`**
  - The zero `StrayLymDirs` adds no row, so a hub whose anchor is its root renders the same table.
  - A set root adds the row last, and `openSteersWithWholeCommandRefusal` prefixes its steer. Correct.
- **`withStrayLymDirs`**
  - Anchor `/r/src/app`, root `/r`: stray is set. Anchor `/r/.`: none. Correct.
  - Only `NewRunner` calls it, and `NewBrokeredRunner` goes through `NewRunner`. The runner's `cfg` is never reassigned (`run.go:168` and `:192` are its only assignments), so relaunch, open and tent `Prepare` calls carry the stray. Correct.
- **Claude `renderShellGuard` and `denyJSON` with the stray row**
  - A root or anchor path holding `'` breaks the `echo '...'` hook command. One holding `"` or `\` breaks the JSON.
  - Nothing checks the stray row's texts at runtime: `init` and `checkTexts` see only the zero stray or a safe sample. **Wrong for such paths**: finding 3.
- **Codex `guardCommand`**: the steer goes through `posix.Quote`, so the shell is safe. Correct.
- **`strayLymDirsPattern`, `target`**
  - The redirect `> /root/_lym/x` matches.
  - `/root/_lymx` stays outside, since the bracket requires `/` or a breaker after the name.
  - `cat /root/_lym/x > /tmp/y` passes. Correct.
- **`strayLymDirsPattern`, `mkdir`, `tee`, `touch`, `truncate`**
  - `mkdir -p /root/_lym` matches. Correct.
  - `truncate -r /root/_lym/ref f` reads the file but is denied. A false deny: finding 4.
- **`strayLymDirsPattern`, `destination`**
  - `mv a /root/_lym/x` at the end of the payload, or before `&&`, matches.
  - `mv /root/_lym/x /tmp/y` passes. Correct.
  - These escape although the comment claims to match "such a path as its last word": finding 2.
    - `mv a /root/_lym/x 2>/dev/null`: the token after the destination is no separator.
    - `mv a /root/_lym/x # c`
    - `cp a "/root/_lym/my file"`: the space inside the quotes ends the match.
  - `ln -s /root/_lym/x` with one argument links into the cwd but is denied. False deny: finding 4.
- **`strayLymDirsPattern`, `-t` branch**
  - `cp -t /root/_lym a b` and `cp -t/root/_lym` match.
  - The clustered `cp -rt /root/_lym a` escapes. Finding 2.
- **`strayLymDirsPattern`, `dd of=/root/.lym/x`**: matches. Correct.

**Findings**

1. **MEDIUM, design**, `internal/landingshed/straylymdirs.go:60-73`
   - **Summary**: `strayLymStop` decides from the working tree (`os.Lstat`), not from the task head commit that lands. It does not tell an added path from a changed or deleted one.
   - **Effects**:
     - A root `_lym` file that was committed and then removed by a plain `rm` lands unhalted. The shell row lets that `rm` through, and Finalize checks for uncommitted paths only on a detached worktree (`finalize.go:423`).
     - A path deleted from the branch but left untracked or ignored halts, and the way forward's `git rm` then fails on it.
     - A modification to a root `_lym` path the parent already tracks halts, and the message says "adds".
   - **Fix**: test whether each path exists in the head tree, and halt only on a path that is absent at the base and present at the head.
   - **Evidence**: `straylymdirs.go:66`, `finalize.go:423`, `autorun.go:89`.
2. **LOW, design**, `internal/shellguard/straylymdirs.go:540-544`
   - **Summary**: `destination` requires the path to be followed by a separator or the end of the scope.
   - **Effects**: these escape, contradicting the doc comment's "such a path as its last word":
     - a redirect after the destination, as in `mv a /root/_lym/x 2>/dev/null`;
     - a trailing comment;
     - a quoted destination holding a space;
     - a clustered `-rt` flag.
   - **Evidence**: `straylymdirs.go:540` (the `destination` regex), `:545` (the `-t` alternative), `:521` (the comment).
3. **LOW, design**, `internal/shellguard/straylymdirs.go:497-500` with `claudeengine/settings.go:312` and `:460`
   - **Summary**: the stray row's steer embeds the root and anchor paths raw.
   - **Effects**:
     - A path holding `'` breaks Claude's `echo '…'` hook command.
     - A path holding `"` or `\` corrupts the deny JSON.
     - `checkTexts` and `init` only ever check the zero stray, so nothing refuses such a path at launch.
   - **Evidence**: `rows.go:932` (`init` with `StrayLymDirs{}`), and `denyJSON` interpolating the steer unescaped.
4. **NIT, design**, `internal/shellguard/straylymdirs.go:543-545`, `internal/landingshed/straylymdirs.go:60`
   - **False denies**:
     - `truncate -r <root>/_lym/ref f`, which only reads that file;
     - `ln -s <root>/_lym/x` with one argument, which links into the cwd;
     - `rsync <root>/_lym/` with one argument, which only lists.
   - **Wrong landing halt**: the landing check's `EqualFold` halts on `_LYM/…` on a case-sensitive filesystem, where that is not lym's directory.

Tool calls:
- I grepped `denyJSON`, the `cfg` assignments in `internal/shuttleengine`, and Finalize's dirty-path checks. My context lacked `denyJSON`'s escaping, whether the runner's `cfg` is ever reassigned, and whether Finalize requires a clean task worktree.

I created no throwaway repositories.
