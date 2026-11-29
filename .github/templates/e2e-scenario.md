# End-to-End Scenario: `<E2E-001 - Name>`

Specifies one business journey executed against the deployed system, with observable states at every step.
Pairs with the `test-engineering` skill. Use for journeys whose failure would be visible to a customer.

## 1. Identification

| Field                | Value                                            |
| -------------------- | ------------------------------------------------ |
| Scenario ID          | `<E2E-001>`                                      |
| Name                 | `<business journey name>`                        |
| Business flow        | `<the value delivered end to end, one sentence>` |
| Requirements covered | `<FR-001, FR-004>`                               |
| Risks covered        | `<R-002>`                                        |
| Criticality          | `<critical / standard>`                          |
| Runs on              | `<pre-merge / nightly / release candidate>`      |
| Expected duration    | `<seconds>`                                      |
| Owner                | `<name or team>`                                 |

## 2. Persona

| Field                | Value                                   |
| -------------------- | --------------------------------------- |
| Persona              | `<role and context>`                    |
| Tenant               | `<tenant identifier used>`              |
| Permissions          | `<roles granted>`                       |
| Locale / device      | `<locale, viewport, browser or client>` |
| Starting entry point | `<URL or interface>`                    |

## 3. Preconditions and Data Setup

Data is created by the test, never assumed to exist.

| ID    | Item              | Created by             | Values                                  | Cleanup           |
| ----- | ----------------- | ---------------------- | --------------------------------------- | ----------------- |
| SET-1 | `<tenant>`        | `<fixture / API call>` | `<unique identifier per run>`           | `<teardown step>` |
| SET-2 | `<user account>`  | `<fixture / API call>` | `<role, credentials from secret store>` | `<teardown step>` |
| SET-3 | `<domain record>` | `<API call>`           | `<state required at start>`             | `<teardown step>` |

System preconditions: `<feature flags, background workers running, external stubs configured>`

## 4. Stable Selectors

Selectors are explicit test contracts. Text, CSS classes, and DOM position are not used.

| Element             | Selector                                          | Owned by      | Notes                           |
| ------------------- | ------------------------------------------------- | ------------- | ------------------------------- |
| `<element purpose>` | `<data-testid value or accessible role and name>` | `<component>` | `<why this selector is stable>` |

Policy: if a selector must change, the component owner updates this table in the same change.

## 5. Steps

| Step | Action                                | Expected observable state                                          |
| ---- | ------------------------------------- | ------------------------------------------------------------------ |
| 1    | `<navigate to entry point>`           | `<page identified by a stable element is present, no error state>` |
| 2    | `<authenticate as the persona>`       | `<session established, persona identity visible>`                  |
| 3    | `<perform the first business action>` | `<confirmation element visible, record state changed>`             |
| 4    | `<perform the next action>`           | `<expected transition reflected in the interface>`                 |
| 5    | `<complete the journey>`              | `<final confirmation and resulting record in expected state>`      |

Waiting policy: each step waits for the stated observable state. Fixed sleeps are not used.

## 6. Assertions

| ID   | Assertion                                            | Type            | Source of truth                |
| ---- | ---------------------------------------------------- | --------------- | ------------------------------ |
| AS-1 | `<expected element or message is present>`           | `<interface>`   | `<rendered page>`              |
| AS-2 | `<record exists in expected state>`                  | `<data>`        | `<API read or database query>` |
| AS-3 | `<expected event or notification emitted>`           | `<side effect>` | `<queue, log, or stub>`        |
| AS-4 | `<no error entries produced during the run>`         | `<negative>`    | `<application logs>`           |
| AS-5 | `<no data of another tenant is visible at any step>` | `<isolation>`   | `<response payloads>`          |

## 7. Teardown and Isolation

| Concern            | Approach                                                               |
| ------------------ | ---------------------------------------------------------------------- |
| Data created       | `<removed or namespaced by unique run identifier>`                     |
| Parallel safety    | `<test uses only its own tenant and records; no shared mutable state>` |
| Order independence | `<test passes when run alone and in any order>`                        |
| Failure teardown   | `<cleanup runs even when assertions fail>`                             |
| Residue check      | `<how leftover data is detected>`                                      |

## 8. Failure Artifacts

Collected automatically on failure and retained for `<duration>`.

| Artifact                | Captured when                                 | Location            |
| ----------------------- | --------------------------------------------- | ------------------- |
| Screenshot              | `<on failure>`                                | `<path or storage>` |
| Interface snapshot      | `<on failure>`                                | `<path>`            |
| Console and network log | `<always>`                                    | `<path>`            |
| Server log excerpt      | `<on failure, correlated by run identifier>`  | `<path>`            |
| Video or trace          | `<on failure or on retry>`                    | `<path>`            |
| Run metadata            | `<always: commit, environment, seed, run id>` | `<report>`          |

## 9. Known Flake Risks

| Risk                              | Cause                                | Mitigation                                                                        | Status        |
| --------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------- | ------------- |
| `<timing on asynchronous update>` | `<state settles after the response>` | `<wait for the observable state, not a duration>`                                 | `<mitigated>` |
| `<third-party dependency>`        | `<external latency or outage>`       | `<stub at the boundary, with a separate contract test against the real provider>` | `<mitigated>` |
| `<shared account or record>`      | `<parallel runs collide>`            | `<unique data per run>`                                                           | `<mitigated>` |
| `<time-dependent logic>`          | `<dates near boundaries>`            | `<clock controlled by the test>`                                                  | `<mitigated>` |

## 10. Maintenance

| Field             | Value                                                     |
| ----------------- | --------------------------------------------------------- |
| Last reviewed     | `<YYYY-MM-DD>`                                            |
| Recent failures   | `<count and cause over the last N runs>`                  |
| Quarantine status | `<active / quarantined since YYYY-MM-DD>`                 |
| Change triggers   | `<flow change, selector change, permission model change>` |
