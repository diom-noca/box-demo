# Box: update a file status and download the record

The [Box integration](https://noca.ai/integrations/box/) connects Noca to Box files. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

The page is laid out like the product and filled with mock records for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads an updated record.

[Open the live Box demo](https://app.noca.ai/s/mviVc82).

## Flow

```mermaid
flowchart LR
  list[Box file list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. [Open the live demo](https://app.noca.ai/s/mviVc82).
2. Change a file status and download the updated record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=box-demo).

## The exact prompt

```text
Create a public page that looks like a Box folder named Vendor files. Show three files for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, with name, owner, and modified date. Changing a file status downloads the file record. Do not connect a live Box account. No login.
```

## How it works

The prompt asks for the file list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Box API. A real Box connection can replace the records after the page works.

## FAQ

### Where is the live demo?

Open the live Box demo at https://app.noca.ai/s/mviVc82. It shows fictional files and does not connect to a live Box account.

### Does this demo connect to a live Box account?

No. It uses three fictional files so the demo does not need a paid Box account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated file record. A dialog with only Done is not enough for this demo.

### Can I run Box actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Box connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Box token into this repo.

### Why is there no Box API script?

A local script would not show the Noca Box integration. The published page is the demo. A live account can replace the sample files later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Box files and statuses, using fictional data.

## Related Noca products

- [Box Integration](https://noca.ai/integrations/box/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
