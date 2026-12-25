```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the three-line diff.

**List: each function or branch, the case run, the result**

The diff changes no function, branch or error path. It adds one stencil line, one package-doc line and one PATTERN line. I ran the code that consumes the stencil line, then the instruction itself, as the changed behaviour.

| Path | Case | Result |
|---|---|---|
| `Directive(dir, "claude")` | The new line has no `{{`, sits below the banner comment and is not the last line, so `StripLeadingComment` and `TrimRight` leave it whole | correct |
| `Directive(dir, "codex")` | That copy is unchanged | correct |
| `Directive`, copy missing or read fails | Path untouched; the error is still wrapped with `%w` | correct |
| Instruction: replacement ends in a space (`for `, `:= range `) | Both strings are extended to the following token, which is the remedy the record gives | correct |
| Instruction: deletion with an empty `new_string` | An empty string does not end on a space. If `old_string` ends on one, both take the next token and `new_string` becomes that token | correct |
| Instruction: string ends at the end of a line, without a space | The rule does not trigger | correct |
| Instruction: space is the last character of a line | The next token is on the following line, so both strings can extend across the newline | correct |
| Instruction: space is the last character of the file | No token follows, so the second clause cannot be met. The prohibition still stands, and whole-file Write remains available. The record reports no such case | not a defect |

**Findings**

None.

**Tool calls**

None made; the inherited context held everything the procedure needed. I created no throwaway repository. I ran no test: the results above come from reading the code.
