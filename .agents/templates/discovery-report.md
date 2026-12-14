# Discovery Report

Captures what is known, assumed, undecided, and proposed at the start of an engagement.
Pairs with the `project-discovery` skill. Use before any estimate, architecture, or commitment is given.

## 1. Metadata

| Field            | Value                                            |
| ---------------- | ------------------------------------------------ |
| Project          | `<project name>`                                 |
| Client / sponsor | `<name, role>`                                   |
| Author / date    | `<name>` / `<YYYY-MM-DD>`                        |
| Version / status | `<0.1>` / `<draft / reviewed / approved>`        |
| Sources          | `<interviews, documents, code, demos consulted>` |

## 2. Problem Statement

`<one paragraph: what hurts today, who it hurts, and what changes if it is solved>`

Current workaround: `<how the problem is handled today>`. Cost of doing nothing: `<time, money, risk, or opportunity lost>`

## 3. Knowledge Classification

Every statement carries one label. Nothing is promoted without evidence.

### 3.1 Verified facts

| ID    | Statement | Evidence                                          | Verified by | Date           |
| ----- | --------- | ------------------------------------------------- | ----------- | -------------- |
| F-001 | `<fact>`  | `<document, screenshot, query result, code path>` | `<name>`    | `<YYYY-MM-DD>` |

### 3.2 Assumptions

| ID    | Assumption     | Impact if false | How to verify           | Owner    |
| ----- | -------------- | --------------- | ----------------------- | -------- |
| A-001 | `<assumption>` | `<consequence>` | `<verification action>` | `<name>` |

### 3.3 Open decisions

| ID    | Decision needed | Options                 | Decision owner | Needed by      |
| ----- | --------------- | ----------------------- | -------------- | -------------- |
| D-001 | `<question>`    | `<option A / option B>` | `<name>`       | `<YYYY-MM-DD>` |

### 3.4 Proposals

| ID    | Proposal     | Rationale | Depends on | Status                            |
| ----- | ------------ | --------- | ---------- | --------------------------------- |
| P-001 | `<approach>` | `<why>`   | `<D-001>`  | `<offered / accepted / rejected>` |

## 4. Actors

| Actor    | Type                       | Goals              | Volume    | Notes                      |
| -------- | -------------------------- | ------------------ | --------- | -------------------------- |
| `<role>` | `<human / system / batch>` | `<what they need>` | `<count>` | `<access level, location>` |

## 5. Scope

| In scope       | Out of scope            | Deferred to later phase          |
| -------------- | ----------------------- | -------------------------------- |
| `<capability>` | `<explicitly excluded>` | `<postponed, with target phase>` |

## 6. Data and Ownership

| Data set   | Owner              | Source of truth | Sensitivity                                  | Retention    |
| ---------- | ------------------ | --------------- | -------------------------------------------- | ------------ |
| `<entity>` | `<team or system>` | `<system>`      | `<public / internal / personal / regulated>` | `<duration>` |

## 7. Integrations

| System     | Direction                              | Protocol                  | Auth       | Rate limits | Failure behaviour      | Contact   |
| ---------- | -------------------------------------- | ------------------------- | ---------- | ----------- | ---------------------- | --------- |
| `<system>` | `<inbound / outbound / bidirectional>` | `<REST, queue, file, DB>` | `<method>` | `<limit>`   | `<expected on outage>` | `<owner>` |

## 8. Constraints

| Type               | Constraint     | Source                       | Negotiable   |
| ------------------ | -------------- | ---------------------------- | ------------ |
| Technical          | `<constraint>` | `<who imposed it>`           | `<yes / no>` |
| Legal / regulatory | `<constraint>` | `<regulation>`               | `<yes / no>` |
| Budget / deadline  | `<constraint>` | `<sponsor, business driver>` | `<yes / no>` |

## 9. Scale and Performance Expectations

| Dimension      | Today  | Expected in 12 months | Notes              |
| -------------- | ------ | --------------------- | ------------------ |
| Active users   | `<n>`  | `<n>`                 | `<peak periods>`   |
| Requests / day | `<n>`  | `<n>`                 | `<peak ratio>`     |
| Data volume    | `<n>`  | `<n>`                 | `<growth driver>`  |
| Latency target | `<ms>` | `<ms>`                | `<measured where>` |

## 10. Operations

| Topic                  | Current state                       | Target                              |
| ---------------------- | ----------------------------------- | ----------------------------------- |
| Hosting and deployment | `<environment, process, frequency>` | `<environment, process, frequency>` |
| Monitoring             | `<tooling>`                         | `<tooling>`                         |
| On-call / support      | `<hours, owner>`                    | `<hours, owner>`                    |
| Backup and restore     | `<policy, last tested>`             | `<policy, cadence>`                 |

## 11. Security and Tenancy

| Topic                        | Answer                                                |
| ---------------------------- | ----------------------------------------------------- |
| Tenancy model                | `<single tenant / shared schema / schema per tenant>` |
| Tenant isolation enforcement | `<query layer, database, application>`                |
| Authentication               | `<mechanism>`                                         |
| Authorisation model          | `<roles, permissions, ownership rules>`               |
| Personal data handled        | `<categories and regulatory regime>`                  |
| Audit requirements           | `<what must be logged and kept>`                      |

## 12. Delivery Milestones

| Milestone | Content   | Target date    | Depends on     | Acceptance                |
| --------- | --------- | -------------- | -------------- | ------------------------- |
| M1        | `<scope>` | `<YYYY-MM-DD>` | `<dependency>` | `<how it is judged done>` |

## 13. Risk Register

Score = impact x likelihood. Address any score of 12 or above before committing.

| ID    | Risk     | Impact 1-5 | Likelihood 1-5 | Score | Mitigation | Owner    |
| ----- | -------- | ---------- | -------------- | ----- | ---------- | -------- |
| R-001 | `<risk>` | `<n>`      | `<n>`          | `<n>` | `<action>` | `<name>` |

## 14. Open Decisions Blocking Work and Next Steps

| Item       | Type                  | Blocks / consequence of delay | Owner    | Needed by      |
| ---------- | --------------------- | ----------------------------- | -------- | -------------- |
| `<D-001>`  | `<blocking decision>` | `<work item that stalls>`     | `<name>` | `<YYYY-MM-DD>` |
| `<action>` | `<next step>`         | `<what it unblocks>`          | `<name>` | `<YYYY-MM-DD>` |
