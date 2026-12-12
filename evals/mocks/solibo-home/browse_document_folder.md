---
expect:
  documentType: string
---
{
  "items": [
    {
      "id": 20300,
      "sourceDocumentId": 20300,
      "displayName": "FDV",
      "isDirectory": true,
      "parentId": null,
      "childCount": 2,
      "type": "{{input.documentType}}"
    },
    {
      "id": 23001,
      "sourceDocumentId": 23001,
      "displayName": "Eksempelrapport om brannvern mai 2030.pdf",
      "fileName": "demo-brannvern-2030-05.pdf",
      "isDirectory": false,
      "parentId": 20300,
      "type": "{{input.documentType}}"
    }
  ],
  "meta": {
    "count": 2,
    "totalCount": 2
  },
  "paging": {}
}
