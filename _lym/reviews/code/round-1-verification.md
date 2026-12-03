---
round: 1
entries:
  - key: digest-post-form-literals-redeclared
    status: closed
    finding: F1
    reason: "29a229791 and 82b2155c0: slackengine/severemention.go declares the marker and four phrases and builds SevereHaltPrefix from them with its old value; reportengine/digest.go drops operatorPostMarker and builds operatorWaits from them; the import allowlist names slackengine"
---
