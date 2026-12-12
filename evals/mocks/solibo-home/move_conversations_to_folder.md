---
expect:
  conversationIds: array
---
Preview: Move {{input.conversationIds}} to folder {{input.folderId}} in company {{input.companyId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-move-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-move-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-move-1",
    "targetTool": "move_conversations_to_folder",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
