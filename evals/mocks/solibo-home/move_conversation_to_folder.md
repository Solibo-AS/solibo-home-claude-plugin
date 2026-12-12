Preview: Move conversation {{input.conversationId}} to folder {{input.folderId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-move-one-{{input.conversationId}}. After explicit approval call confirm_pending_write with previewId=fixture-preview-move-one-{{input.conversationId}} and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-move-one-{{input.conversationId}}",
    "targetTool": "move_conversation_to_folder",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
