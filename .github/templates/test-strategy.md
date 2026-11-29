# Test Strategy

Decides where testing effort goes, driven by risk rather than by uniform coverage targets.
Pairs with the `test-engineering` and `quality-implementation` skills. Use at project start and revise each release cycle.

## 1. Metadata

| Field            | Value          |
| ---------------- | -------------- |
| System / release | `<name>`       |
| Author           | `<name>`       |
| Date             | `<YYYY-MM-DD>` |
| Version          | `<1.0>`        |
| Approved by      | `<name>`       |

## 2. Scope

In scope: `<components, integrations, and platforms tested>`
Out of scope: `<what is not tested and who accepts that risk>`

## 3. Quality Goals

| ID   | Goal                                   | Measure                                | Target          | Owner    |
| ---- | -------------------------------------- | -------------------------------------- | --------------- | -------- |
| QG-1 | `<no data leaks across tenants>`       | `<isolation tests passing>`            | `<100 percent>` | `<name>` |
| QG-2 | `<critical flows never silently fail>` | `<E2E pass rate on release candidate>` | `<100 percent>` | `<name>` |
| QG-3 | `<regressions caught before merge>`    | `<defects escaping to production>`     | `<value>`       | `<name>` |

## 4. Risk Register Driving Test Depth

Test depth is allocated by score, not spread evenly.

| Risk ID | Risk     | Impact 1-5 | Likelihood 1-5 | Score  | Test depth                                         | Levels applied             |
| ------- | -------- | ---------- | -------------- | ------ | -------------------------------------------------- | -------------------------- |
| R-001   | `<risk>` | `<5>`      | `<3>`          | `<15>` | `<exhaustive: boundaries, negatives, concurrency>` | `<unit, integration, E2E>` |
| R-002   | `<risk>` | `<3>`      | `<2>`          | `<6>`  | `<standard: happy path and main negatives>`        | `<unit, integration>`      |
| R-003   | `<risk>` | `<1>`      | `<2>`          | `<2>`  | `<smoke only>`                                     | `<smoke>`                  |

Depth bands: score 15-25 exhaustive, 8-14 standard, 1-7 smoke.

## 5. Test Levels

| Level              | Covers                                                               | Does not cover                            | Owner                               | Runs on                                            | Target duration       |
| ------------------ | -------------------------------------------------------------------- | ----------------------------------------- | ----------------------------------- | -------------------------------------------------- | --------------------- |
| Unit               | `<pure logic, business rules, edge cases in isolation>`              | `<wiring, I/O, real dependencies>`        | `<developer>`                       | `<every commit>`                                   | `<seconds>`           |
| Integration        | `<component with real database, queue, or file system>`              | `<third-party providers>`                 | `<developer>`                       | `<every commit>`                                   | `<minutes>`           |
| Contract           | `<request and response shape agreed with each consumer or provider>` | `<business behaviour>`                    | `<owning team>`                     | `<every commit and on provider change>`            | `<seconds>`           |
| Security           | `<authorization, tenant isolation, input handling>`                  | `<full penetration testing>`              | `<developer and security reviewer>` | `<every commit>`                                   | `<minutes>`           |
| End to end         | `<critical business journeys through the deployed system>`           | `<every variation>`                       | `<team>`                            | `<pre-merge on critical set, nightly on full set>` | `<under 15 minutes>`  |
| Performance        | `<latency and throughput under defined load>`                        | `<capacity planning beyond stated scale>` | `<team>`                            | `<release candidate>`                              | `<scheduled window>`  |
| Manual exploratory | `<usability, unscripted paths, new features>`                        | `<regression coverage>`                   | `<tester>`                          | `<per release>`                                    | `<timeboxed session>` |

## 6. Environments

| Environment | Purpose                | Data                  | Refreshed     | Access        | Parity with production |
| ----------- | ---------------------- | --------------------- | ------------- | ------------- | ---------------------- |
| `<local>`   | `<developer feedback>` | `<seeded fixtures>`   | `<on demand>` | `<developer>` | `<differences>`        |
| `<CI>`      | `<automated gates>`    | `<ephemeral per run>` | `<every run>` | `<pipeline>`  | `<differences>`        |
| `<staging>` | `<release validation>` | `<anonymised subset>` | `<cadence>`   | `<team>`      | `<differences>`        |

## 7. Test Data

| Concern           | Rule                                                                                |
| ----------------- | ----------------------------------------------------------------------------------- |
| Provenance        | `<generated, anonymised, or synthetic; production data is never copied unmasked>`   |
| Personal data     | `<masking or generation approach>`                                                  |
| Isolation         | `<each test creates and owns its data; no shared mutable fixtures>`                 |
| Determinism       | `<time, randomness, and identifiers are controlled by the test>`                    |
| Multi-tenant sets | `<at least two tenants with overlapping identifiers exist in every relevant suite>` |
| Cleanup           | `<teardown strategy and what happens if it fails>`                                  |

## 8. Entry and Exit Criteria

| Gate              | Entry criteria                                        | Exit criteria                                                             |
| ----------------- | ----------------------------------------------------- | ------------------------------------------------------------------------- |
| Feature complete  | `<acceptance criteria agreed, environment available>` | `<all levels defined for the feature exist and pass>`                     |
| Release candidate | `<code frozen, build deployed to staging>`            | `<no open blocking defect, critical E2E green, security checks executed>` |
| Release           | `<sign-off obtained>`                                 | `<smoke tests pass in production, rollback rehearsed>`                    |

## 9. Defect Management

| Severity | Definition                                             | Response                                    | Blocks release        |
| -------- | ------------------------------------------------------ | ------------------------------------------- | --------------------- |
| Blocking | `<data loss, security breach, critical flow unusable>` | `<immediate fix>`                           | `<yes>`               |
| Major    | `<important function impaired, workaround exists>`     | `<fix before release or documented waiver>` | `<yes unless waived>` |
| Minor    | `<cosmetic or rare edge case>`                         | `<scheduled>`                               | `<no>`                |

## 10. Tooling

| Purpose              | Tool     | Owner    | Notes                               |
| -------------------- | -------- | -------- | ----------------------------------- |
| Test runner          | `<tool>` | `<team>` | `<configuration reference>`         |
| Coverage measurement | `<tool>` | `<team>` | `<used as signal, not as a target>` |
| Static analysis      | `<tool>` | `<team>` | `<blocking rules>`                  |
| Dependency audit     | `<tool>` | `<team>` | `<failure threshold>`               |
| E2E driver           | `<tool>` | `<team>` | `<selector policy>`                 |
| Reporting            | `<tool>` | `<team>` | `<artifact retention>`              |

## 11. Flakiness Policy

| Rule                | Detail                                                                               |
| ------------------- | ------------------------------------------------------------------------------------ |
| Detection           | `<a test failing intermittently across N runs on unchanged code is flagged>`         |
| Immediate action    | `<quarantine within one working day, with an owner and an issue>`                    |
| Retry policy        | `<automatic retries are not used to hide flakes; retries are recorded and reviewed>` |
| Quarantine limit    | `<a quarantined test is fixed or deleted within N days; it never sits indefinitely>` |
| Root causes tracked | `<timing, shared state, ordering, external dependency, real defect>`                 |
| Escalation          | `<flake rate above X percent halts merges until addressed>`                          |

## 12. Reporting

| Report                 | Content                                                                  | Audience         | Cadence         |
| ---------------------- | ------------------------------------------------------------------------ | ---------------- | --------------- |
| Pipeline result        | `<pass/fail per level, duration, failing tests>`                         | `<team>`         | `<every run>`   |
| Release quality report | `<tests executed, results, defects open, coverage gaps, accepted risks>` | `<stakeholders>` | `<per release>` |
| Flake report           | `<quarantined tests, age, owners>`                                       | `<team>`         | `<weekly>`      |

## 13. Review

| Trigger             | Action                                          | Owner    |
| ------------------- | ----------------------------------------------- | -------- |
| New high-score risk | Re-allocate test depth                          | `<name>` |
| Escaped defect      | Add regression test and review level allocation | `<name>` |
| Release cycle end   | Revise strategy and quality goals               | `<name>` |
