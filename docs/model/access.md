# Access: identity and authorization

## Summary

Every request acts as a **principal**: an account node id, or anonymous. One **authorizer** decides whether that principal may run a query or make a modification. The default is **deny everything**: access must be granted explicitly. Accounts are **nodes in user corpora**, not rows in a separate database.

## When to read this

- Sessions, sign-in, the current principal
- Choosing or writing an authorizer
- Where identity data is stored

HTTP details: [web-api.md](../interface/web-api.md#identity). Configuration: [server-config.md](../interface/server-config.md#authorization).

## Requirements

### Principal and sessions

- A **principal** is `{ accountNodeId }` or `null` (anonymous).
- An **identity session** binds an opaque session id to an account node id. Creating a session yields the id. Deleting it signs out.
- Sessions are **ephemeral**. They may live in memory or in a cache, and losing them only signs users out.
- When a user corpus is configured, creating a session **must** verify that the account node id is an account in a user corpus.
- An unknown or missing session means an anonymous principal, not an error.

### Authorizer

One **authorizer** per server, with two decisions:

| Decision | Asked for | Input |
| --- | --- | --- |
| **Query** | Every Imp query request | principal, Imp graph, query context |
| **Modification** | Every graph or content modification | principal, a **modification family** (below), payload |

Core modification families: `node.create`, `node.patch`, `node.property`, `node.delete`, `node.archive`, `node.unarchive`, `connection.link`, `connection.unlink`, `connection.property`. Layers may define more families for their own routes.

- **Additive and fail-closed.** With no configuration, the authorizer is **deny-everything**. Access is granted only by configuring or registering a more permissive authorizer, never by leaving one out.
- A deny **must** stop the operation before any write.
- Identity endpoints (health, current principal, sessions, sign-in) are not gated.
- One authorizer handles both decisions. Don't split them into separate providers.

Built-in authorizers that every Core server **should** provide:

| Id | Behavior |
| --- | --- |
| `deny-everything` | Deny all. **The default** |
| `allow-everything` | Allow all. Only when configured explicitly, for example for a local single-operator setup |
| `authorization-model` | Policy read from the corpus ontology (`authorizationModel` / `authorizationPolicy` type tables). Fails closed when no policy can be evaluated |

Selecting `authorization-model` requires at least one corpus to declare `authorizationModel` in `ontology.json`. Otherwise startup **must** fail.

### Identity storage

| Layer | Holds | Durable? |
| --- | --- | --- |
| **User corpora** | Account nodes, permission and role nodes, grant relationships, identity-provider bindings | Yes: corpus text |
| **Identity sessions** | Session id → account node id | No: ephemeral |
| **Design corpora** | Never identity data | — |

- Local caches **must not** be the durable home of accounts, credentials or bindings.
- An **identity-provider binding** maps an external `(issuer, subject)` to an account node. A user corpus declares its binding type table with `ontology.json` `types.idpBinding`. An external subject that is bound to no account **must not** get a session.
- **Authentication providers** (single sign-on and similar protocols) are an extension point. Core defines only the principal and session vocabulary that they produce.

### No modes

Core **must not** have a "multi-user mode" switch. Behavior follows from what is configured: user corpora present or not, an authorizer, an authentication provider.

## Design rationale

- **Deny by default.** An authorization layer that is optional or fails open is a security bug waiting to happen.
- **Accounts as graph nodes.** Grants and membership reuse relationship types and Imp queries, with no separate access-control schema.
- **One authorizer, two methods.** Queries and modifications are different payloads, but one coherent policy has to answer both.

## See also

- [corpora.md](./corpora.md#design-and-user-corpora)
- [model-files/ontology.md](../interface/model-files/ontology.md)
- [web-api.md](../interface/web-api.md)
