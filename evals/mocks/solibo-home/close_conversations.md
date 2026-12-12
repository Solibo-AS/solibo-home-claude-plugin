---
expect:
  conversationIds: array
---
Preview: Close {{input.conversationIds}} in company {{input.companyId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-close-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-close-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-close-1",
    "targetTool": "close_conversations",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
