# Acceptance Criteria

Turns a requirement into observable pass/fail conditions written as Given / When / Then.
Pairs with the `requirements-engineering` and `test-engineering` skills. Use before implementation starts, not after.

## 1. Subject

| Field       | Value                               |
| ----------- | ----------------------------------- |
| Requirement | `<FR-001>`                          |
| Use case    | `<UC-001>`                          |
| Author      | `<name>`                            |
| Date        | `<YYYY-MM-DD>`                      |
| Status      | `<draft / agreed with stakeholder>` |

## 2. Writing Rules

| Clause | Contains                                                                | Does not contain                          |
| ------ | ----------------------------------------------------------------------- | ----------------------------------------- |
| Given  | The starting state: data, actor, permissions, tenant, time              | Actions                                   |
| When   | Exactly one action or event                                             | Multiple steps, internal calls            |
| Then   | Observable outcome: response, state change, message, event, audit entry | Implementation detail, database internals |

Additional rules:

- One criterion, one behaviour. Use And sparingly and never to join two independent outcomes.
- State the actor and the tenant explicitly whenever authorization or isolation is involved.
- Every value is concrete: use `<42>` and `<2026-01-31>`, not "some" or "a large number".
- A criterion nobody can execute is not a criterion. If it cannot be observed, rewrite it.
- Negative and boundary criteria are mandatory, not optional extras.

## 3. Coverage Requirement

A requirement is not fully specified until each category below has at least one criterion, or an explicit note stating why it does not apply.

| Category      | Purpose                                       | Minimum |
| ------------- | --------------------------------------------- | ------- |
| Happy path    | The intended outcome under normal conditions  | 1       |
| Negative      | Invalid input, invalid state, rejected action | 1       |
| Boundary      | Values at, just below, and just above a limit | 1       |
| Authorization | Actor without the required permission         | 1       |
| Wrong tenant  | Actor acting on another tenant's data         | 1       |
| Concurrency   | Two actors or requests colliding              | 1       |

## 4. Criteria

| ID     | Category      | Given                                                              | When                                | Then                                                                                                        | Test ID    |
| ------ | ------------- | ------------------------------------------------------------------ | ----------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------- |
| AC-001 | Happy path    | `<valid actor, valid state, required data present>`                | `<the actor performs the action>`   | `<the result is created and returned with status success>`                                                  | `<TC-001>` |
| AC-002 | Negative      | `<valid actor, required field missing or malformed>`               | `<the actor submits the action>`    | `<the action is rejected, a field-level message identifies the problem, and no record is written>`          | `<TC-002>` |
| AC-003 | Negative      | `<the target record is in state that forbids the action>`          | `<the actor performs the action>`   | `<the action is rejected with a state-conflict response and the record is unchanged>`                       | `<TC-003>` |
| AC-004 | Boundary      | `<a value exactly at the allowed maximum>`                         | `<the actor submits it>`            | `<the action succeeds>`                                                                                     | `<TC-004>` |
| AC-005 | Boundary      | `<a value one unit above the allowed maximum>`                     | `<the actor submits it>`            | `<the action is rejected and the limit is stated in the message>`                                           | `<TC-005>` |
| AC-006 | Boundary      | `<an empty collection or zero-value input>`                        | `<the actor performs the action>`   | `<the defined behaviour occurs without error>`                                                              | `<TC-006>` |
| AC-007 | Authorization | `<an authenticated actor whose role lacks the permission>`         | `<the actor performs the action>`   | `<the action is denied, no state changes, and an audit entry records actor, action, and denial>`            | `<TC-007>` |
| AC-008 | Authorization | `<an unauthenticated caller>`                                      | `<the action is attempted>`         | `<the request is rejected before any business logic runs>`                                                  | `<TC-008>` |
| AC-009 | Wrong tenant  | `<an actor of tenant A and a record belonging to tenant B>`        | `<the actor requests the record>`   | `<the response is not-found, identical to a nonexistent record, and no attribute of tenant B is disclosed>` | `<TC-009>` |
| AC-010 | Wrong tenant  | `<an actor of tenant A and a record of tenant B>`                  | `<the actor attempts to modify it>` | `<the modification is rejected, tenant B's record is unchanged, and the attempt is audited>`                | `<TC-010>` |
| AC-011 | Concurrency   | `<two actors holding the same version of a record>`                | `<both submit a change>`            | `<the first succeeds and the second is rejected as a version conflict with no lost update>`                 | `<TC-011>` |
| AC-012 | Concurrency   | `<the same request submitted twice with the same idempotency key>` | `<both reach the system>`           | `<exactly one effect occurs and both callers receive the same result>`                                      | `<TC-012>` |

## 5. Non-Functional Criteria

| ID     | Attribute   | Given                                       | When                          | Then                                                                     | Measured by            |
| ------ | ----------- | ------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------ | ---------------------- |
| AC-N01 | Performance | `<dataset of N records under nominal load>` | `<the action is executed>`    | `<the response completes within `<value>` at the 95th percentile>`       | `<measurement method>` |
| AC-N02 | Audit       | `<any state-changing action>`               | `<it completes or is denied>` | `<an audit entry records actor, tenant, action, outcome, and timestamp>` | `<log inspection>`     |

## 6. Explicitly Not Applicable

| Category     | Reason                                      | Approved by |
| ------------ | ------------------------------------------- | ----------- |
| `<category>` | `<why it cannot occur in this requirement>` | `<name>`    |

## 7. Agreement

| Role                      | Name     | Date           | Agreed       |
| ------------------------- | -------- | -------------- | ------------ |
| Requester / product owner | `<name>` | `<YYYY-MM-DD>` | `<yes / no>` |
| Implementer               | `<name>` | `<YYYY-MM-DD>` | `<yes / no>` |
| Tester                    | `<name>` | `<YYYY-MM-DD>` | `<yes / no>` |
