# Root Cause Analysis

Explains why an incident happened, what allowed it to reach production, and what will stop the class of failure.
Pairs with the `systematic-debugging` and `release-quality` skills. Use after any incident with customer or data impact.

## 1. Incident Summary

| Field        | Value                          |
| ------------ | ------------------------------ |
| Incident ID  | `<INC-001>`                    |
| Title        | `<what failed, one line>`      |
| Severity     | `<critical / major / minor>`   |
| Detected     | `<YYYY-MM-DD HH:MM, timezone>` |
| Resolved     | `<YYYY-MM-DD HH:MM>`           |
| Duration     | `<hours and minutes>`          |
| Author       | `<name>`                       |
| Participants | `<names and roles>`            |
| Review date  | `<YYYY-MM-DD>`                 |

Summary: `<three to five sentences: what happened, who was affected, how it was resolved. No blame, no speculation.>`

## 2. Timeline

All times in `<timezone>`. Each entry states an observed fact and its source.

| Time      | Event                                             | Actor / system                | Source                  |
| --------- | ------------------------------------------------- | ----------------------------- | ----------------------- |
| `<HH:MM>` | `<triggering change deployed or condition arose>` | `<who or what>`               | `<deployment record>`   |
| `<HH:MM>` | `<first customer or system impact>`               | `<system>`                    | `<metric or report>`    |
| `<HH:MM>` | `<detection: how the team learned of it>`         | `<alert / customer / manual>` | `<source>`              |
| `<HH:MM>` | `<acknowledgement and response start>`            | `<name>`                      | `<channel>`             |
| `<HH:MM>` | `<first mitigation attempted and its effect>`     | `<name>`                      | `<record>`              |
| `<HH:MM>` | `<cause identified>`                              | `<name>`                      | `<evidence>`            |
| `<HH:MM>` | `<fix or rollback applied>`                       | `<name>`                      | `<record>`              |
| `<HH:MM>` | `<service confirmed restored>`                    | `<name>`                      | `<verification method>` |
| `<HH:MM>` | `<data repair completed, if any>`                 | `<name>`                      | `<record>`              |

Key intervals: time to detect `<duration>`, time to acknowledge `<duration>`, time to mitigate `<duration>`, time to resolve `<duration>`.

## 3. Impact

| Dimension                 | Measured impact                                   | Source              |
| ------------------------- | ------------------------------------------------- | ------------------- |
| Users / tenants affected  | `<count and share>`                               | `<query or metric>` |
| Requests failed           | `<count and rate>`                                | `<metric>`          |
| Data lost or corrupted    | `<scope, records, whether recovered>`             | `<query>`           |
| Financial                 | `<estimated>`                                     | `<basis>`           |
| Regulatory or contractual | `<obligations triggered, notifications required>` | `<reference>`       |
| Reputational              | `<external visibility>`                           | `<channel>`         |

## 4. Contributing Factors

Multiple factors normally combine. List each with the evidence that establishes it.

| ID   | Factor     | Category                                                          | Evidence      | Necessary for the incident |
| ---- | ---------- | ----------------------------------------------------------------- | ------------- | -------------------------- |
| CF-1 | `<factor>` | `<code / configuration / process / data / dependency / capacity>` | `<reference>` | `<yes / no>`               |
| CF-2 | `<factor>` | `<category>`                                                      | `<reference>` | `<yes / no>`               |
| CF-3 | `<factor>` | `<category>`                                                      | `<reference>` | `<yes / no>`               |

## 5. Causal Chain

| Why | Question                                | Answer     | Evidence      |
| --- | --------------------------------------- | ---------- | ------------- |
| 1   | Why did `<the observed failure>` occur? | `<answer>` | `<reference>` |
| 2   | Why did `<answer 1>` occur?             | `<answer>` | `<reference>` |
| 3   | Why did `<answer 2>` occur?             | `<answer>` | `<reference>` |
| 4   | Why did `<answer 3>` occur?             | `<answer>` | `<reference>` |
| 5   | Why did `<answer 4>` occur?             | `<answer>` | `<reference>` |

Stop when the next answer would be a person rather than a condition or a system property.

## 6. Root Cause Statement

`<One or two sentences naming the systemic condition that allowed the failure. It describes a property of the system or process, not an individual's error.>`

Class of failure: `<the general category this belongs to, so similar cases can be found>`

## 7. Detection Gap

| Question                           | Answer                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------- |
| How was it detected                | `<alert / customer report / manual observation>`                            |
| Should monitoring have caught it   | `<yes / no>`                                                                |
| Why it did not                     | `<no metric, wrong threshold, alert routed nowhere, signal not aggregated>` |
| Detection delay                    | `<duration between first impact and detection>`                             |
| Signal that existed but was unused | `<metric or log that already contained the evidence>`                       |
| Detection improvement              | `<specific alert, threshold, and destination>`                              |

## 8. Corrective Actions

Actions that remove the root cause. Each has one owner and a date.

| ID   | Action     | Addresses      | Owner    | Due            | Status          | Verification                 |
| ---- | ---------- | -------------- | -------- | -------------- | --------------- | ---------------------------- |
| CA-1 | `<action>` | `<root cause>` | `<name>` | `<YYYY-MM-DD>` | `<open / done>` | `<how completion is proven>` |
| CA-2 | `<action>` | `<CF-2>`       | `<name>` | `<YYYY-MM-DD>` | `<open / done>` | `<proof>`                    |

## 9. Preventive Actions

Actions that stop the class of failure recurring elsewhere.

| ID   | Action                                              | Type           | Owner    | Due            | Status   |
| ---- | --------------------------------------------------- | -------------- | -------- | -------------- | -------- |
| PA-1 | `<regression test asserting the failure condition>` | `<test>`       | `<name>` | `<YYYY-MM-DD>` | `<open>` |
| PA-2 | `<detection improvement from section 7>`            | `<monitoring>` | `<name>` | `<YYYY-MM-DD>` | `<open>` |
| PA-3 | `<audit of the same pattern in other components>`   | `<audit>`      | `<name>` | `<YYYY-MM-DD>` | `<open>` |
| PA-4 | `<process or gate change>`                          | `<process>`    | `<name>` | `<YYYY-MM-DD>` | `<open>` |

## 10. What Worked

| Item                                     | Why it helped                              |
| ---------------------------------------- | ------------------------------------------ |
| `<control, alert, runbook, or practice>` | `<effect on detection or resolution time>` |

## 11. Lessons

| Lesson                   | Applies to           | Recorded in                           |
| ------------------------ | -------------------- | ------------------------------------- |
| `<generalisable lesson>` | `<teams or systems>` | `<runbook, checklist, ADR, standard>` |

## 12. Sign-Off

| Role              | Name     | Date           | Actions accepted |
| ----------------- | -------- | -------------- | ---------------- |
| Incident owner    | `<name>` | `<YYYY-MM-DD>` | `<yes / no>`     |
| Engineering owner | `<name>` | `<YYYY-MM-DD>` | `<yes / no>`     |
