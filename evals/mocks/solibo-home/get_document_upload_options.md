---
expect:
  companyId: string
---
{
  "companyId": 800000000001,
  "homeUrl": "https://home.example.invalid/fixture/company/800000000001/documents",
  "uploadInstruction": "Open homeUrl and sign in. Select the intended category and folder or existing record, then upload the file manually. The link opens the company area and does not start an upload. For an existing expense, attach to that expense; do not create another claim.",
  "reuseInstruction": "After upload, use search_documents or browse_document_folder for this company and reuse the discovered sourceDocumentId in the owning tool.",
  "fileTransferGuidance": "A native client attachment needs a downloadable HTTPS reference. Never invent a URL, encode file bytes as base64 or ask the user to publish a private receipt."
}
