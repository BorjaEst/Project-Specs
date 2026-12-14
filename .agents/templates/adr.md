# ADR-`<NNN>`: `<Decision Title>`

Records one architectural decision, the options weighed, and the consequences accepted.
Pairs with the `architecture-design` skill. Use whenever a choice is expensive to reverse or will be questioned later.

## 1. Status

| Field                      | Value                                             |
| -------------------------- | ------------------------------------------------- |
| Number / date              | `<ADR-001>` / `<YYYY-MM-DD>`                      |
| Status                     | `<proposed / accepted / superseded / deprecated>` |
| Deciders                   | `<names and roles>`                               |
| Consulted                  | `<names, teams>`                                  |
| Supersedes / superseded by | `<ADR-000 or none>` / `<ADR-00N or none>`         |

## 2. Context

`<Two to five sentences: the situation, the forces at play, and why a decision is needed now. State facts, not preferences. Include the constraints that are not negotiable.>`

Relevant requirements: `<FR-001, NFR-003>`
Relevant risks: `<R-002>`

## 3. Decision Drivers

Ordered by weight. The first driver decides ties.

| Rank | Driver     | Why it matters           | Measurable                   |
| ---- | ---------- | ------------------------ | ---------------------------- |
| 1    | `<driver>` | `<consequence if unmet>` | `<threshold or observation>` |
| 2    | `<driver>` | `<consequence if unmet>` | `<threshold or observation>` |
| 3    | `<driver>` | `<consequence if unmet>` | `<threshold or observation>` |

## 4. Considered Options

### Option A: `<name>`

`<one or two sentences describing the option concretely>`

| Pros                                 | Cons                          |
| ------------------------------------ | ----------------------------- |
| `<advantage against a named driver>` | `<cost, limitation, or risk>` |
| `<advantage>`                        | `<cost>`                      |

Estimated cost: `<effort, licence, operational>`
Reversibility: `<easy / moderate / hard, and why>`

### Option B: `<name>`

`<one or two sentences>`

| Pros          | Cons     |
| ------------- | -------- |
| `<advantage>` | `<cost>` |
| `<advantage>` | `<cost>` |

Estimated cost: `<effort, licence, operational>`
Reversibility: `<easy / moderate / hard, and why>`

### Option C: `<name or "do nothing / keep current approach">`

`<one or two sentences>`

| Pros          | Cons     |
| ------------- | -------- |
| `<advantage>` | `<cost>` |

## 5. Comparison

| Driver       | Option A       | Option B       | Option C       |
| ------------ | -------------- | -------------- | -------------- |
| `<driver 1>` | `<assessment>` | `<assessment>` | `<assessment>` |
| `<driver 2>` | `<assessment>` | `<assessment>` | `<assessment>` |
| `<driver 3>` | `<assessment>` | `<assessment>` | `<assessment>` |

## 6. Decision Outcome

Chosen: **`<Option X>`**

Rationale: `<why this option wins on the highest-ranked drivers, and what was traded away to get there>`

## 7. Positive Consequences

| Consequence     | Benefits which driver | Observable when         |
| --------------- | --------------------- | ----------------------- |
| `<consequence>` | `<driver>`            | `<milestone or metric>` |

## 8. Negative Consequences

This section is mandatory. A decision with no stated downside has not been examined.

| Consequence                   | Who absorbs it              | Severity                | Mitigation         | Accepted by |
| ----------------------------- | --------------------------- | ----------------------- | ------------------ | ----------- |
| `<what gets worse or harder>` | `<team, users, operations>` | `<low / medium / high>` | `<action or none>` | `<name>`    |
| `<capability given up>`       | `<who>`                     | `<severity>`            | `<action or none>` | `<name>`    |

## 9. Risks Introduced

| ID        | Risk                              | Impact 1-5 | Likelihood 1-5 | Score | Mitigation | Owner    |
| --------- | --------------------------------- | ---------- | -------------- | ----- | ---------- | -------- |
| `<R-010>` | `<risk created by this decision>` | `<n>`      | `<n>`          | `<n>` | `<action>` | `<name>` |

## 10. Validation

How we would learn this decision was wrong, before it becomes expensive.

| Signal              | Threshold                               | Measured by    | Review date    | If triggered                               |
| ------------------- | --------------------------------------- | -------------- | -------------- | ------------------------------------------ |
| `<metric or event>` | `<value that invalidates the decision>` | `<instrument>` | `<YYYY-MM-DD>` | `<revisit, escalate, or execute fallback>` |

Fallback if invalidated: `<what we would do instead and its cost at that point>`

## 11. Implementation Notes

| Item                    | Detail                |
| ----------------------- | --------------------- |
| Affected components     | `<list>`              |
| Migration needed        | `<yes: outline / no>` |
| Documentation to update | `<list>`              |
| Follow-up work          | `<items and owners>`  |

## 12. Links

| Type               | Reference                                     |
| ------------------ | --------------------------------------------- |
| Requirement        | `<FR-001>`                                    |
| Design document    | `<technical conception section>`              |
| Related ADR        | `<ADR-00N>`                                   |
| External reference | `<standard, benchmark, vendor documentation>` |
| Discussion record  | `<meeting note, issue, thread>`               |
