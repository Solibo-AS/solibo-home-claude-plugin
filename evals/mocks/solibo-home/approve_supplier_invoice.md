---
expect:
  invoiceId: string
---
Preview: Approve supplier invoice {{input.invoiceId}} in company {{input.companyId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-approve-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-approve-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-approve-1",
    "targetTool": "approve_supplier_invoice",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
