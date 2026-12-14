# Technical Conception

Describes how the system satisfies the functional specification: structure, state, contracts, and failure behaviour.
Pairs with the `software-conception` and `architecture-design` skills. Use after requirements are approved and before implementation.

## 1. Metadata

| Field                | Value                                  |
| -------------------- | -------------------------------------- |
| System / module      | `<name>`                               |
| Author / date        | `<name>` / `<YYYY-MM-DD>`              |
| Version              | `<1.0>`                                |
| Source specification | `<functional specification reference>` |
| Related ADRs         | `<ADR-001, ADR-002>`                   |

## 2. Design Overview

`<two to four sentences: the shape of the solution and the single most important design decision>`. Key quality drivers: `<the two or three attributes that shaped this design>`

## 3. Domain Model

| Concept     | Definition                         | Invariants                | Lifecycle owner |
| ----------- | ---------------------------------- | ------------------------- | --------------- |
| `<concept>` | `<meaning in the business domain>` | `<what must always hold>` | `<component>`   |

Bounded contexts: `<context name: responsibility, and what it explicitly does not own>`

## 4. Entities and Ownership

| Entity     | Attributes (key)   | Owning component | Written by    | Read by        | Consistency           |
| ---------- | ------------------ | ---------------- | ------------- | -------------- | --------------------- |
| `<entity>` | `<id, attributes>` | `<component>`    | `<component>` | `<components>` | `<strong / eventual>` |

## 5. State Machines

### 5.1 `<Entity>` states

| From      | Event     | Guard         | To        | Side effects               | Failure handling            |
| --------- | --------- | ------------- | --------- | -------------------------- | --------------------------- |
| `<state>` | `<event>` | `<condition>` | `<state>` | `<emitted events, writes>` | `<what happens on failure>` |

Illegal transitions are rejected and audited. Terminal states: `<list>`.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: submit
    Submitted --> Approved: approve
    Submitted --> Rejected: reject
    Approved --> [*]
```

## 6. Workflows

| Step | Actor / component | Action     | Data changed      | Failure mode                          | Recovery                     |
| ---- | ----------------- | ---------- | ----------------- | ------------------------------------- | ---------------------------- |
| 1    | `<component>`     | `<action>` | `<entity fields>` | `<timeout, rejection, partial write>` | `<retry, compensate, abort>` |
| 2    | `<component>`     | `<action>` | `<entity fields>` | `<failure mode>`                      | `<recovery>`                 |

Idempotency: `<key used and how duplicates are detected>`. Transaction boundary: `<where atomicity starts and ends>`

## 7. Interface Contracts

| Interface | Direction              | Input                | Output               | Errors                | Auth          | Idempotent   | Version policy                        |
| --------- | ---------------------- | -------------------- | -------------------- | --------------------- | ------------- | ------------ | ------------------------------------- |
| `<name>`  | `<inbound / outbound>` | `<fields and types>` | `<fields and types>` | `<codes and meaning>` | `<mechanism>` | `<yes / no>` | `<additive only, deprecation window>` |

Contract stability: consumers of `<interface>` are `<list>`; breaking changes require `<process>`.

## 8. Data Design and Migrations

| Store     | Purpose           | Schema notes       | Indexes                    | Retention  |
| --------- | ----------------- | ------------------ | -------------------------- | ---------- |
| `<store>` | `<what it holds>` | `<key structures>` | `<index and query served>` | `<policy>` |

| Migration | Change            | Reversible   | Backfill     | Downtime            | Rollback procedure |
| --------- | ----------------- | ------------ | ------------ | ------------------- | ------------------ |
| `<M-001>` | `<schema change>` | `<yes / no>` | `<strategy>` | `<none / duration>` | `<steps>`          |

Expand-and-contract sequence: `<write both, backfill, switch reads, drop old>` where the change is not reversible in place.

## 9. Failure Handling

| Dependency     | Failure mode                      | Detection                             | Response                                   | User impact        | Data impact                |
| -------------- | --------------------------------- | ------------------------------------- | ------------------------------------------ | ------------------ | -------------------------- |
| `<dependency>` | `<unavailable, slow, wrong data>` | `<timeout, health check, validation>` | `<retry with backoff, degrade, fail fast>` | `<visible effect>` | `<none, delayed, partial>` |

Retry policy: `<attempts, backoff, jitter, maximum total time>`. Circuit breaking: `<threshold, open duration, half-open probe>`. Permanent failures: `<destination and alerting>`

## 10. Security Design

| Concern                        | Control                        | Enforcement point          |
| ------------------------------ | ------------------------------ | -------------------------- |
| Authentication / authorisation | `<mechanism and model>`        | `<component>`              |
| Tenant isolation               | `<how scoping is guaranteed>`  | `<query layer / database>` |
| Secrets                        | `<storage and rotation>`       | `<component>`              |
| Audit                          | `<events recorded, retention>` | `<component>`              |

## 11. Deployment Topology

| Component     | Runtime                     | Instances | Scaling trigger          | Persistent state    | Network exposure           |
| ------------- | --------------------------- | --------- | ------------------------ | ------------------- | -------------------------- |
| `<component>` | `<container, function, VM>` | `<count>` | `<metric and threshold>` | `<yes: store / no>` | `<public, internal, none>` |

Environments: `<development, staging, production and how they differ>`

## 12. Observability

| Signal             | Name            | Type                            | Threshold / alert   | Owner    |
| ------------------ | --------------- | ------------------------------- | ------------------- | -------- |
| `<business event>` | `<metric name>` | `<counter / gauge / histogram>` | `<alert condition>` | `<team>` |

Structured log fields on every entry: `<request id, tenant id, actor id, operation, outcome, duration>`. Trace propagation: `<header and boundaries crossed>`

## 13. Traceability

| Requirement | Design element            | Interface / entity      | Test reference |
| ----------- | ------------------------- | ----------------------- | -------------- |
| `<FR-001>`  | `<component or workflow>` | `<interface or entity>` | `<TC-001>`     |
| `<BR-001>`  | `<enforcement point>`     | `<entity invariant>`    | `<TC-004>`     |
| `<NFR-001>` | `<design choice>`         | `<component>`           | `<TC-010>`     |

## 14. Rejected Alternatives and Open Questions

| ID        | Item                       | Type         | Detail                                                     | Owner    |
| --------- | -------------------------- | ------------ | ---------------------------------------------------------- | -------- |
| `<A-001>` | `<alternative considered>` | `<rejected>` | `<reason, and the condition that would change the answer>` | `<name>` |
| `<Q-001>` | `<open question>`          | `<blocking>` | `<what it blocks, needed by YYYY-MM-DD>`                   | `<name>` |
