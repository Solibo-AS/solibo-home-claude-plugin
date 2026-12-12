---
expect:
  meetingId: string
---
{
  "answerGuidance": "Use agendaIssues for the agenda; recentConversations is a sample.",
  "meeting": {
    "id": "{{input.meetingId}}",
    "title": "Styremøte november",
    "status": "PLANNING",
    "plannedStartAt": "2030-11-12T17:00:00Z",
    "participantSummary": "3 board members, 1 guest"
  },
  "agendaIssues": [
    {
      "issueId": 27002,
      "title": "Replace entrance door lock",
      "status": "IN_MEETING",
      "responsibleName": "Demo Styremedlem",
      "description": "Two quotes received: 96 000 and 122 000 NOK."
    },
    {
      "issueId": 27003,
      "title": "Budget 2031 first draft",
      "status": "IN_MEETING",
      "responsibleName": "Demo Styreleder",
      "description": "Accountant's draft attached in documents."
    }
  ],
  "recentConversations": [
    {
      "id": 29001,
      "title": "Gjesteparkering i demoanlegget"
    }
  ],
  "company": {
    "id": 800000000001,
    "name": "Eksempelenga Borettslag",
    "orgNr": "000000001",
    "status": "ACTIVE",
    "classification": "BORETTSLAG"
  },
  "boardSummary": {
    "chair": "Demo Styreleder",
    "members": 3
  },
  "sources": {
    "agendaIssues": {
      "status": "OK",
      "complete": true
    }
  }
}
