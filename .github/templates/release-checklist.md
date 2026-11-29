# Release Checklist

Gates a release on executed proof, not on ticked boxes. Every row requires evidence someone else could re-check.
Pairs with the `release-quality` skill. Use before every production release.

## 1. Release Identification

| Field              | Value                                      |
| ------------------ | ------------------------------------------ |
| Release            | `<version or tag>`                         |
| Commit             | `<hash>`                                   |
| Target environment | `<environment>`                            |
| Planned window     | `<YYYY-MM-DD HH:MM to HH:MM, timezone>`    |
| Release manager    | `<name>`                                   |
| Contents           | `<features, fixes, migrations included>`   |
| Rollback plan      | `<reference to rollback-plan.md instance>` |

## 2. Evidence Rule

Evidence means an artifact with a timestamp and an author: a pipeline run identifier, a report link, a command output, a screenshot, a written sign-off. "Checked" or "looks fine" is not evidence. Any row without evidence goes to section 5.

## 3. Gates

| #   | Gate                                                                  | Verified by | Evidence                                                   | Result          |
| --- | --------------------------------------------------------------------- | ----------- | ---------------------------------------------------------- | --------------- |
| 1   | Every Must requirement in this release has agreed acceptance criteria | `<name>`    | `<specification version and section>`                      | `<pass / fail>` |
| 2   | All acceptance criteria for the release scope executed                | `<name>`    | `<test run identifier and results>`                        | `<pass / fail>` |
| 3   | Unit and integration suites executed on the release commit            | `<name>`    | `<pipeline run id, counts passed and failed>`              | `<pass / fail>` |
| 4   | Contract tests executed against current consumers and providers       | `<name>`    | `<run id>`                                                 | `<pass / fail>` |
| 5   | Critical end-to-end journeys executed on the release build            | `<name>`    | `<run id, scenarios executed>`                             | `<pass / fail>` |
| 6   | Authorization and tenant isolation tests executed                     | `<name>`    | `<run id, cases covered>`                                  | `<pass / fail>` |
| 7   | Static analysis and linting clean on blocking rules                   | `<name>`    | `<report link>`                                            | `<pass / fail>` |
| 8   | Dependency audit run; no unaddressed vulnerability above threshold    | `<name>`    | `<audit output, date, findings and decisions>`             | `<pass / fail>` |
| 9   | Secrets scan run on the release commit                                | `<name>`    | `<scan output>`                                            | `<pass / fail>` |
| 10  | Threat model reviewed for changes in this release                     | `<name>`    | `<review record, date>`                                    | `<pass / fail>` |
| 11  | Database migrations executed on a production-like copy                | `<name>`    | `<execution log, duration, row counts>`                    | `<pass / fail>` |
| 12  | Each migration is reversible or has a documented forward fix          | `<name>`    | `<reverse script tested, output>`                          | `<pass / fail>` |
| 13  | Backup taken immediately before release                               | `<name>`    | `<backup identifier, timestamp, size>`                     | `<pass / fail>` |
| 14  | Backup restore verified on a separate target                          | `<name>`    | `<restore log, integrity check result>`                    | `<pass / fail>` |
| 15  | Rollback plan rehearsed on a non-production environment               | `<name>`    | `<rehearsal record, date, elapsed time>`                   | `<pass / fail>` |
| 16  | Configuration differences between environments reviewed               | `<name>`    | `<diff output>`                                            | `<pass / fail>` |
| 17  | Required secrets and credentials present and valid in target          | `<name>`    | `<verification command output, no secret values recorded>` | `<pass / fail>` |
| 18  | Feature flags set to intended state for release                       | `<name>`    | `<flag state export>`                                      | `<pass / fail>` |
| 19  | Smoke tests defined and executed after deployment                     | `<name>`    | `<run output, timestamp>`                                  | `<pass / fail>` |
| 20  | Health checks reporting healthy for all components                    | `<name>`    | `<endpoint output, timestamp>`                             | `<pass / fail>` |
| 21  | Monitoring dashboards show expected baseline after release            | `<name>`    | `<dashboard snapshot, time range>`                         | `<pass / fail>` |
| 22  | Alerts for new failure modes configured and routed                    | `<name>`    | `<alert definitions, test notification received>`          | `<pass / fail>` |
| 23  | Error rate and latency compared against pre-release baseline          | `<name>`    | `<metric comparison, time window>`                         | `<pass / fail>` |
| 24  | Runbook and operational documentation updated                         | `<name>`    | `<document version and diff>`                              | `<pass / fail>` |
| 25  | User-facing changes documented and communicated                       | `<name>`    | `<release note, distribution record>`                      | `<pass / fail>` |
| 26  | Traceability matrix coverage gates met                                | `<name>`    | `<matrix version, gate results>`                           | `<pass / fail>` |
| 27  | Open defects reviewed; no blocking defect remains                     | `<name>`    | `<defect list and severities>`                             | `<pass / fail>` |
| 28  | Stakeholder sign-off obtained                                         | `<name>`    | `<written approval, date>`                                 | `<pass / fail>` |

## 4. Post-Deployment Verification

| #   | Check                                           | Window                | Verified by | Evidence             | Result          |
| --- | ----------------------------------------------- | --------------------- | ----------- | -------------------- | --------------- |
| P1  | Smoke tests pass in production                  | `<within 15 minutes>` | `<name>`    | `<output>`           | `<pass / fail>` |
| P2  | Error rate within baseline                      | `<first 60 minutes>`  | `<name>`    | `<metric>`           | `<pass / fail>` |
| P3  | Key business transaction completed successfully | `<first 60 minutes>`  | `<name>`    | `<record reference>` | `<pass / fail>` |
| P4  | No unexpected alert fired                       | `<first 24 hours>`    | `<name>`    | `<alert history>`    | `<pass / fail>` |

## 5. Not Verified / Accepted Risk

Any gate not executed is recorded here with an explicit acceptance. An empty accepting-authority field blocks the release.

| Gate # | What was not verified | Reason               | Risk if wrong   | Score | Accepted by (name and role) | Date           | Follow-up and due date |
| ------ | --------------------- | -------------------- | --------------- | ----- | --------------------------- | -------------- | ---------------------- |
| `<n>`  | `<item>`              | `<why not executed>` | `<consequence>` | `<n>` | `<name, role>`              | `<YYYY-MM-DD>` | `<action, YYYY-MM-DD>` |

## 6. Release Decision

| Field                  | Value                                               |
| ---------------------- | --------------------------------------------------- |
| Gates passed           | `<n of 28>`                                         |
| Gates accepted as risk | `<n>`                                               |
| Blocking failures      | `<n>`                                               |
| Decision               | `<proceed / proceed with accepted risk / postpone>` |
| Decided by             | `<name and role>`                                   |
| Decision time          | `<YYYY-MM-DD HH:MM>`                                |

## 7. Release Record

| Field                 | Value                                  |
| --------------------- | -------------------------------------- |
| Deployment started    | `<YYYY-MM-DD HH:MM>`                   |
| Deployment completed  | `<YYYY-MM-DD HH:MM>`                   |
| Outcome               | `<successful / rolled back / partial>` |
| Issues during release | `<description or none>`                |
| Rollback executed     | `<yes: reason and time / no>`          |
| Follow-up items       | `<list with owners>`                   |
