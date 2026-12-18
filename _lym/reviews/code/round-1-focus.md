---
round: 1
focus:
  - "internal/planparser/targetdirs.go removedByLaterCard: does the missing-from-disk plus later-card-removes rule fit the goal's case (extensionless file and removed Go directory), and does it wrongly drop a target that a still-later card writes again or that is missing for another reason?"
  - "internal/planparser/targetdirs.go refRemovesDir: the isFile branch compares path.Dir(scope) to dir, while the CardPackages doc says a removed file takes away its directory only once the directory holds nothing else; does the code match that comment, and does it handle the extensionless-file target (whose own path is the dir key) correctly?"
  - "internal/planparser/targetdirs.go CardPackages call site: the later-card test uses card.Number against cards; does the doc comment's 'numbered after' wording match the code, including for cards gated together out of order and for the --card question the goal asked to check (can a gate run before every named card has run)?"
  - "internal/planparser/cardpackages_test.go: do the two new cases test the rule they name (the first case combines a no-extension file and a moved Go directory in one want: nil), and does the still-on-disk case cover the kept path honestly?"
  - "internal/gatecli/doc.go line added: does the one-line description agree with the CardPackages doc comment and the code behaviour, and do other docs describing --card package selection need the same update?"
---
Seed focus for round 1 over the three-file diff against the goal in the decision record.
