---
expect:
  sectionId: string
  tagName: string
---
Preview: Add tag {{input.tagName}} to section {{input.sectionId}}

Please review and confirm to proceed.

Pending action id: fixture-preview-tag-{{input.sectionId}}. After explicit approval call confirm_pending_write with previewId=fixture-preview-tag-{{input.sectionId}} and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-tag-{{input.sectionId}}",
    "targetTool": "add_section_tag",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
