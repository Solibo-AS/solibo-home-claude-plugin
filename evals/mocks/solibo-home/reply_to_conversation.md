---
expect:
  conversationId: string
  content: string
---
Preview: Reply in conversation {{input.conversationId}} (company {{input.companyId}}) with the supplied text

Please review and confirm to proceed.

Pending action id: comm-reply-1. After explicit approval call confirm_pending_communication with previewId=comm-reply-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "comm-reply-1",
    "targetTool": "reply_to_conversation",
    "scope": "COMMUNICATION",
    "status": "PENDING",
    "confirmTool": "confirm_pending_communication",
    "companyIds": [
      800000000001
    ]
  }
}
