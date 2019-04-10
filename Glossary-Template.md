## Glossary Markdown Template

The Magento Glossary uses a markdown template for term definitions and frontmatter that controls the display, tags, and specifics for the term.

| Frontmatter | Description | JSON Conversion |
| :---: |  :---: | :---: |
| `title:` | The glossary term. | `form` value |
| `word-class` | Type for the term: adjective, noun, verb. Comma delimited list. | `wordClasses` using adj, v, n. Recommend changing to adjective, noun, verb for better translation and ESL. |
| `tags:` | Taxonomy through grouping by tag. Use tags provided in the Tags Reference to ensure all terms correctly group together. | `contentTags` value |
| `related-terms:` | The markdown file name for another term in this glossary. For example 'inventory` to add a link for `inventory.md` to this term. A term .md file must be in the repo to link. | Can use `synonyms` as a possible list of terms. |
| `read-more:` | Full URL links to matching Documentation, Wiki pages, Repos, etc. | n/a |

Template:
```
---
title: 
word-class:
tags:
related-terms:
read-more:
---

```

Example:
```
---
title: Inventory Management
word-class: noun
tags: Inventory
related-terms: source
read-more: [Inventory Management](https://docs.magento.com/m2/ee/user_guide/catalog/inventory-management.html)
---
Management of your product inventory including quantities and 
configurations for displaying messages, quantity amounts, backorders, etc. 

For Magento Open Source and Commerce 2.3.x, Inventory Management 
includes features for merchants storing and shipping from a single 
location or multiple source locations (warehouses, brick-and-mortar 
stores, drop shippers, distribution centers).
```

## Tag Reference

To ensure all terms correctly group together without variations of a tag spelling, etc, we have a curated list of tags to use. All tags are saved to (file name & link) in the repository. 

List of tags:
