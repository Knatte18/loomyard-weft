---
round: 1
entries:
  - key: holder-record-write-follows-symlink
    status: closed
    finding: F1
    reason: "eca8d7073: recordHolderAt opens through openRecordFile (O_NOFOLLOW|O_NONBLOCK, regular files only; refuses off Linux) and the Lock.record comment is corrected; the link-target test stands after 093896036"
---
