# GraphCRM Schema Explorer

![GraphCRM Schema Explorer: a network of CRM record types centered on Renewal, next to a JSON-LD snippet](assets/social-preview.png)

An interactive explorer for an enterprise SaaS CRM data model: **34 record types and 82 relationships**, written in JSON-LD on top of schema.org.

**[Open the live explorer →](https://cajacobs198-lang.github.io/graphcrm-schema-explorer/)**

## What you can do

- **Map view:** pick any record type and see every type it links to. Required and optional links are drawn differently.
- **JSON tree:** read the same model as a collapsible JSON tree.
- **Fields and example data:** each type lists its fields and allowed values, next to a fictional example record.
- **Trace a renewal:** a six-step tour that follows one fictional customer, Ridge Components, from a $144k subscription to a renewal at risk.
- **Download:** get the whole schema bundle as a zip.

## The model

| Area | Record types |
|---|---|
| Accounts & people | Account, Person, Buying Role, Contact Policy, Source Record |
| Marketing & partners | Campaign, Campaign Member, Intent Signal, Outreach, Referral Partner, Referral |
| Pipeline & activity | Opportunity, Stage Update, Referral Update, Activity, Task, Approval |
| Pricing & contracts | Product, Price Plan, Quote, Quote Line, Contract |
| Subscriptions & billing | Subscription, Subscription Item, Entitlement, Invoice, Payment |
| Adoption & service | Workspace, Milestone, Usage Snapshot, Ticket |
| Retention & growth | Health Snapshot, Renewal, Revenue Change |

Shared types come from schema.org (Organization, Person, Role, Service, Offer, Invoice and Action). Types and fields specific to the CRM use the `crm:` prefix. Every record has an `@id`, and a link is an object that holds only an `@id`.

Here is the renewal record from the example data:

```json
{
  "@context": {
    "@vocab": "https://schema.org/",
    "crm": "https://example.org/enterprise-crm/v1/",
    "rec": "https://example.org/records/"
  },
  "@id": "rec:renewal",
  "@type": "crm:Renewal",
  "crm:subscription": { "@id": "rec:annual" },
  "crm:opportunity": { "@id": "rec:renewal-deal" },
  "crm:baselineArrUSD": 144000,
  "crm:noticeDeadline": "2026-11-01",
  "crm:health": { "@id": "rec:health" },
  "crm:status": "Negotiating"
}
```

The renewal holds almost nothing itself. Its subscription, health snapshot and renewal deal carry the story, and the health snapshot links on to usage (156 of 240 seats active) and an open support ticket.

## Files

| Path | What it is |
|---|---|
| `index.html` | The explorer: one self-contained page with no build step and no dependencies. |
| `schema/field-guide.json` | The 34 record types grouped by area, with their fields, links and allowed values. |
| `schema/account.jsonld` | 47 fictional records in one JSON-LD graph, a snapshot on September 30, 2026. |
| `schema/records.jsonl` | The same records, one per line, with the context repeated on each line. |
| `schema/schema.json` | A JSON Schema (Draft 2020-12) that validates the `account.jsonld` envelope. |
| `schema/README.md` | Notes on the model, identity rules and how to trace the example. |

## Run it locally

Open `index.html` in a browser. It needs no server and no build.

## About the data

All companies, people and amounts are fictional. The `crm:` and `rec:` namespaces use example.org placeholders.

---

Built by Chaim Jacobs · [Denologica](https://denologica.com). Also live at [denologica.com/graphcrm-schema-explorer](https://denologica.com/graphcrm-schema-explorer).
