---
expect:
  previewId: string
  confirmed: True
---
{
  "kind": "pending_action_result",
  "previewId": "{{input.previewId}}",
  "status": "EXECUTED",
  "dryRun": false,
  "executed": true,
  "message": "The approved action completed.",
  "result": {
    "newsletterId": 23301,
    "status": "draft"
  }
}
