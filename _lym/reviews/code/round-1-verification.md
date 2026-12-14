---
round: 1
entries:
  - key: shared-viewcli-hubview-names-repeated-literals
    status: closed
    finding: F1
    reason: "9587769b8 exports hubview.Origin and HubsPathField, used by origin(), serveHandedHub and viewcli/open.go (serverHost and serverOrigin deleted), and adds layoutPageURL, used by layoutURL and hubspanel.go"
---
