---
round: 1
entries:
  - key: unrowed-interpreters-hardcoded-in-shellguard
    status: closed
    finding: F1
    reason: "d199eff59 moves the list to unrowed_script_interpreters in languages.yaml (tableFile, Parse check, Table.UnrowedScriptInterpreters) and names the key in docs/languages.md; 0a7ec6122 has foreignScriptInterpreters leave out every name the hub's row lists."
  - key: rows-reads-package-level-language-table
    status: closed
    finding: F2
    reason: "d199eff59 gives shellguard.Rows a languages parameter that reaches the foreign-script row, and every claudeengine and codexengine production caller passes or carries langtable.Shipped()."
---
