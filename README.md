# tome-spec

Language-neutral specification for **Core Tome**.

## What is Core Tome?

**Core Tome** is a graph data model for git-tracked knowledge corpora, plus the means of working with it:

- **Nodes** with properties and a markdown body, identified by ULIDs.
- **Relationships**: ordered pairs of nodes, typed by a registry of **relationship types**. Each type has two **relational roles**.
- An **ontology** that gives relationship types their traits and meaning.
- **Corpora**: content roots stored as plain text files, which can be mixed into one session.
- **Querying** with [Imp](https://github.com/silentorb/imp-spec) graphs.
- **Access**: identity and authorization.
- A server configuration and an HTTP API for reading and writing all of the above.

### Doc Tome

**Doc Tome** is a separate layer built on Core Tome: a documentation system and editor. It covers pages, table views, page blocks, body link semantics, computed properties, sequencing and static-site publishing. Doc Tome uses Core Tome's model and may add its own files, fields and routes. Its rules are in [docs/model/overview.md](./docs/model/overview.md#core-tome-and-doc-tome).

**This repository specifies Core Tome only.** It names Doc Tome where the boundary matters, but doesn't specify it.

("Core Tome" and "Doc Tome" are working titles.)

## Layout

| Path | Role |
| --- | --- |
| [`AGENTS.md`](./AGENTS.md) | Agent router. Start here |
| [`docs/model/`](./docs/model/) | **Model**: what things are and the rules they obey (conceptual) |
| [`docs/interface/`](./docs/interface/) | **Interface**: exact file formats, configuration and HTTP API (reference) |
| [`docs/architecture/`](./docs/architecture/) | **Architecture**: guidance for building a Core Tome server (advisory) |
| [`docs/authoring.md`](./docs/authoring.md) | How to write and change these specs |

## Audience

People and agents who:
- build a Core Tome server in any language;
- write tools that read or write Core Tome corpora directly;
- build clients or layers (such as Doc Tome) on top of a Core Tome server.

Implementations live in their own repositories and link here. This repository doesn't depend on any implementation, and implementations don't need it to build or run.
