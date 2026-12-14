# Case Study: `<CS-001 - Name>`

Describes a complete business situation end to end: scenarios, failures, abuse cases, expected outcomes, and how each is verified.
Pairs with the `case-study-engineering` skill. Use to validate that a design actually serves a real business situation before building it.

## 1. Identification

| Field   | Value                  |
| ------- | ---------------------- |
| Case ID | `<CS-001>`             |
| Name    | `<business situation>` |
| Domain  | `<business area>`      |
| Author  | `<name>`               |
| Date    | `<YYYY-MM-DD>`         |
| Status  | `<draft / validated>`  |

## 2. Business Situation

`<Two to four sentences: the real situation, who is involved, what currently happens, and where it breaks down.>`

Frequency: `<how often this situation occurs>`
Current handling: `<manual process, existing system, or nothing>`
Cost of the current handling: `<time, errors, money, risk>`

## 3. Objective

| ID    | Objective                          | Success indicator | Target    | Measured by |
| ----- | ---------------------------------- | ----------------- | --------- | ----------- |
| OBJ-1 | `<what the solution must achieve>` | `<indicator>`     | `<value>` | `<method>`  |

## 4. Personas

| Persona  | Role     | Goal in this case            | Constraints                           | Technical level |
| -------- | -------- | ---------------------------- | ------------------------------------- | --------------- |
| `<name>` | `<role>` | `<what they want out of it>` | `<time, device, access, environment>` | `<level>`       |

## 5. Preconditions

| ID    | Condition                                                             | Established by |
| ----- | --------------------------------------------------------------------- | -------------- |
| PRE-1 | `<data, account, or system state that exists before the case starts>` | `<source>`     |

## 6. Main Scenario

| Step | Persona     | Action                | System behaviour                        | Observable outcome        |
| ---- | ----------- | --------------------- | --------------------------------------- | ------------------------- |
| 1    | `<persona>` | `<action>`            | `<processing, validation, persistence>` | `<what the persona sees>` |
| 2    | `<persona>` | `<action>`            | `<behaviour>`                           | `<outcome>`               |
| 3    | `<persona>` | `<action>`            | `<behaviour>`                           | `<outcome>`               |
| 4    | `<system>`  | `<downstream effect>` | `<notification, integration, report>`   | `<outcome>`               |

## 7. Alternate Scenarios

| ID    | Condition     | Divergence               | Outcome    | Still meets objective |
| ----- | ------------- | ------------------------ | ---------- | --------------------- |
| ALT-1 | `<condition>` | `<different path taken>` | `<result>` | `<yes / no>`          |
| ALT-2 | `<condition>` | `<different path>`       | `<result>` | `<yes / no>`          |

## 8. Failure Scenarios

| ID     | Failure                         | Cause               | System behaviour                              | Persona experience            | Business consequence | Recovery                             |
| ------ | ------------------------------- | ------------------- | --------------------------------------------- | ----------------------------- | -------------------- | ------------------------------------ |
| FAIL-1 | `<invalid or incomplete data>`  | `<source>`          | `<reject with explanation, no partial state>` | `<what they see and do next>` | `<consequence>`      | `<correct and retry>`                |
| FAIL-2 | `<dependency unavailable>`      | `<external system>` | `<degrade or queue>`                          | `<status communicated>`       | `<delay>`            | `<automatic retry, then escalation>` |
| FAIL-3 | `<two personas acting at once>` | `<concurrency>`     | `<conflict detected, no lost update>`         | `<conflict notice>`           | `<consequence>`      | `<reload and reapply>`               |
| FAIL-4 | `<process abandoned midway>`    | `<persona leaves>`  | `<state preserved or discarded per rule>`     | `<resume or restart>`         | `<consequence>`      | `<defined resume path>`              |

## 9. Security Abuse Cases

| ID   | Actor                  | Goal                                      | Method                                    | Expected system response              | Detection                         |
| ---- | ---------------------- | ----------------------------------------- | ----------------------------------------- | ------------------------------------- | --------------------------------- |
| AB-1 | `<external attacker>`  | `<access another organisation's records>` | `<manipulate identifiers>`                | `<not found, no disclosure, audited>` | `<denial rate per actor>`         |
| AB-2 | `<authenticated user>` | `<perform an action beyond their role>`   | `<direct call to a privileged operation>` | `<denied and audited>`                | `<privileged action by low role>` |
| AB-3 | `<insider>`            | `<extract data in bulk>`                  | `<repeated queries or export>`            | `<rate limited, export recorded>`     | `<volume anomaly>`                |
| AB-4 | `<automated agent>`    | `<flood or enumerate>`                    | `<high-volume requests>`                  | `<throttled, generic responses>`      | `<request rate per source>`       |

## 10. Expected Business Outcomes

| Outcome     | Before       | After      | Measured by | When measurable          |
| ----------- | ------------ | ---------- | ----------- | ------------------------ |
| `<outcome>` | `<baseline>` | `<target>` | `<method>`  | `<period after release>` |

## 11. Data Required

| Entity     | Attributes     | Source                      | Sensitivity        | Retention  | Owner     |
| ---------- | -------------- | --------------------------- | ------------------ | ---------- | --------- |
| `<entity>` | `<attributes>` | `<system or persona input>` | `<classification>` | `<policy>` | `<owner>` |

## 12. Traceability

| Objective | Requirement | Risk      | Design element        | Test ID    | Status                |
| --------- | ----------- | --------- | --------------------- | ---------- | --------------------- |
| `<OBJ-1>` | `<FR-001>`  | `<R-002>` | `<component>`         | `<TC-011>` | `<passing / not run>` |
| `<OBJ-1>` | `<FR-002>`  | `<AB-1>`  | `<enforcement point>` | `<TC-020>` | `<passing>`           |

## 13. Validation Results

| Scenario          | Method                                  | Executed on    | Result          | Evidence             |
| ----------------- | --------------------------------------- | -------------- | --------------- | -------------------- |
| `<main scenario>` | `<E2E test / walkthrough with persona>` | `<YYYY-MM-DD>` | `<pass / fail>` | `<report reference>` |
| `<FAIL-1>`        | `<test>`                                | `<YYYY-MM-DD>` | `<pass / fail>` | `<reference>`        |
| `<AB-1>`          | `<security test>`                       | `<YYYY-MM-DD>` | `<pass / fail>` | `<reference>`        |

## 14. Findings and Open Points

| ID       | Finding                          | Impact on design                                   | Owner    | Status              |
| -------- | -------------------------------- | -------------------------------------------------- | -------- | ------------------- |
| `<FI-1>` | `<what the case study revealed>` | `<requirement added, design changed, risk raised>` | `<name>` | `<open / resolved>` |
