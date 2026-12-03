---
round: 1
entries:
  - key: orch-renew-resumes-launch-time-session
    status: closed
    finding: F1
    reason: "b9a042209: renewOrchAccount keeps st.SessionID when the state records this strand and holds one, else takes renewal.SessionID, always sets st.RunDir; the sess-cleared test row pins it"
  - key: failed-relaunch-leaves-account-record-moved
    status: closed
    finding: F2
    reason: "b9a042209 and 08a8e3e7f: AccountRenewal.Restore puts back or removes account.json and the row; restoreRunAccount calls it on a LoadState or relaunch failure unless the strand no longer runs"
---
