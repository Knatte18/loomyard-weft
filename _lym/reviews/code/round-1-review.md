---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/shellwords.go:421
    summary: "Checking only the line that opens a here-document misses a shell that runs its body from another line, so a git mutation in such a body goes unread where the old splitter caught it"
    fix: "In splitShellSegments (shellwords.go:416-425), stop limiting the shell-code check to segments[lineStart:]. Skip a body only when no segment of the whole command may run shell code, by calling mayRunShellCode over every segment of cmd. One way is a pre-pass that splits cmd as today, then a second split that skips bodies only if mayRunShellCode(allSegments) is false. A narrower rule must still cover three cases: a runner on an earlier line of the same loop or group (`while read l; do\\n eval \"$l\"\\ndone <<'E'`), a pipe or && continued onto the lines after the body (`cat <<E |\\ngit push\\nE\\nsh`), and a subshell or group piped to a shell on a later line (`(cat <<E\\ngit push\\nE\\n) | bash`). Add these three as rows of TestFirstMutatingGitCommand (cluster_test.go) with want true, and keep the issue's row (cluster_test.go:636) false. Its loop holds no runner word on any line, which you can confirm by reading it. Also update the three statements of the rule (cluster.go:152, doc.go:288-290, shellwords.go:278-279) to the new scope."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/shellwords.go:421
    summary: The body of a here-document with an unquoted delimiter is skipped, although bash runs the command substitutions in it, so a git call inside a substitution goes unread where the old splitter caught it
    fix: "Record in hereDocument whether its delimiter word was quoted or escaped: the delimiter word's wordQuoted at endWord, shellwords.go:319-321. In the newline case, skip the bodies only when every pending document is quoted, or when no body holds a $( or a backquote; otherwise let the body split as lines, as the shell-runner path does. Add rows to TestFirstMutatingGitCommand. `cat <<E\\n$(:; git push)\\nE` and `cat <<E\\n$(\\ngit push\\n)\\nE` want true. The same bodies under <<'E' want false. Correct summary.md:21, which claims the audit reads no $(...) as git on an ordinary line. That claim is false for the ; and multi-line forms."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/shellwords.go:503
    summary: "A delimiter the audit misreads makes it skip every later line of the command, so a git call after the here-document goes unread; bash ends the body earlier for <<$'E', for E) inside $(...), and never opens one for $[1<<2] or ${s//<</y}"
    fix: "In endOfHereDocumentBodies, when a document's body finds no line equal to its delimiter, return start, so the lines after it split as commands as before the change, instead of running to the end of runes. Update its doc comment (shellwords.go:499-502) and the summary.md design bullet at line 22 to match. Add rows to TestFirstMutatingGitCommand, each wanting true: `x=$(cat <<E\\nfoo\\nE)\\ngit commit -m x`, `cat <<$'E'\\nx\\nE\\ngit commit -m x` and `echo $[1<<2]\\ngit commit -m x`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/shellwords.go:48
    summary: shellCodeRunners misses commands that run their stdin as commands, and the unreadable-name check reads only a segment's first word, so bodies fed to them are newly unread
    fix: "Add csh, tcsh, fish, su, ssh and parallel to shellCodeRunners (shellwords.go:48). In mayRunShellCode (shellwords.go:486), count a line as a shell-code line when any of its words, not only the first after prefixes, holds a $ or backquote the audit cannot read and stands where a command name may stand. The simplest form tests isUnexpandedShellWord on every word, which covers `sudo $SHELL <<E` and `env $SH <<E`. Update the doc comment of mayRunShellCode and doc.go:290 to the new list. Add a row with want true for `ssh host <<E\\ngit push\\nE` and one for `sudo $SHELL <<E\\ngit push\\nE`."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/burlerengine/doc.go:289
    summary: "The three statements of when a body is read disagree with the code: doc.go and cluster.go name a command on the opening line that may run shell code, while mayRunShellCode matches any word of the line, an argument such as grep sh included"
    fix: "Reword doc.go:289-290, cluster.go:152 and shellwords.go:278 to state the rule the code applies after F1 and F4. A body is read as commands when any word of the command names a shell-code runner, bare or behind a path, or when a word holds a $ or backquote the audit cannot read. Keep the mayRunShellCode doc comment (shellwords.go:477-479) in the same wording."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/burlerengine/shellwords.go:398
    summary: "The comment saying a shell that runs a body is another shell is wrong for eval and source, which run a body in the same shell"
    fix: "Replace the comment at shellwords.go:398. The new comment says that a here-document's body may run in another shell or through eval or source, so the audit keeps no assignment made from the here-document on."
---

### [BLOCKING] A shell outside the opening line runs a skipped body

**Location:** `internal/burlerengine/shellwords.go:421`

**Issue:** `mayRunShellCode(segments[lineStart:])` sees only the segments of the line that opens the here-document, and `lineStart` resets at every newline (`:425`).
Bash runs a body through a shell on another line in three cases, and the audit now skips each body.
Before the change, the audit read each of these bodies as commands.
I confirmed two of them with bash 5.3.9.
`cat <<E |\necho BODY-RAN-AS-SHELL\nE\nbash` printed `BODY-RAN-AS-SHELL`.
A `while read -r l; do\n eval "$l"\ndone <<'L'` loop ran its body line.
The goal reads the body as data only when the here-document feeds no shell, and these here-documents do feed one.

### [MEDIUM] Command substitutions in an unquoted body go unread

**Location:** `internal/burlerengine/shellwords.go:421`

**Issue:** Bash runs a `$(...)` inside a body whose delimiter is unquoted.
`cat <<E\n$(echo SUBST-RAN >&2)\nE` printed `SUBST-RAN`.
The old splitter split such a body at `;` and newlines, so `$(:; git push)` gave a `git push` segment.
The new code skips every body alike, quoted or not.
`summary.md:21` excuses this with a claim that holds only for a substitution that opens with `git`.

### [MEDIUM] A misread delimiter hides the rest of the command

**Location:** `internal/burlerengine/shellwords.go:503`

**Issue:** When no line equals the delimiter the audit read, `endOfHereDocumentBodies` skips to the end of the command.
Bash ends the body earlier in two cases, and both were confirmed.
In `x=$(cat <<E\nhi\nE)\necho after:$x`, bash printed `after:hi`.
In `cat <<$'E'\nx\nE\necho afterE`, bash ran `echo afterE`, while the audit's delimiter is `$E`.
The audit also opens a here-document for `$[1<<2]` and `${s//<</y}`, which bash does not.
In each case, a git mutation after the here-document goes unread.

### [MEDIUM] The runner list misses commands that run stdin as shell code

**Location:** `internal/burlerengine/shellwords.go:48`

**Issue:** The list leaves out `ssh`, `su`, `parallel`, `csh`, `tcsh` and `fish`.
The check for a `$` or backquote command name looks only at the first word after the prefixes (`:486`), so `sudo $SHELL <<E` does not match.
Before the change, the audit read these bodies as commands.

### [LOW] The three statements of the rule disagree with the code

**Location:** `internal/burlerengine/doc.go:289`

**Issue:** `doc.go:289-290` says a body is read when the line opens it with a command that may run shell code.
`cluster.go:152` and `shellwords.go:278` speak of a command on that line.
`mayRunShellCode` (`:489-494`) instead matches any word, so `grep -q sh <<E` reads its body too.
The over-match is safe; the prose is what is wrong.

### [LOW] The comment on the compound flag misstates eval and source

**Location:** `internal/burlerengine/shellwords.go:398`

**Issue:** The comment claims that a body which is run always runs in another shell.
`eval` and `source /dev/stdin` run it in the same shell.
The code stays safe, since `compound` and `runsUnseenShellCode` drop the variables.

## Rejected

- code-affected-set note that no test drives an assignment inside a body that is run: the existing behaviour is unchanged by the diff, the kept `compound = true` line predates it, and F6 covers the only wrong statement.
- code-scope note that `mayRunShellCode` matches any word: an over-read only restores the old behaviour, so it is no defect; the prose mismatch is F5.
- Arithmetic counter with nested subshells written `((`: an unbalanced count leaves later `<<` read as shifts, so their bodies are read as commands, the old and safe behaviour.
- New rows each failing without their own part: by hand, each row in `cluster_test.go:636-644` depends on the part it names (the arithmetic row would skip to the end on a `2))` delimiter, the `$SHELL` row needs the unreadable-name branch, the `/bin/sh` row needs the path strip and any-word match). The missing rows for eval, source and . are one list-membership behaviour that the bash row already covers.
- Other readers of splitShellSegments: `runsMutatingGit` is the only one in the package; a data body's `cd`, assignment or `git init` no longer moves the audit's directory, variables or repositories, which matches bash.
