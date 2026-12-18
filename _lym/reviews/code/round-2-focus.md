---
round: 2
focus:
  - "Filing path for a part whose depends_on names another hub's entry as <hub shortname>:<slug>: in internal/loomcli/raddlecontext.go (raddleBoardContext, its filing parameter), internal/hubboard/foreignhub.go (CheckForeignDependency), internal/raddleparser/check.go (dependencies) and contracts/specs/raddle-proposal-spec.md, does the check at propose, approve and filing agree with the board write's own checkForeignWaits, including when the entry was done and then pruned from the other hub's board?"
  - "RecheckBoard in internal/raddleparser/recheck.go: how are board_checked values of the <hub shortname>:<slug> form judged in Landed and Dropped, and does the filed notice built in internal/loomshed/raddlefile.go then say anything untrue?"
  - "Refusal wording for a foreign depends_on value: do the messages in internal/raddleparser/check.go and internal/hubboard/foreignhub.go and the depends-unknown line in contracts/specs/raddle-proposal-spec.md name each case (malformed, unlisted hub, unreadable board, missing slug) correctly, and take the separator from boardengine.ForeignRefSeparator?"
---

The entries cover the paths the change added for a dependency on another hub's board.
