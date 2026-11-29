# Rollback Plan

States in advance when a release will be reverted, who decides, and exactly how the system is returned to a known-good state.
Pairs with the `release-quality` skill. Write it before deploying, not during an incident.

## 1. Release Identification

| Field                       | Value                                           |
| --------------------------- | ----------------------------------------------- |
| Release                     | `<version or tag>`                              |
| Commit                      | `<hash>`                                        |
| Previous known-good release | `<version, commit, still deployable: yes / no>` |
| Environment                 | `<environment>`                                 |
| Deployment window           | `<YYYY-MM-DD HH:MM to HH:MM, timezone>`         |
| Contains schema migration   | `<yes / no>`                                    |
| Author / date               | `<name>` / `<YYYY-MM-DD>`                       |

## 2. Rollback Triggers

Thresholds are explicit so nobody debates the decision under pressure. Any single trigger is sufficient.

| ID   | Condition                          | Threshold                                             | Observation window | Measured by             | Action                       |
| ---- | ---------------------------------- | ----------------------------------------------------- | ------------------ | ----------------------- | ---------------------------- |
| TR-1 | Error rate above baseline          | `<x percent, or n errors per minute>`                 | `<15 minutes>`     | `<metric or dashboard>` | `<immediate rollback>`       |
| TR-2 | Latency degradation                | `<p95 above n ms>`                                    | `<15 minutes>`     | `<metric>`              | `<assess, then rollback>`    |
| TR-3 | Critical journey failing           | `<any smoke test failure>`                            | `<immediate>`      | `<smoke run>`           | `<immediate rollback>`       |
| TR-4 | Data integrity problem             | `<any confirmed incorrect or lost record>`            | `<immediate>`      | `<query or report>`     | `<halt writes, then decide>` |
| TR-5 | Security exposure                  | `<any confirmed unauthorised access path>`            | `<immediate>`      | `<audit or report>`     | `<immediate rollback>`       |
| TR-6 | Dependency incompatibility         | `<downstream consumer failing>`                       | `<30 minutes>`     | `<consumer alerts>`     | `<assess, then rollback>`    |
| TR-7 | Elapsed time without stabilisation | `<n minutes past window with unresolved degradation>` | `<continuous>`     | `<release manager>`     | `<rollback>`                 |

## 3. Decision Authority

| Role                  | Name     | Contact     | Authority                                                     |
| --------------------- | -------- | ----------- | ------------------------------------------------------------- |
| Release manager       | `<name>` | `<channel>` | `<declares rollback>`                                         |
| Backup decision owner | `<name>` | `<channel>` | `<declares rollback if primary unreachable within n minutes>` |
| Data owner            | `<name>` | `<channel>` | `<approves any action affecting persisted data>`              |
| Business owner        | `<name>` | `<channel>` | `<informed, may override for business reasons>`               |

Decision must be made within `<n>` minutes of a trigger firing. Absence of a decision defaults to rollback.

## 4. Rollback versus Roll-Forward

| Criterion                 | Choose rollback                                   | Choose roll-forward                                    |
| ------------------------- | ------------------------------------------------- | ------------------------------------------------------ |
| Cause understood          | `<no, or not within the decision window>`         | `<yes, and the fix is small and tested>`               |
| Migration reversibility   | `<schema change is reversible or absent>`         | `<schema change cannot be undone without data loss>`   |
| Data written since deploy | `<none, or compatible with the previous version>` | `<new data is unreadable by the previous version>`     |
| Fix availability          | `<no verified fix ready>`                         | `<fix built, tested, and deployable within n minutes>` |
| Blast radius              | `<growing>`                                       | `<contained and stable>`                               |
| Severity                  | `<data or security impact>`                       | `<cosmetic or low impact>`                             |

Default when criteria conflict: `<rollback>`.

## 5. Data Considerations

| Question                            | Answer                                                        |
| ----------------------------------- | ------------------------------------------------------------- |
| Schema changes in this release      | `<list, or none>`                                             |
| Each change reversible in place     | `<yes / no per change>`                                       |
| Reverse migration tested            | `<yes, on YYYY-MM-DD, environment and result>`                |
| Data written since deployment       | `<entities and volume estimate>`                              |
| Readable by previous version        | `<yes / no / partially, which fields>`                        |
| Data that would be lost on rollback | `<scope and mitigation>`                                      |
| Preservation approach               | `<export before rollback, dual-write window, backfill after>` |
| Backup before deploy                | `<identifier, timestamp, restore verified on YYYY-MM-DD>`     |
| Point-in-time recovery              | `<yes: retention window / no>`                                |
| External side effects emitted       | `<notifications, payments, webhooks; compensable or not>`     |

## 6. Rollback Procedure

Each step states its expected result so a failed step is visible immediately.

| #   | Step                                              | Command or action                           | Expected result                                          | Owner    | Estimated time |
| --- | ------------------------------------------------- | ------------------------------------------- | -------------------------------------------------------- | -------- | -------------- |
| 1   | Declare rollback and announce                     | `<channel message with release and reason>` | `<acknowledged by participants>`                         | `<name>` | `<1 min>`      |
| 2   | Stop incoming traffic or enable maintenance state | `<action>`                                  | `<traffic drained, no new writes>`                       | `<name>` | `<2 min>`      |
| 3   | Capture current state for analysis                | `<logs, metrics snapshot, data export>`     | `<artifacts stored at reference>`                        | `<name>` | `<3 min>`      |
| 4   | Revert application to previous release            | `<deployment command or pipeline job>`      | `<previous version reported by health endpoint>`         | `<name>` | `<n min>`      |
| 5   | Apply reverse migration if required               | `<script reference>`                        | `<schema matches previous version, row counts recorded>` | `<name>` | `<n min>`      |
| 6   | Restore or reconcile data if required             | `<restore or repair script>`                | `<integrity check passes>`                               | `<name>` | `<n min>`      |
| 7   | Restore configuration and feature flags           | `<action>`                                  | `<flags match previous release state>`                   | `<name>` | `<2 min>`      |
| 8   | Restore traffic                                   | `<action>`                                  | `<requests served by previous version>`                  | `<name>` | `<2 min>`      |

Total estimated rollback time: `<n minutes>`.

## 7. Verification After Rollback

| #   | Check                                   | Method                         | Expected            | Verified by |
| --- | --------------------------------------- | ------------------------------ | ------------------- | ----------- |
| V1  | Running version is the previous release | `<health or version endpoint>` | `<version string>`  | `<name>`    |
| V2  | Smoke tests pass                        | `<run identifier>`             | `<all pass>`        | `<name>`    |
| V3  | Error rate returned to baseline         | `<metric, 15 minute window>`   | `<within baseline>` | `<name>`    |
| V4  | Critical business transaction succeeds  | `<manual or automated>`        | `<completed>`       | `<name>`    |
| V5  | Data integrity checks pass              | `<queries and counts>`         | `<no anomalies>`    | `<name>`    |
| V6  | Downstream consumers healthy            | `<their monitoring>`           | `<no failures>`     | `<name>`    |

## 8. Communication Plan

| Audience             | Message                             | Channel                | Timing                 | Owner    |
| -------------------- | ----------------------------------- | ---------------------- | ---------------------- | -------- |
| Engineering team     | `<rollback started, reason>`        | `<channel>`            | `<at decision>`        | `<name>` |
| Support / operations | `<expected impact and workaround>`  | `<channel>`            | `<within 5 minutes>`   | `<name>` |
| Affected customers   | `<impact and expected restoration>` | `<status page, email>` | `<within n minutes>`   | `<name>` |
| Management           | `<summary and next steps>`          | `<channel>`            | `<after verification>` | `<name>` |
| All                  | `<service restored confirmation>`   | `<all channels used>`  | `<after V6>`           | `<name>` |

## 9. Post-Rollback Actions

| ID   | Action                                                              | Owner    | Due            |
| ---- | ------------------------------------------------------------------- | -------- | -------------- |
| PR-1 | Open incident record, start root cause analysis, preserve artifacts | `<name>` | `<same day>`   |
| PR-2 | Reconcile data written during the affected window                   | `<name>` | `<YYYY-MM-DD>` |
| PR-3 | Add regression test for the failure condition                       | `<name>` | `<YYYY-MM-DD>` |
| PR-4 | Add or fix the detection that should have caught it                 | `<name>` | `<YYYY-MM-DD>` |
| PR-5 | Update this plan with what the rollback revealed                    | `<name>` | `<YYYY-MM-DD>` |

## 10. Rehearsal Record

A plan never executed is an assumption.

| Field                        | Value                            |
| ---------------------------- | -------------------------------- |
| Rehearsed on / environment   | `<YYYY-MM-DD>` / `<environment>` |
| Performed by                 | `<name>`                         |
| Steps executed               | `<all / partial: which>`         |
| Elapsed time                 | `<n minutes versus estimate>`    |
| Problems found               | `<description or none>`          |
| Plan updated after rehearsal | `<yes / no>`                     |
