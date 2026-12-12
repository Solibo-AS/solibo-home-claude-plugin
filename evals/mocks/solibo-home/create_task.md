---
expect:
  title: string
---
Preview: Create task '{{input.title}}' for company {{input.companyId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-task-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-task-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-task-1",
    "targetTool": "create_task",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
