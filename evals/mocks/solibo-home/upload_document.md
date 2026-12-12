---
expect:
  documentType: string
---
Preview: Save the reviewed file reference or existing original document as {{input.documentType}} in company {{input.companyId}}. No document has been saved yet.

Please review and confirm to proceed.

Pending action id: fixture-preview-upload-1. After explicit approval call confirm_pending_write with previewId=fixture-preview-upload-1 and confirmed=true.

{
  "pendingAction": {
    "kind": "pending_action_preview",
    "previewId": "fixture-preview-upload-1",
    "targetTool": "upload_document",
    "scope": "WRITE",
    "status": "PENDING",
    "confirmTool": "confirm_pending_write",
    "companyIds": [
      800000000001
    ]
  }
}
