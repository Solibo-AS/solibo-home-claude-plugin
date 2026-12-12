---
expect:
  amount: number
---
Preview: Create the reviewed expense claim and its selected receipt attachments. No expense has been created yet.

After explicit approval call confirm_pending_write with previewId=fixture-preview-expense-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-expense-1",
    "targetTool": "create_expense",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [800000000001]
  }
}
