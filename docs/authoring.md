# Authoring Core Tome specs

## Spec vs code

| Layer | Location | Regenerated? |
| --- | --- | --- |
| Language-neutral specs | this repository | **No.** Authored source of truth |
| Implementation interfaces and code | implementation repositories | **Yes.** Implement or regenerate from the spec |

When the model changes, update the spec first, then the implementations.

## Choosing a part

| Put it in… | When the statement… |
| --- | --- |
| **model/** | would survive a change of file format or transport (meaning, invariants, identity, ownership) |
| **interface/** | names exact bytes, JSON fields, config keys, environment variables, HTTP paths, status codes |
| **architecture/** | describes how a server is usually built, without being observable from outside |

A topic often has a model doc and an interface doc. The model doc explains the concept and links to the interface doc, and the interface doc links back.

## Core vs Doc boundary

**Core** is anything that defines or changes graph data, its meaning, or how it is accessed. **Doc** is presentation and authoring layered over that data.

- Specify Core content only.
- When a file or field mixes the two, specify the Core part and list the Doc part as **Doc-owned: preserved, not specified**.
- Never describe how Doc Tome renders, edits or publishes anything.

The [superset rule](./interface/model-files/README.md#superset-rule) governs how other layers amend Core files.

## Dependency rule

- **No implementation references.** Don't mention implementation repositories, package names, functions, languages or libraries in requirements. If an example is needed, use pseudocode or JSON.
- **No corpus references.** Don't mention specific corpora or their ids. Examples use placeholder ULIDs such as `01EXAMPLE…`.
- Imp is a peer spec (`imp-spec`), and linking to it is fine.

## Wording

- Model and interface docs use **must / should / may** for requirements.
- Architecture docs are advisory. When an architecture doc describes something observable from outside, link to the model or interface doc that defines it, and don't restate the rule.

## Template

```markdown
# <Topic>

## Summary

## When to read this

## Requirements            (model / interface)   or   ## Guidance   (architecture)

## Design rationale

## Behavior

## Configuration           (if any)

## See also
```

Sections for quick starts, verification commands and implementation pointers belong in implementation repositories, not here.

## Adding a doc

1. Create it in the right part, using the template.
2. Add a row to [`docs/README.md`](./README.md) and to the routing table in root [`AGENTS.md`](../AGENTS.md).
