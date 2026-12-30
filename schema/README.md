# Enterprise SaaS CRM

This proposed model uses an illustrative namespace and fictional data. It is independent of the live GraphCRM files. Using it in GraphCRM would require mapping the vocabulary, relationship types and stages into the importer.

## Files

- **field-guide.json** groups 34 record types by business function. A question mark at the end of a key indicates an optional field. Arrows mark links, square brackets indicate lists and vertical bars separate allowed values. These marks belong to the guide only.
- **account.jsonld** contains 47 fictional records in one JSON-LD graph. Read it as a snapshot on September 30, 2026. The order of records carries no meaning. The example includes selected events and one invoice, so it is a partial financial history.
- **records.jsonl** contains exactly the same records with the context repeated on each line.
- **schema.json** is a Draft 2020-12 JSON Schema for the account.jsonld envelope. It validates the illustrated compact form, including exact type arrays. An equivalent expanded JSON-LD serialization may require compaction first. Use a format checker for email, URL and date fields.

## Identity and relationships

Schema.org supplies shared types such as Organization, Person, Role, Service, Offer, Invoice and Action. The crm prefix identifies enterprise-specific extensions. The rec prefix expands to a record URI. Each node definition has an @id and an @type. A reference uses an object containing only @id. A field may refer to a node defined later in the file.

The validator annotates links with x-targets. JSON Schema alone cannot check referential integrity across the graph. At import, index records by @id, reject conflicting definitions, and check every link against its target type. Do not merge people by name. Apply any additional constraints, including stage transitions, policy enforcement and agreement dates, in the application.

## Trace the example

1. Start with rec:ridge. Its parent company employs the economic buyer. Buying roles attach people to a particular opportunity, so each deal can have a different committee.
2. Follow rec:initial through rec:accepted and rec:signed to rec:annual. The subscription carries 240 seats at USD 50 per month, or USD 144,000 in annual recurring revenue. The example invoice is a single USD 36,000 quarter.
3. Follow rec:plant to rec:september and rec:issue. The customer has 156 active users, 210 assigned seats and 240 licensed seats. The health review references the usage window and the open ticket.
4. Follow rec:renewal to rec:renewal-deal. The proposed annual renewal is USD 144,000. A separate expansion opportunity, rec:growth, represents USD 36,000 of potential incremental annual revenue. Neither changes the current annual recurring revenue. The same value can appear on a quote, deal and subscription. Summing those documents would double count it.

The sample uses US dollars throughout. Use fixed precision for accounting. An anonymous website visit stays at account level and the marketing email block is specific to one person, channel and purpose. No communication is sent.
