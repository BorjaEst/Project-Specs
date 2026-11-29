# Debugging Report

Documents the evidence-driven path from a symptom to a verified root cause and fix.
Pairs with the `systematic-debugging` skill. Use for any defect whose cause is not immediately obvious.

## 1. Identification

| Field                      | Value                           |
| -------------------------- | ------------------------------- |
| Report ID                  | `<DBG-001>`                     |
| Title                      | `<symptom in one line>`         |
| Reported by / investigator | `<name>` / `<name>`             |
| Opened / closed            | `<YYYY-MM-DD>` / `<YYYY-MM-DD>` |
| Severity                   | `<blocking / major / minor>`    |
| Related incident           | `<reference or none>`           |

## 2. Symptom

Observed: `<exactly what was seen, verbatim messages and codes>`
Expected: `<what should have happened>`
First observed: `<YYYY-MM-DD HH:MM, timezone>`
Environment: `<environment, version, commit, configuration>`

## 3. Impact and Scope

| Dimension                | Value                                |
| ------------------------ | ------------------------------------ |
| Affected users / tenants | `<count and identification>`         |
| Affected functionality   | `<what stops working>`               |
| Data affected            | `<corrupted, lost, unwritten, none>` |
| Workaround available     | `<yes: description / no>`            |
| Business impact          | `<consequence>`                      |
| Time window affected     | `<start to end>`                     |

## 4. Reproduction

| Field                     | Value                                      |
| ------------------------- | ------------------------------------------ |
| Reproducible              | `<yes / intermittently / not yet>`         |
| Reliability rate          | `<n reproductions out of m attempts>`      |
| Environment reproduced in | `<local / CI / staging / production only>` |

Steps:

1. `<step>`
2. `<step>`
3. `<step>` -> `<observed failure>`

If not reproducible: `<what varies between success and failure, and what evidence was gathered instead>`

## 5. Evidence Collected

| ID  | Evidence                                           | Source                  | What it shows        | Timestamp            |
| --- | -------------------------------------------------- | ----------------------- | -------------------- | -------------------- |
| E-1 | `<log excerpt, stack trace, metric, query result>` | `<system and location>` | `<fact established>` | `<YYYY-MM-DD HH:MM>` |
| E-2 | `<evidence>`                                       | `<source>`              | `<fact established>` | `<timestamp>`        |

Changes in the affected window: `<deployments, configuration changes, data migrations, dependency updates, traffic changes>`

## 6. Minimal Failing Case

The smallest input, state, and code path that still produces the failure.

| Field                           | Value                                           |
| ------------------------------- | ----------------------------------------------- |
| Reduced from                    | `<original scenario>`                           |
| Minimal input and preconditions | `<values and state>`                            |
| Components still involved       | `<list>`                                        |
| Components eliminated           | `<list, and the evidence that eliminated each>` |

## 7. Hypotheses

Each hypothesis states a prediction that could fail. Hypotheses are tested one at a time.

| ID  | Hypothesis         | Prediction if true         | Experiment         | Result                | Verdict                 |
| --- | ------------------ | -------------------------- | ------------------ | --------------------- | ----------------------- |
| H-1 | `<proposed cause>` | `<observable consequence>` | `<test performed>` | `<what was observed>` | `<confirmed / refuted>` |
| H-2 | `<proposed cause>` | `<observable consequence>` | `<test performed>` | `<what was observed>` | `<refuted>`             |
| H-3 | `<proposed cause>` | `<observable consequence>` | `<test performed>` | `<what was observed>` | `<confirmed>`           |

## 8. Root Cause

Statement: `<the defect, in one or two sentences, naming the component and the condition under which it manifests>`

| Field                 | Value                                                               |
| --------------------- | ------------------------------------------------------------------- |
| Location              | `<file, function, or configuration item>`                           |
| Introduced by         | `<change reference and date, or "present since inception">`         |
| Why it was not caught | `<missing test, untested path, environment difference, assumption>` |
| Trigger condition     | `<what makes it manifest, and why not always>`                      |
| Evidence supporting   | `<E-1, H-3>`                                                        |

## 9. Fix

| Field                        | Value                                                                  |
| ---------------------------- | ---------------------------------------------------------------------- |
| Change                       | `<what was changed and why this addresses the cause, not the symptom>` |
| Scope                        | `<files or components touched>`                                        |
| Alternatives considered      | `<option and why rejected>`                                            |
| Side effects                 | `<behaviour changes introduced>`                                       |
| Migration or backfill needed | `<yes: description / no>`                                              |

## 10. Regression Test

| Field            | Value                               |
| ---------------- | ----------------------------------- |
| Test ID          | `<TC-0NN>`                          |
| Level            | `<unit / integration / E2E>`        |
| Asserts          | `<the exact condition that failed>` |
| Fails before fix | `<yes, verified on YYYY-MM-DD>`     |
| Passes after fix | `<yes, verified on YYYY-MM-DD>`     |

A regression test that was not observed failing before the fix does not prove anything.

## 11. Verification Performed

| Check                          | Method                               | Result     | Date           |
| ------------------------------ | ------------------------------------ | ---------- | -------------- |
| Original symptom gone          | `<reproduction steps re-run>`        | `<result>` | `<YYYY-MM-DD>` |
| Full test suite                | `<pipeline run>`                     | `<result>` | `<YYYY-MM-DD>` |
| Affected data repaired         | `<query or script, count corrected>` | `<result>` | `<YYYY-MM-DD>` |
| Verified in target environment | `<environment and method>`           | `<result>` | `<YYYY-MM-DD>` |

## 12. Related Risks and Follow-Up

| ID      | Item                                                      | Type           | Owner    | Due            |
| ------- | --------------------------------------------------------- | -------------- | -------- | -------------- |
| `<F-1>` | `<same pattern elsewhere in the codebase>`                | `<audit>`      | `<name>` | `<YYYY-MM-DD>` |
| `<F-2>` | `<missing detection that would have caught this earlier>` | `<monitoring>` | `<name>` | `<YYYY-MM-DD>` |
| `<F-3>` | `<test gap in the affected area>`                         | `<test>`       | `<name>` | `<YYYY-MM-DD>` |
