---
expect:
  messageId: string
---
Preview: Send saved {{input.messageType}} {{input.messageId}} now

Please review and confirm to proceed.

Pending action id: comm-send-1. After explicit approval call confirm_pending_communication with previewId=comm-send-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "comm-send-1",
    "targetTool": "send_customer_message",
    "scope": "COMMUNICATION",
    "status": "PENDING",
    "confirmTool": "confirm_pending_communication",
    "companyIds": [
      800000000001
    ]
  }
}
