---
expect:
  meetingId: string
  issueId: string
---
Preview: Add issue {{input.issueId}} to meeting {{input.meetingId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-agenda-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-agenda-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-agenda-1",
    "targetTool": "add_issue_to_meeting",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
