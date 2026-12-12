---
expect:
  periodStart: string
  periodEnd: string
---
{
  "company": {
    "companyId": 800000000001,
    "companyName": "Eksempelenga Borettslag",
    "dataAsOf": "2030-10-24",
    "coverageFrom": "2030-01-01",
    "coverageTo": "2030-10-24",
    "complete": true,
    "dataStatus": "CURRENT",
    "budgetAvailable": true,
    "budgetStatus": "AVAILABLE"
  },
  "periodStart": "{{input.periodStart}}",
  "periodEnd": "{{input.periodEnd}}",
  "totals": [
    {
      "currency": "NOK",
      "actualIncome": "2500000.00",
      "actualExpenses": "2236000.00",
      "actualNet": "264000.00",
      "budgetIncome": "2480000.00",
      "budgetExpenses": "2300000.00",
      "budgetNet": "180000.00",
      "expenseVariance": "-64000.00",
      "netVariance": "84000.00"
    }
  ],
  "dimensions": [
    {
      "dimension": "PROJECT",
      "id": 10,
      "name": "Eksempelprosjekt tak",
      "totals": [
        {
          "currency": "NOK",
          "actualExpenses": "820000.00",
          "budgetExpenses": "900000.00"
        }
      ],
      "budgetAvailable": true
    }
  ],
  "liquidity": [
    {
      "currency": "NOK",
      "available": "824000.00"
    }
  ]
}
