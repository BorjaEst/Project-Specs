# Use Case: `<UC-001 - Name>`

Describes one goal-directed interaction between an actor and the system, including how it fails.
Pairs with the `requirements-engineering` skill. Use for any interaction whose flow is non-trivial or whose failures matter.

## 1. Identification

| Field                | Value                                     |
| -------------------- | ----------------------------------------- |
| ID                   | `<UC-001>`                                |
| Name                 | `<verb phrase, actor's goal>`             |
| Primary actor        | `<role>`                                  |
| Secondary actors     | `<systems or roles involved>`             |
| Goal                 | `<what the actor achieves, one sentence>` |
| Scope                | `<system or module>`                      |
| Level                | `<user goal / subfunction>`               |
| Frequency            | `<expected executions per period>`        |
| Priority             | `<Must / Should / Could>`                 |
| Requirements covered | `<FR-001, FR-002>`                        |

## 2. Preconditions

| ID    | Condition                                       | Verified by                              |
| ----- | ----------------------------------------------- | ---------------------------------------- |
| PRE-1 | `<state that must hold before the flow starts>` | `<system check or actor responsibility>` |
| PRE-2 | `<actor is authenticated with role X>`          | `<auth layer>`                           |

## 3. Trigger

`<the event that starts the use case: user action, schedule, incoming message>`

## 4. Main Flow

| Step | Actor      | Action                        | System response                       |
| ---- | ---------- | ----------------------------- | ------------------------------------- |
| 1    | `<actor>`  | `<action>`                    | `<observable response>`               |
| 2    | `<system>` | `<validation or computation>` | `<observable response>`               |
| 3    | `<actor>`  | `<action>`                    | `<observable response>`               |
| 4    | `<system>` | `<persist and confirm>`       | `<confirmation shown, event emitted>` |

## 5. Alternate Flows

Alternate flows still reach the goal by a different route.

| ID    | Branches at step | Condition     | Steps                    | Rejoins at                     |
| ----- | ---------------- | ------------- | ------------------------ | ------------------------------ |
| ALT-1 | `<2>`            | `<condition>` | `<what happens instead>` | `<step 4 / ends successfully>` |
| ALT-2 | `<3>`            | `<condition>` | `<what happens instead>` | `<step 4>`                     |

## 6. Exception Flows

Exception flows do not reach the goal. Each states the actor-visible outcome and the system state left behind.

| ID    | Occurs at step | Condition                                    | System response                             | Actor sees                             | Final state          | Recovery                        |
| ----- | -------------- | -------------------------------------------- | ------------------------------------------- | -------------------------------------- | -------------------- | ------------------------------- |
| EXC-1 | `<1>`          | `<invalid input>`                            | `<reject, no write>`                        | `<field-level message>`                | `<unchanged>`        | `<correct and retry>`           |
| EXC-2 | `<2>`          | `<actor lacks permission>`                   | `<deny, audit event>`                       | `<generic denial>`                     | `<unchanged>`        | `<request access>`              |
| EXC-3 | `<3>`          | `<record belongs to another tenant>`         | `<treat as not found, audit>`               | `<not found>`                          | `<unchanged>`        | `<none>`                        |
| EXC-4 | `<4>`          | `<dependency unavailable>`                   | `<abort transaction, retry policy applies>` | `<temporary failure notice>`           | `<no partial write>` | `<automatic retry then manual>` |
| EXC-5 | `<4>`          | `<concurrent modification by another actor>` | `<detect version conflict>`                 | `<conflict notice with current state>` | `<unchanged>`        | `<reload and resubmit>`         |

## 7. Postconditions

| Outcome | State after                                                         |
| ------- | ------------------------------------------------------------------- |
| Success | `<entities created or changed, events emitted, notifications sent>` |
| Failure | `<no partial state; what is guaranteed unchanged>`                  |

## 8. Business Rules Referenced

| Rule ID    | Rule          | Applied at step |
| ---------- | ------------- | --------------- |
| `<BR-001>` | `<statement>` | `<2>`           |

## 9. Data Involved

| Entity     | Read         | Written      | Sensitivity        | Notes                  |
| ---------- | ------------ | ------------ | ------------------ | ---------------------- |
| `<entity>` | `<yes / no>` | `<yes / no>` | `<classification>` | `<fields of interest>` |

## 10. Non-Functional Notes

| Attribute     | Requirement                          | Threshold     |
| ------------- | ------------------------------------ | ------------- |
| Response time | `<perceived by actor>`               | `<value>`     |
| Concurrency   | `<expected simultaneous executions>` | `<value>`     |
| Audit         | `<what must be recorded>`            | `<retention>` |
| Accessibility | `<applicable standard>`              | `<level>`     |

## 11. Acceptance Criteria

| ID   | Given                        | When                    | Then                          | Covers        |
| ---- | ---------------------------- | ----------------------- | ----------------------------- | ------------- |
| AC-1 | `<precondition>`             | `<main flow executed>`  | `<postcondition observed>`    | `<main flow>` |
| AC-2 | `<precondition>`             | `<alternate condition>` | `<goal still reached>`        | `<ALT-1>`     |
| AC-3 | `<precondition>`             | `<invalid input>`       | `<rejected, state unchanged>` | `<EXC-1>`     |
| AC-4 | `<actor without permission>` | `<action attempted>`    | `<denied and audited>`        | `<EXC-2>`     |
| AC-5 | `<record of another tenant>` | `<action attempted>`    | `<not found, no leak>`        | `<EXC-3>`     |

## 12. Test References

| Test ID    | Level                        | Covers   | Automated    |
| ---------- | ---------------------------- | -------- | ------------ |
| `<TC-001>` | `<unit / integration / E2E>` | `<AC-1>` | `<yes / no>` |

## 13. Open Questions

| ID  | Question     | Owner    | Needed by      |
| --- | ------------ | -------- | -------------- |
| Q-1 | `<question>` | `<name>` | `<YYYY-MM-DD>` |
