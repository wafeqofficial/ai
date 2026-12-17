# Wafeq for AI assistants

Run your accounting in Wafeq directly from Claude. Check your profit and loss, balance sheet, cash flow and trial balance for any period.

See who owes you money and which bills are coming due with aged receivables and payables. Create and update invoices, quotes, credit notes, bills and purchase orders, record expenses and payments, and email invoices to your customers.

Classify and match bank transactions, post journal entries, and run fixed asset depreciation. Report e-invoices to ZATCA in Saudi Arabia and the FTA in the UAE, and review your VAT return before you file it. Manage payroll too: prepare pay runs and payslips for your team. For groups of companies, get consolidated reports across all of them.

Use Wafeq from ChatGPT, Codex, and Claude through one secure, hosted MCP connection.

This repository contains the public plugin package. Authentication, authorization, MCP tools, and accounting business logic remain hosted by Wafeq at https://mcp.wafeq.com/mcp.

## What the Wafeq tools can do

The Wafeq MCP server reads and changes data in the Wafeq organizations the user authorizes, within the permissions of their Wafeq role. Some tools act outside Wafeq or cannot be undone:

- **Send:** email invoices, credit notes, invoice receipts, quotes, purchase orders, delivery notes and payslips to the recipients on the record (`send_invoice`, `send_credit_note`, `send_invoice_receipt`, `send_quote`, `send_purchase_order`, `send_delivery_note`, `send_payslips`).
- **Publish:** for organizations connected to e-invoicing, report invoices, credit notes and cash invoices to the tax authority (ZATCA in Saudi Arabia, the FTA in the UAE), and void reported invoices (`report_invoice`, `report_credit_note`, `report_cash_invoice`, `void_invoice`).
- **Delete:** delete records such as invoices, bills, quotes, credit notes, payments, manual journals, contacts, items, employees, payroll records, bank accounts and bank transactions (the `delete_*` tools).
- **Record payments:** record payments, payslip payments and advance recoveries in the books (`record_payment`, `record_payslip_payment`, `record_advance_recovery`). No tool moves money: Wafeq records accounting entries only.
- **Change access:** no tool changes who can use Wafeq. The tools cannot invite or remove users, or change roles or permissions. `withdraw_submission_for_approval` only withdraws the user's own pending approval submission.

The server tells the AI assistant to get the user's explicit confirmation before it calls a tool that sends, reports, deletes, or cannot be undone.

## Authentication and safety

The plugin stores no Wafeq sign-in details. Each user signs in through Wafeq OAuth, and the hosted MCP server applies that user's organization membership and permissions.

Read operations should use narrow filters and return concise results. Write operations remain subject to the confirmation behavior of the host application and the permissions of the signed-in Wafeq user.

## Links

- [Wafeq](https://www.wafeq.com/)
- [Help center](https://help.wafeq.com/hc/en-ae)
- [Privacy policy](https://www.wafeq.com/en/privacy-policy)
- [Terms of service](https://www.wafeq.com/en/terms-of-service)

For support, contact help@wafeq.com.

## License

Licensed under the [Apache License 2.0](LICENSE). The license does not grant rights to the Wafeq name or logo.
