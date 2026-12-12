---
expect:
  channel: ['EMAIL', 'SMS']
---
{
  "companyId": 800000000001,
  "channel": "{{input.channel}}",
  "notificationGroups": [
    {
      "key": "ALL",
      "groups": [
        {
          "id": 1,
          "name": "Alle",
          "reserved": true
        }
      ]
    },
    {
      "key": "BOARD_MEMBERS",
      "groups": [
        {
          "id": 2,
          "name": "Styret",
          "reserved": true
        }
      ]
    },
    {
      "key": "OWNERS",
      "groups": [
        {
          "id": 3,
          "name": "Eiere",
          "reserved": true
        }
      ]
    }
  ],
  "tags": [
    {
      "key": "Eksempelgata 80",
      "groups": [
        {
          "id": 11,
          "name": "Eksempelgata 80",
          "reserved": false
        }
      ]
    }
  ]
}
