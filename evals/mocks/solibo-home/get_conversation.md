---
expect:
  conversationId: string
---
{
  "id": "{{input.conversationId}}",
  "title": "Gjesteparkering i demoanlegget",
  "status": "NEW",
  "folderId": null,
  "categoryId": 31,
  "relatedIssueIds": [],
  "latestActivityAt": "2030-10-22T08:00:00Z",
  "participants": [
    {
      "id": 20777,
      "name": "Demo Beboer"
    }
  ],
  "messageListStatus": "AVAILABLE",
  "returnedMessageCount": 1,
  "availableMessageCount": 1,
  "messageTextTruncated": true,
  "messages": [
    {
      "id": 1,
      "content": "Kan gjester bruke parkeringsfelt D i helgen?",
      "sentAt": "2030-10-22T08:00:00Z",
      "sentBy": "Demo Beboer",
      "type": "MESSAGE"
    }
  ]
}
