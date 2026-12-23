---
round: 1
entries:
  - key: archive-tag-push-unchecked-on-discard
    status: closed
    finding: F1
    reason: "2acc94f4e: DiscardOriginRule drops a withheld LocalTip, readOrigin fills LocalTipWithheld, readLocalSides filters leftover code tags, rows, pattern bullet and description cover both flows; 3ce8c1c58 also stops naming a hand push of such a tip."
  - key: push-refusal-config-key-name
    status: closed
    finding: F2
    reason: "2acc94f4e: SecretFileError says 'or %s adds' with the doc comment updated, all three uses in secretfiles.go pass configengine.KeyName(\"fabric\", SecretPathsKey), and the pushside_test row passes fabric.secret_paths."
---
