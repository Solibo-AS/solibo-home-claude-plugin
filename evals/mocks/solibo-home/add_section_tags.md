---
expect:
  tagNames: array
---
Preview: Add tags {{input.tagNames}} to sections {{input.sectionIds}}{{input.sectionId}} in company {{input.companyId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-tags-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-tags-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-tags-1",
    "targetTool": "add_section_tags",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
