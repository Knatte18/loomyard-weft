---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/interpreter.go#fileWriteCallPattern
    summary: The open branch stops its argument scan at the first closing parenthesis, counts no r+ mode and closes no shell-escaped quote, so everyday Python writes such as with open(os.path.join(a, b), 'w') as f followed by json.dump pass the guard.
    fix: "In internal/shellguard/interpreter.go, change the open alternative of fileWriteCallPattern in three ways. First, let the argument scan cross one level of balanced parentheses: replace the unit run `([^;)\"\\\\]|\\\\[^n])*` with `([^;()\"\\\\]|\\\\[^n]|\\(([^;()\"\\\\]|\\\\[^n])*\\))*`. Second, count a read-write mode: replace `[wax][bt+]*` with `([wax][bt+]*|r[bt]*\\+[bt]*)`. Third, accept the JSON form of a shell-escaped double quote around the mode, `\\\\\\\\\\\\\"` in the regex (backslash, backslash, backslash, quote in the payload), beside `\\\\\"` and `'`, on both sides of the mode, putting the longer alternative first. Update the comment above fileWriteCallPattern to say the scan crosses one level of nested parentheses and that a deeper nesting passes, and state that remaining limit in the shell-edit row comment in internal/shellguard/rows.go#rowsAfterRawGo. Add denied rows to TestRows_PatternsDenyAndAllow in internal/shellguard/rows_integration_test.go: a heredoc script `with open(os.path.join(a, b), \"w\") as f:` followed by `json.dump(d, f)`, and `python3 -c \"import json; json.dump(d, open(p, 'r+'))\"`. Unverified: that the rewritten pattern still passes every existing allowed row; run lym gate test ./internal/shellguard to check."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/interpreter.go#inlineScriptFlagPattern
    summary: perl -E, Perl's everyday inline-script flag, is missed because the flag class is lowercase only, and ruby -i, -pi or -i.bak with an -e script edits files in place unrefused while perl -i is refused.
    fix: "In internal/shellguard/interpreter.go, add E to the flag letters of inlineScriptFlagPattern, making the class `[cerpE]`, and say in its comment that python's -E, which takes no script, is thus read as one, so a python script-file run with -E and a later write-call spelling is falsely denied. In internal/shellguard/rows.go#inPlaceEditCommandIn, add a ruby alternative beside the perl one, `|ruby([[:space:]]+` + argument + `)*[[:space:]]+-[nlpaswcdvy0-9]*i`, update that function's comment to name ruby, and add `{\"ruby\", \"-i\"}` to the shell-edit row's Forms. Add denied rows to TestRows_PatternsDenyAndAllow in internal/shellguard/rows_integration_test.go for `perl -E 'open my $h, \">\", \"f.go\"; print $h 1'` and `ruby -pi -e 'gsub(/a/,\"b\")' f.go`. Unverified: whether cmd/lym/norecoverydeny_test.go or another reader of Forms needs a change for the new form."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shellguard/doc.go:40
    summary: The package doc says the row refuses a heredoc whose operator line pipes into the interpreter and promises a shell -c script is read the same way, but the pipe alternative is built only at the top level, so bash -c 'cat <<EOF | python3 ...' passes.
    fix: "In internal/shellguard/doc.go, change line 40 to `or, at the top level only, a heredoc whose operator line pipes into it.` In the shell-edit row comment in internal/shellguard/rows.go#rowsAfterRawGo, change the line `One written to a file and run, piped in other than from a heredoc on its line, or run by another interpreter passes.` so it also names a heredoc piped into the interpreter inside a shell -c script as passing."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/shellguard/rows.go#rowsAfterRawGo
    summary: Any argument word ending in c, e, r or p is read as an inline-script flag, so a script-file run such as node -r mod a.ts; grep writeFile x or perl -c x.pl && echo \"f.write(1)\" is falsely denied, which the comments, naming only an interpreter given its script in the command, do not state.
    fix: "In the shell-edit row comment in internal/shellguard/rows.go#rowsAfterRawGo, replace `So is a write call in a later command after an interpreter given its script in the command.` with a sentence saying that any argument word ending in c, e, r or p, such as node -r or perl -c, counts as an inline script flag, so a write-call spelling later in the command after such a word is falsely denied even when the interpreter runs a script file. Make the same change to the last sentence of the new paragraph in internal/shellguard/doc.go, line 43, and to the comment of inlineScriptFlagPattern in internal/shellguard/interpreter.go."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/engine/claude/edit-directive.md:14
    summary: Every spawned role's edit directive, on Claude and on Codex, lists what the shell guard refuses and leaves out the interpreter-script route the row now refuses.
    fix: "In contracts/stencils/engine/claude/edit-directive.md line 14 and contracts/stencils/engine/codex/edit-directive.md line 14, change the sentence to `A shell guard refuses a shell edit: never sed -i, never perl -i, never a heredoc, redirect or tee into a source file, and never a python, perl, ruby, node or php script given inline or by heredoc that writes files.`, keeping the backticks the line already puts around sed -i and perl -i. Unverified: whether a stencil test or golden pins this line; run lym gate test on the package that renders the edit directive (internal/editdirective) and on contracts/stencils."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:782
    summary: The overview describes the fourth PreToolUse(Bash) guardrail as denying only sed -i, perl -i and a redirect, heredoc or tee into a source file, and omits the interpreter-script route the diff adds to it.
    fix: "In docs/overview.md line 782, after `denies `sed -i`, `perl -i`, and a redirect, heredoc or `tee` into a source file`, add `, and a python, perl, ruby, node or php script given inline or by heredoc whose text holds a file write call`, keeping the rest of the sentence."
---

### [MEDIUM] The open branch misses a nested call, an r+ mode and an escaped quote

**Location:** `internal/shellguard/interpreter.go:45-46`, `fileWriteCallPattern`

**Issue:** The `open` alternative reads its arguments with `([^;)"\\]|\\[^n])*`, so the scan ends at the first `)`, including the one closing a nested call.
Run through the rendered hook in `settings-golden.json`, these all pass:
- `python3 -c "import json; json.dump(d, open(os.path.join(a, 'f.json'), 'w'))"`.
- A heredoc script `with open(os.path.join(a, b), "w") as f:` followed by `json.dump(d, f)`.
- `with open(str(p), 'w') as f: json.dump(d, f)`.
- `json.dump(d, open(p, 'r+'))`.
- `open(p, \"w\")` inside a double-quoted `-c`, whose JSON form `\\\"` the quote alternatives cannot close.

Each is an inline or heredoc script that writes a file, which is what the goal asks the guard to refuse.
The row comment's claim that a script "holding a call fileWriteCallPattern names" is refused does not hold for them.

### [MEDIUM] perl -E and ruby -i pass the shell-edit row

**Location:** `internal/shellguard/interpreter.go:36`, `inlineScriptFlagPattern`

**Issue:** The flag class `[cerp]` is lowercase only.
Perl's `-E`, its inline-script flag with features enabled, therefore passes: `perl -E 'open my $h, ">", "f.go"; print $h 1'` is allowed.
Ruby's in-place switch with an inline `-e` script also passes: `ruby -i -pe`, `ruby -pi -e` and `ruby -i.bak -pe`.
The same row refuses `perl -i`, and the goal names an inline `-e` script that writes files.

### [LOW] The package doc implies the piped heredoc is refused inside a shell -c script

**Location:** `internal/shellguard/doc.go:38-40`

**Issue:** The piped-heredoc alternative in `interpreterWritePattern` starts from `commandFieldPattern` and the top-level units only.
`bash -c 'cat <<EOF | python3` followed by `open("f","w").write(1)` and `EOF'` passes.
`interpreter.go` states the top-level limit.
The package doc does not, and its line 19 promises that a shell `-c` script is read the same way as the top level.

### [LOW] The comments understate the false denies of script-file flags

**Location:** `internal/shellguard/rows.go:712`, the shell-edit row comment; also `doc.go:43`

**Issue:** `inlineScriptFlagPattern` reads any argument word ending in c, e, r or p as an inline-script flag.
These are denied, though each runs a script file: `node -r ts-node/register a.ts; grep writeFile x`, `perl -c script.pl && echo "f.write(1)"` and `python3 build.py -p && grep -rn writeFile src`.
The comments name the false deny only after "an interpreter given its script in the command".

### [LOW] The edit directive's list of guard refusals omits the new route

**Location:** `contracts/stencils/engine/claude/edit-directive.md:14`, and line 14 of the Codex copy

**Issue:** The directive rendered into every spawned role's prompt lists what the shell guard refuses: `sed -i`, `perl -i`, and a heredoc, redirect or tee into a source file.
The steer at `rows.go:103` now also names an interpreter script that writes files, so the directive understates the guard it describes.
The goal asks that a subagent's brief or settings carry the no-shell-edit rule, and this directive is that brief.

### [LOW] The overview's description of the shell-edit guardrail is stale

**Location:** `docs/overview.md:782`

**Issue:** The overview describes the fourth `PreToolUse(Bash)` guardrail by its old list of refusals.
The diff adds the interpreter-script route to that row, and the sentence does not name it.

## Rejected

- Hard-coded interpreter names under PATTERN-code-conventions and PATTERN-language-table: the list is a fixed refusal that holds in every hub and chooses nothing by a hub's language, like the python row.
- The publish row's move to `publish.go`: the code is identical, and only its comments are reflowed into one sentence per line. The existing publish rows of `TestRows_PatternsDenyAndAllow` run against it.
- A gap in the subagent check: the summary's claim that the hook reaches a subagent's Bash calls is borne out by `docs/research/retro/retro-20261116-115411/refusals.jsonl:4`, a shell-edit refusal recorded under `"kind":"fork"`.
- An overlap with the python row: with `shuttle.deny_python` on, both rows deny a python inline write. Both steers name the edit tools as the way forward, so the two texts do not conflict.
- The Merge danger call: two-way holds, since the diff changes no record format, config meaning or outward push and a revert restores the old pattern. A blast radius of `shellguard` names the module as the spec allows.
- False denies from text in a heredoc body: a command named in the body of `cat > notes.txt <<'EOF'` passes, and the `.md` case is denied by the existing redirect pattern at the base too.
