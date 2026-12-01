# Microsoft Excel: update a row status and download the record

The [Microsoft Excel integration](https://noca.ai/integrations/microsoft-excel/) connects Noca to Microsoft Excel rows. This demo is a public page with three fictional rows. It does not sign in to a live Microsoft Excel account.

## What the demo does

The list has three fictional rows for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record.

[Open the live Microsoft Excel demo](https://app.noca.ai/s/Qg2H5Yk).

## Flow

```mermaid
flowchart LR
  list[Microsoft Excel row list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. [Open the live demo](https://app.noca.ai/s/Qg2H5Yk).
2. Change a row status and download the updated record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=microsoft-excel-demo).

## Build with the real integration

[Copy the Microsoft Excel workflow prompt](demo/integration-prompt.md) to process an uploaded workbook and download the updated `.xlsx` file.

## The exact prompt for the sample app

```text
Create a public page that shows a Microsoft Excel row list. Prefill three fictional rows for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live Microsoft Excel account. No login.
```

## How it works

The prompt asks for the row list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Microsoft Excel API. A real Microsoft Excel connection can replace the records after the page works.

## FAQ

### Where is the live demo?

Open the live Microsoft Excel demo at https://app.noca.ai/s/Qg2H5Yk. It shows fictional rows and does not connect to a live Microsoft Excel account.

### Does this demo connect to a live Microsoft Excel account?

No. It uses three fictional rows so the demo does not need a paid Microsoft Excel account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated row record. A dialog with only Done is not enough for this demo.

### Can I run Microsoft Excel actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Microsoft Excel connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Microsoft Excel token into this repo.

### Why is there no Microsoft Excel API script?

A local script would not show the Noca Microsoft Excel integration. The published page is the demo. A live account can replace the sample rows later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Microsoft Excel rows and statuses, using fictional data.

## Related Noca products

- [Microsoft Excel Integration](https://noca.ai/integrations/microsoft-excel/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
