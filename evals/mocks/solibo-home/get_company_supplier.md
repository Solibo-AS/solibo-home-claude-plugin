---
expect:
  supplierId: string
---
{
  "id": 22001,
  "supplierId": "{{input.supplierId}}",
  "name": "Eksempel Rør AS",
  "orgNr": "000000002",
  "serviceCategories": [
    "PLUMBING"
  ],
  "comments": [
    {
      "id": 1,
      "content": "Rask tilbakemelding om den fiktive lekkasjen",
      "createdAt": "2030-10-16T09:00:00Z",
      "emoticon": "THUMBS_UP",
      "createdByName": "Demo Styreleder"
    }
  ]
}
