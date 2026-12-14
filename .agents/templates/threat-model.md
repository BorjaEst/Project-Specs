# Threat Model

Identifies what an attacker would target, which controls exist, and which gaps remain.
Pairs with the `security-engineering` skill. Use during design, and again whenever trust boundaries or data classification change.

## 1. Metadata

| Field            | Value                    |
| ---------------- | ------------------------ |
| System / feature | `<name>`                 |
| Author           | `<name>`                 |
| Date             | `<YYYY-MM-DD>`           |
| Version          | `<1.0>`                  |
| Reviewers        | `<names>`                |
| Design reference | `<technical conception>` |

## 2. Scope

In scope: `<components, interfaces, data stores examined>`
Out of scope: `<what was not examined and why>`
Assumptions: `<platform, provider, or upstream controls taken as given>`

## 3. Trust Boundaries

| ID   | Boundary                    | Between                              | Crossed by              | Authentication at boundary | Validation at boundary         |
| ---- | --------------------------- | ------------------------------------ | ----------------------- | -------------------------- | ------------------------------ |
| TB-1 | `<internet edge>`           | `<untrusted client and application>` | `<HTTP requests>`       | `<mechanism>`              | `<input validation performed>` |
| TB-2 | `<tenant boundary>`         | `<tenant A and tenant B data>`       | `<queries>`             | `<session tenant claim>`   | `<scoping enforced where>`     |
| TB-3 | `<service to data store>`   | `<application and database>`         | `<queries>`             | `<credentials>`            | `<parameterisation>`           |
| TB-4 | `<third-party integration>` | `<system and external provider>`     | `<API calls, webhooks>` | `<keys, signatures>`       | `<payload verification>`       |

## 4. Data Flows

| ID   | Flow     | From       | To              | Crosses  | Data carried      | Protection in transit           |
| ---- | -------- | ---------- | --------------- | -------- | ----------------- | ------------------------------- |
| DF-1 | `<name>` | `<source>` | `<destination>` | `<TB-1>` | `<data elements>` | `<transport security, signing>` |

## 5. Assets and Classification

| Asset     | Classification                                        | Where stored | Where transmitted | Impact if disclosed | Impact if altered | Impact if unavailable |
| --------- | ----------------------------------------------------- | ------------ | ----------------- | ------------------- | ----------------- | --------------------- |
| `<asset>` | `<public / internal / personal / regulated / secret>` | `<store>`    | `<flows>`         | `<consequence>`     | `<consequence>`   | `<consequence>`       |

## 6. Threats (STRIDE)

Score = impact x likelihood, each rated 1-5. Any score of 12 or above requires an action with an owner and date.

| ID   | Category               | Threat                                                    | Boundary | Asset            | Impact 1-5 | Likelihood 1-5 | Score | Existing control | Gap                 | Action     | Owner    |
| ---- | ---------------------- | --------------------------------------------------------- | -------- | ---------------- | ---------- | -------------- | ----- | ---------------- | ------------------- | ---------- | -------- |
| T-01 | Spoofing               | `<attacker impersonates a legitimate actor>`              | `<TB-1>` | `<asset>`        | `<n>`      | `<n>`          | `<n>` | `<control>`      | `<what is missing>` | `<action>` | `<name>` |
| T-02 | Tampering              | `<attacker modifies data in transit or at rest>`          | `<TB-3>` | `<asset>`        | `<n>`      | `<n>`          | `<n>` | `<control>`      | `<gap>`             | `<action>` | `<name>` |
| T-03 | Repudiation            | `<actor denies performing an action, no reliable record>` | `<TB-1>` | `<audit log>`    | `<n>`      | `<n>`          | `<n>` | `<control>`      | `<gap>`             | `<action>` | `<name>` |
| T-04 | Information disclosure | `<data of one tenant readable by another>`                | `<TB-2>` | `<asset>`        | `<n>`      | `<n>`          | `<n>` | `<control>`      | `<gap>`             | `<action>` | `<name>` |
| T-05 | Denial of service      | `<resource exhaustion by unbounded request or query>`     | `<TB-1>` | `<availability>` | `<n>`      | `<n>`          | `<n>` | `<control>`      | `<gap>`             | `<action>` | `<name>` |
| T-06 | Elevation of privilege | `<actor performs an action reserved to a higher role>`    | `<TB-2>` | `<asset>`        | `<n>`      | `<n>`          | `<n>` | `<control>`      | `<gap>`             | `<action>` | `<name>` |

## 7. Abuse Cases

Written from the attacker's point of view, with the detection that should catch them.

| ID   | Actor                  | Goal                                              | Method                               | Preconditions needed            | Detection signal                             | Prevention                                 |
| ---- | ---------------------- | ------------------------------------------------- | ------------------------------------ | ------------------------------- | -------------------------------------------- | ------------------------------------------ |
| AB-1 | `<external attacker>`  | `<obtain another tenant's records>`               | `<manipulate identifier in request>` | `<valid session in any tenant>` | `<authorisation denial rate per actor>`      | `<server-side tenant scoping>`             |
| AB-2 | `<authenticated user>` | `<escalate to administrative action>`             | `<call unguarded endpoint directly>` | `<knowledge of endpoint>`       | `<privileged action by non-privileged role>` | `<authorisation check per endpoint>`       |
| AB-3 | `<insider>`            | `<exfiltrate data in bulk>`                       | `<export or repeated queries>`       | `<legitimate access>`           | `<volume anomaly per actor>`                 | `<rate limits, export audit>`              |
| AB-4 | `<automated script>`   | `<enumerate accounts or brute force credentials>` | `<high-volume requests>`             | `<none>`                        | `<failed authentication rate>`               | `<throttling, lockout, generic responses>` |

## 8. Security Requirements Produced

Each threat with a gap produces a requirement that enters the specification and the test suite.

| ID     | Requirement                              | Addresses      | Verification              | Test ID    |
| ------ | ---------------------------------------- | -------------- | ------------------------- | ---------- |
| SR-001 | The system shall `<enforceable control>` | `<T-04>`       | `<test, review, or scan>` | `<TC-0NN>` |
| SR-002 | The system shall `<enforceable control>` | `<T-06, AB-2>` | `<test>`                  | `<TC-0NN>` |

## 9. Residual Risk

Risks knowingly retained after the planned actions.

| ID       | Residual risk          | Score after mitigation | Why retained                        | Accepted by       | Review date    |
| -------- | ---------------------- | ---------------------- | ----------------------------------- | ----------------- | -------------- |
| `<T-05>` | `<remaining exposure>` | `<n>`                  | `<cost, feasibility, low exposure>` | `<name and role>` | `<YYYY-MM-DD>` |

## 10. Follow-Up

| Action                           | Owner    | Due            | Status          |
| -------------------------------- | -------- | -------------- | --------------- |
| `<action from the threat table>` | `<name>` | `<YYYY-MM-DD>` | `<open / done>` |

## 11. Review Trigger

Re-run this model when any of the following occurs.

| Trigger                                | Example                                   |
| -------------------------------------- | ----------------------------------------- |
| New trust boundary                     | `<new integration, new client type>`      |
| Data classification change             | `<personal or regulated data introduced>` |
| Authentication or authorisation change | `<new role, new identity provider>`       |
| Incident                               | `<security event affecting this system>`  |
| Scheduled review                       | `<cadence>`                               |
