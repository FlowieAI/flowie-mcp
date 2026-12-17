# Flowie plugin for Claude

Work in Flowie from Claude. Flowie is an order-to-cash and procure-to-pay platform. Its key job is sending invoices: it creates customer invoices and credit notes and, for companies set up for e-invoicing, sends them through Sovos in the format each country requires (Sovos covers 150 countries). It also receives supplier invoices and runs purchase requests, approvals, purchase orders, invoice matching, payments, budgets and supplier relationships.

Claude works in Flowie as you, with your own permissions, in the companies you belong to. A Flowie account is required.

## Install

On claude.ai and in Cowork, install Flowie from the plugin directory. In Claude Code:

```
/plugin install flowie --marketplace FlowieAI/flowie-mcp
```

## What you can ask

- "Invoice Acme for 12 hours of consulting at 150 euros": creates the invoice with every amount and tax computed, after you confirm it.
- "Which customer invoices are overdue?": lists unpaid invoices past their due date.
- "What is waiting for my approval?": lists supplier invoices, purchase requests and orders to approve. Claude approves or refuses only when you ask.
- "Who are our suppliers?": lists your supplier relationships and contacts.

## What is in this plugin

| Part | What it does |
|---|---|
| `.mcp.json` | Connects Claude to Flowie's hosted MCP server, `https://back.p2p-flowie.com/agent-hub/mcp` (Streamable HTTP). |
| `skills/get-started` | Tells Claude how to pick your company, offers the first three tasks, and asks for your confirmation before any change. |

The plugin contains no code that runs on your machine, no hooks and no secrets.

## Sign-in

Connect Flowie from the plugin's page and sign in with your Flowie login (SSO and Google included). Sign-in is standard MCP OAuth: protected-resource metadata, dynamic client registration and PKCE. There is no API key to copy.

## What data it sends

The plugin talks only to Flowie's server at `back.p2p-flowie.com`, operated by Flowie SAS. When you ask Claude to do something in Flowie, Claude sends that server the tool call it chose, with the details from your request (for example a customer name, invoice lines and amounts, or an invoice number to look up), and your OAuth access token. Flowie answers with data from your Flowie companies, limited to what your Flowie permissions allow, and Claude reads it to answer you.

When you ask Claude to send an invoice from a company set up for e-invoicing, Flowie transmits that invoice through Sovos to the recipient and, where the country requires it, to the tax authority. How Flowie processes and stores this data, including the subprocessors it uses, is described in its privacy policy. Each user may make 60 calls a minute.

- Privacy policy: <https://get-flowie.com/legal/privacy>
- Terms: <https://get-flowie.com/legal/terms>
- Support: <https://get-flowie.com/contact>
- Security and trust: <https://get-flowie.com/trust>

## Other ways to connect

For high-volume e-invoicing and integrations, use the Flowie Exchange API MCP server (`https://back.p2p-flowie.com/exchange/mcp`). Setup for every client: <https://docs.get-flowie.com/mcp.md>
