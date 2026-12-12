---
expect:
  name: string
  orgNr: string
---
Preview: Add supplier '{{input.name}}' ({{input.orgNr}}) to company {{input.companyId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-supplier-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-supplier-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-supplier-1",
    "targetTool": "create_company_supplier",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
