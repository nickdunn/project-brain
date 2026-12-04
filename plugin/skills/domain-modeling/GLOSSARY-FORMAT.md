# Glossary Format

The glossary is **one Confluence page** (the page titled *Glossary* under the project root), written as a markdown table.

```md
# Glossary

{One or two sentences on what this project covers and why the glossary exists.}

| Term | Definition | Avoid |
|---|---|---|
| **Order** | A request from a **Customer** to buy goods. | Purchase, transaction |
| **Invoice** | A request for payment for an **Order**, sent to its **Customer** after delivery. | Bill, payment request |
| **Customer** | A person or organisation that places an **Order**. | Client, buyer, account |
```

## Rules

- **Be opinionated.** When several words exist for one concept, pick the best and list the others under Avoid.
- **Keep definitions tight.** One or two sentences. Define what it IS, not what it does.
- **Bold other glossary terms** inside a definition.
- **Only terms specific to this project.** General concepts don't belong.
- **Group under subheadings** (a table per heading) when clusters emerge; a single table is fine otherwise.
- **Keep rows alphabetical** within a table so merges stay easy.
- Edit by reading the page, changing the affected rows, and saving through the store, so other people's rows survive.
