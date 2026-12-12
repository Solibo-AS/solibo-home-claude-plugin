---
expect:
  messageType: ['email', 'sms']
  content: string
---
Preview: {{input.messageType}} to {{input.recipientGroups}}{{input.recipientTags}} in company {{input.companyId}}: subject '{{input.subject}}' — saves a draft on confirmation, sends nothing

Please review and confirm to proceed.

Pending action id: comm-draft-1. After explicit approval call confirm_pending_communication with previewId=comm-draft-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "comm-draft-1",
    "targetTool": "draft_customer_message",
    "scope": "COMMUNICATION",
    "status": "PENDING",
    "confirmTool": "confirm_pending_communication",
    "companyIds": [
      800000000001
    ]
  }
}
