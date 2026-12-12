# Solibo Home plugin

Use Solibo Home in Claude with your own account. Board members and
property managers can review issues, meetings, documents and invoices for their
housing communities; residents can find practical information, their invoices
and conversations. Changes are saved only after you confirm, and the assistant
sees only what your account may see.

Sign in with your Solibo Home account when prompted. The plugin uses the same
permissions you have in Solibo Home.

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

## Permissions and safety

- Solibo Home remains the source of truth for data and permissions.
- Sensitive changes and communications use preview and confirmation flows
  before anything is saved, sent, or published.
- The plugin sends your requests and the assistant's tool calls to
  the hosted Solibo Home service under your own account. It stores nothing itself.
- Production currently provides tools only; interactive MCP Apps are not
  enabled.

## Licence and trademarks

The files in this plugin (manifests, skills and this README) are released under
the MIT License; see `LICENSE`. The licence covers these files only, not the
Solibo Home service or the MCP server, which stay behind each user's own account.
"Solibo" and "Solibo Home" are trademarks of Solibo AS. The MIT License grants no
rights to those names: do not use them to name or brand a derived plugin, and do
not present a derived plugin as published by Solibo AS.

## Published behavior

- The plugin is disabled by default in Claude Code so users explicitly opt in
  before Claude connects to Solibo Home.
- The bundled MCP server uses the remote HTTP transport.
- Solibo Home OAuth scopes and user permissions continue to gate tool access.
