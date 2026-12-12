---
expect:
  title: string
---
Preview: Create issue '{{input.title}}' for company {{input.companyId}}{{input.meetingId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-issue-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-issue-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-issue-1",
    "targetTool": "create_issue",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
