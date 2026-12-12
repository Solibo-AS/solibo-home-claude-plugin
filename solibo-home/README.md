# Solibo Home plugin

Use Solibo Home in Claude with your own account. Board members and
property managers can review issues, meetings, documents and invoices for their
housing communities; residents can find practical information, their invoices
and conversations. Changes are saved only after you confirm, and the assistant
sees only what your account may see.

Sign in with your Solibo Home account when prompted. The plugin uses the same
permissions you have in Solibo Home.

## Try it

- “Give me a board briefing for the housing community I manage.”
- “Which board meeting is next, and what still needs preparation?”
- “Show me a preview of a newsletter about lift maintenance for the board to review.”

## Skills

Each skill is a workflow the assistant loads when a request matches it. The
skills only call the Solibo Home tools; they add the order of calls, the checks
before a change, and the shape of the answer.

| Skill | Use it for |
|-------|-----------|
| `company-briefing` | Status of one housing community or a portfolio: board report, snapshot, open work, economy, morning brief |
| `conversation-triage` | Open conversations: counts, what to read, reply, move, close, with the bulk tools |
| `resident-communication` | Newsletters, SMS, feed posts and practical information: audience, notification groups, preview, draft, send or schedule |
| `meeting-agenda` | Board meetings: find, prepare, add agenda items, follow-ups, summons and signing |
| `economy-review` | Expenses, supplier invoices, accounting, loans and insurance for one community |
| `other-invoicing` | Single, recurring and mass customer invoices, including PDF attachments |
| `common-costs` | Common-cost invoice plans, upcoming charges, scheduled line changes, distribution keys and billing settings |
| `payment-allocation` | Incoming payments, KID matching, manual registration and allocation corrections |
| `invoicing-customer-register` | Billing customers, section invoice recipients, invoice delivery details, and paper fees |
| `receivables-follow-up` | Overdue customer invoices, collection delays, credit notes and ledger claims |
| `portfolio-sweeps` | Work across many communities with the portfolio tools and correct paging: the user's own companies, or for Solibo staff every assigned company |
| `document-filing` | Find, read, download, upload, rename and move documents |
| `supplier-register` | Suppliers and supplier contacts, including imports from accounting entries |

## Data and permissions

Claude sends the arguments needed for your request to the hosted Solibo Home service.
Solibo Home checks your account permissions and returns the requested records or a preview.
Review the company, recipients and proposed changes before confirming. For a new
attachment, preparing the preview can transfer and temporarily store the file before
you confirm saving or sending it. Solibo Home records audit information for sensitive
reads and changes. Read the [connector privacy policy](https://mcp.home.solibo.no/privacy)
for details.

## Troubleshooting

If Claude asks you to connect, sign in with the account you use for Solibo Home.
If a housing community is missing, check whether you can open it with the same
account in Solibo Home. If a change has an uncertain outcome, check the record in
Solibo Home before trying again. For help, contact [Solibo support](https://www.solibo.no/kontakt).

## Licence and trademarks

The files in this plugin (manifests, skills and this README) are released under
the MIT License; see `LICENSE`. The licence covers these files only, not the
Solibo Home service or the MCP server, which stay behind each user's own account.
"Solibo" and "Solibo Home" are trademarks of Solibo AS. The MIT License grants no
rights to those names: do not use them to name or brand a derived plugin, and do
not present a derived plugin as published by Solibo AS.
