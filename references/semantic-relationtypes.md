# Semantic relationship types

**Status:** Baseline for validation.

## Purpose and scope

Define a minimal, domain-independent vocabulary for relationships between independently identifiable specification objects. Support semantic organization, functional and structural description, specification traceability and context selection without coupling the graph to a particular application domain, serialization format or modelling technology.

The vocabulary is an application profile of established semantic vocabularies and modelling standards, not a standardized ontology in its own right. It contains sixteen canonical relationship types: thirteen reused RDF properties and three normalized representations of established modelling constructs.

## Canonical vocabulary

Each row defines a directed assertion from source A to target B. The groups organize the vocabulary; they do not establish additional relationships, a hierarchy or retrieval priorities.

### Structural and conceptual

| Type | Definition (A → B) | Endpoint semantics | Foundation |
| --- | --- | --- | --- |
| `type` | A is an instance of class B. | Resource → class | [RDF/RDFS][rdfs]: `rdf:type` |
| `subClassOf` | Membership in class A entails membership in class B. | Class → class | [RDFS][rdfs]: `rdfs:subClassOf` |
| `isPartOf` | A is a physical or logical constituent of B. | Constituent → containing resource | [DCMI][dcmi]: `dcterms:isPartOf` |

### Dependency

| Type | Definition (A → B) | Endpoint semantics | Foundation |
| --- | --- | --- | --- |
| `requires` | A needs B for its operation, provision or coherence. | Dependent resource → necessary resource | [DCMI][dcmi]: `dcterms:requires` |
| `uses` | A employs B. | Utilizing entity → utilized entity | [OSLC RM][oslc-rm]: `oslc_rm:uses` |
| `constrainedBy` | B imposes a constraint on A. | Constrained entity → constraining entity | [OSLC RM][oslc-rm]: `oslc_rm:constrainedBy` |

### Functional and architectural

| Type | Definition (A → B) | Endpoint semantics | Foundation |
| --- | --- | --- | --- |
| `hasInput` | B is a declared input of A. | Function or operation → input declaration | [IDEF0][idef0], [SSN][ssn]: `ssn:hasInput` |
| `hasOutput` | B is a declared output of A. | Function or operation → output declaration | [IDEF0][idef0], [SSN][ssn]: `ssn:hasOutput` |
| `allocatedTo` | Responsibility for realizing some or all of A's intent is assigned to B. | Allocated element → responsible realization element | [SysML v2][sysml], §7.15: Allocation |

The functional relationships are normalized graph predicates, not direct imports of SSN or SysML. IDEF0 supplies the general input/output distinction, SSN provides precedent for declarative procedural information interfaces, and SysML supplies allocation semantics. SSN's formal input/output scope is narrower than this profile; do not identify the normalized predicates with SSN properties unless the original endpoint semantics are satisfied.

### Specification and traceability

| Type | Definition (A → B) | Endpoint semantics | Foundation |
| --- | --- | --- | --- |
| `references` | A explicitly refers to B. | Referring resource → referenced resource | [DCMI][dcmi]: `dcterms:references` |
| `isDefinedBy` | B provides a definition of A. | Defined resource → defining resource | [RDFS][rdfs]: `rdfs:isDefinedBy` |
| `implementedBy` | B constitutes a necessary or desirable aspect of an implementation of A. | Specified entity → implementation element | [OSLC RM][oslc-rm]: `oslc_rm:implementedBy` |
| `satisfiedBy` | B fulfills A. | Entity expressing a need → satisfying entity | [OSLC RM][oslc-rm]: `oslc_rm:satisfiedBy` |
| `validatedBy` | B provides validation of A or specifies a means of validating A. | Validation subject → validation entity | [OSLC RM][oslc-rm]: `oslc_rm:validatedBy` |

### Provenance

| Type | Definition (A → B) | Endpoint semantics | Foundation |
| --- | --- | --- | --- |
| `wasDerivedFrom` | A originated through a derivation involving B. | Derived entity → source entity | [PROV-O][prov-o]: `prov:wasDerivedFrom` |
| `wasInfluencedBy` | B contributed to the character, development or behavior of A. | Influenced entity, activity or agent → influencing entity, activity or agent | [PROV-O][prov-o]: `prov:wasInfluencedBy` |

## Interpretation constraints

- **Classification:** `type` denotes class membership; `subClassOf` denotes class inclusion. Neither denotes structural containment, arbitrary categorization, implementation inheritance or conceptual similarity.
- **Composition:** `isPartOf` denotes physical or logical inclusion, not allocation, utilization, collection membership or editorial grouping alone.
- **Necessity and utilization:** `requires` asserts necessity; `uses` asserts utilization. Neither universally implies the other. Availability, compatibility and eligibility alone establish neither.
- **Constraints:** `constrainedBy` establishes an applicable restriction, not compliance, fulfillment or successful validation.
- **Functional interfaces:** `hasInput` and `hasOutput` connect functional definitions to declared input and output roles, including information contracts when those contracts identify the corresponding inputs or outputs. They do not assert transfer during an execution, creation, destruction or state modification. Preserve direction, alternatives, optionality and relevant conditions.
- **Allocation:** `allocatedTo` assigns realization responsibility. It does not imply structural containment, implementation existence, exclusive responsibility or satisfaction.
- **References:** `references` establishes an explicit reference, not necessarily a functional dependency or provenance relationship. Preserve the reference role and distinguish declarations about resource types from references between instances.
- **Definitions:** `isDefinedBy` identifies a defining resource rather than every document mentioning or elaborating the object. It does not imply exclusive specification ownership. Any ownership or cardinality rule belongs to the application profile using this vocabulary.
- **Realization and assurance:** `implementedBy`, `satisfiedBy` and `validatedBy` express distinct assertions. Implementation does not establish fulfillment; a linked validation method does not establish that it was executed or passed. Preserve planned, established and unresolved status.
- **Provenance:** `wasDerivedFrom` requires an identifiable derivation; `wasInfluencedBy` requires attributable influence. Neither establishes equivalence, computational reuse, evidential support or successful reproduction. Use `wasDerivedFrom` in preference to a redundant broader influence assertion.

## Direction and inverse navigation

Store assertions in the canonical direction. Derive reverse navigation by traversing incoming edges; do not materialize separate inverse assertions solely for navigation.

| Canonical type | Established reverse counterpart | Foundation |
| --- | --- | --- |
| `isPartOf` | `hasPart` | DCMI |
| `requires` | `isRequiredBy` | DCMI |
| `references` | `isReferencedBy` | DCMI |
| `constrainedBy` | `constrains` | OSLC RM |
| `satisfiedBy` | `satisfies` | OSLC RM |
| `wasDerivedFrom` | `hadDerivation` | PROV-O recommended inverse name (Appendix B) |
| `wasInfluencedBy` | `influenced` | PROV-O |

A reverse counterpart in a source vocabulary does not necessarily constitute a formally axiomatized inverse property. PROV-O reserves `hadDerivation` as an inverse name rather than defining it as a core property. For other canonical types, use incoming-edge navigation without introducing additional predicates. Reverse counterparts are not members of this profile's sixteen canonical types.

## Relationship discrimination

| Confusable types | Decision criterion |
| --- | --- |
| `type` / `subClassOf` / `isPartOf` | Instance membership / class inclusion / constituent inclusion |
| `isPartOf` / `allocatedTo` | Structural inclusion / assigned realization responsibility |
| `requires` / `uses` | Necessity / utilization |
| `constrainedBy` / `requires` | Applicable restriction / necessary prerequisite |
| `hasInput` / `uses` | Declared input role / general utilization |
| `hasOutput` / `implementedBy` | Declared output role / implementation contribution |
| `references` / `isDefinedBy` | Explicit reference / defining resource |
| `allocatedTo` / `implementedBy` | Assigned responsibility / implementation contribution |
| `implementedBy` / `satisfiedBy` / `validatedBy` | Implementation / fulfillment / validation |
| `wasDerivedFrom` / `wasInfluencedBy` | Identifiable derivation / broader attributable influence |

Select predicates according to the asserted facts, not merely the participating objects. Multiple predicates may connect the same objects when they preserve independently justified information. For example, an operation may both use and require a mechanism; the former alone does not establish the latter.

## Assertion information and normalization

A relationship assertion identifies its source, canonical type, target and supporting source locator(s). Preserve scope, conditions, modality, maturity and participant roles where necessary for correct interpretation. This is a logical information model, not a prescribed serialization schema.

- Resolve endpoints to independently identified objects at compatible abstraction levels; report missing or ambiguous endpoints rather than inventing them.
- Extract material assertions supported by authoritative sources. Distinguish requirements and definitions from illustrative examples, proposed alternatives and rationale.
- Prefer the most specific applicable canonical predicate. Merge equivalent assertions while preserving their supporting basis; retain independently meaningful parallel assertions.
- Do not turn optional, conditional, prohibited, planned or unresolved relationships into unconditional assertions of established facts.
- Preserve the distinction between a functional specification and an executed activity. An assertion about intended behavior is not evidence that the behavior has occurred.
- Apply only justified inference rules. For example, RDFS defines `subClassOf` as transitive; this does not establish transitivity for `uses`, `references` or `requires`. Do not materialize inferred closure by default.
- Permit cycles where semantically valid and multiple relationships between the same endpoints. Do not impose a universal hierarchy, mandatory root or predefined traversal order.
- Keep ownership, graph projection, extraction validation and context-selection policies separate from the vocabulary. Relationship semantics do not determine retrieval relevance by themselves.

## Illustrative assertions

The following assertions describe hypothetical objects; they do not introduce project-specific definitions or requirements.

| Source | Type | Target |
| --- | --- | --- |
| Electric motor | `subClassOf` | Motor |
| Motor M01 | `type` | Electric motor |
| Motor M01 | `isPartOf` | Vehicle V01 |
| Document parser | `hasInput` | Source document contract |
| Document parser | `hasOutput` | Parsed document contract |
| Document parser | `uses` | Parsing algorithm |
| Document parser | `requires` | Available character encoding |
| Document parser | `constrainedBy` | Input size limit |
| Document parsing function | `allocatedTo` | Processing component |
| Parsed document contract | `references` | Vocabulary definition |
| Document parser | `isDefinedBy` | Parser specification |
| Document parser | `implementedBy` | Parser implementation |
| Parsing requirement | `satisfiedBy` | Verified parser design |
| Parsing requirement | `validatedBy` | Parser test plan |
| Revised parsing algorithm | `wasDerivedFrom` | Reference parsing algorithm |
| Parser design | `wasInfluencedBy` | Prior design study |

## Deferred semantics and extension policy

The core is deliberately limited. The following established constructs remain outside it until a material specification requirement justifies their inclusion. They are not declared equivalent to existing core predicates.

| Semantic area | Candidate relationships or constructs | Foundation |
| --- | --- | --- |
| Transformation and process control | Consumption, result, effect, invocation (`consumes`, `yields`, `affects`, `invokes` as possible normalized labels) | [OPM][opm] |
| Execution provenance | `used`, `generated`, `wasGeneratedBy` | [PROV-O][prov-o] |
| Responsibility | `wasAttributedTo`, `wasAssociatedWith`, `actedOnBehalfOf` | [PROV-O][prov-o] |
| Membership | `member`, `hadMember` | [RDFS][rdfs], [PROV-O][prov-o] |
| Entity specialization | `specializationOf` | [PROV-O][prov-o] |
| Lifecycle | `isVersionOf`, `wasRevisionOf`, `replaces` | [DCMI][dcmi], [PROV-O][prov-o] |
| Specification refinement | `specifiedBy`, `elaboratedBy`, `decomposedBy` | [OSLC RM][oslc-rm] |
| Compliance | `conformsTo` | [DCMI][dcmi] |
| Interaction | Serving, Access, Flow, Triggering | [ArchiMate][archimate] |
| Configuration | `configures`, `selects` (within their respective artifact and version-selection scopes) | [SPDX][spdx], [OSLC CM][oslc-cm] |

Generic selection, correspondence, configuration, state modification, evaluation and evidential support remain incompletely represented by the core. Use an independently identifiable correspondence resource with explicit participant roles where appropriate, following the [W3C n-ary relations pattern][nary]; do not imply that generic references alone express the full correspondence.

Avoid imprecise association predicates (`relation`, for example) and unsupported synonyms. Do not treat `source` as universally interchangeable with derivation, or `specifiedBy` as equivalent to `isDefinedBy`. The [Dublin Core to PROV Mapping][prov-dc] provides precedent for investigating semantic subsumption rather than assuming equivalence.

Before extending the profile, demonstrate an independently meaningful assertion that cannot be preserved adequately using the core, including its applicable qualifications. Investigate existing semantic vocabularies and standards, document the proposed relationship's source and endpoint semantics, and validate it against representative positive and negative cases. Do not silently broaden an external predicate or claim equivalence where only a partial mapping exists.

## Validation and status

Validate the baseline against representative specification assertions and negative cases across different domains. Assess coverage, predicate discrimination, correct endpoint direction, abstraction consistency, qualification preservation, redundancy and traceability. Record uncovered assertions separately instead of forcing them into the closest available type.

The sixteen types constitute a selected baseline, not a proven minimal or complete ontology. Acceptance for a particular specification graph depends on demonstrated coverage and consistent application. No empirical validation of the combined profile is claimed here.

## References

### Core foundations

| Reference | Applicable scope |
| --- | --- |
| [W3C — RDF Schema 1.1][rdfs] (2014) | RDF and RDFS properties, classification, definition and entailment |
| [DCMI — DCMI Metadata Terms][dcmi] (2020) | Resource relationships |
| [OASIS — OSLC Requirements Management 2.1, Part 2: Vocabulary][oslc-rm] (2021), §3.1.2 | Dependency, constraint and specification traceability |
| [W3C — PROV-O: The PROV Ontology][prov-o] (2013) | Provenance properties and inverse naming |
| [ISO/IEC/IEEE 31320-1:2012 — Syntax and Semantics for IDEF0][idef0] | General functional interface roles |
| [W3C — Semantic Sensor Network Ontology][ssn] (2017), §4.8.2 | Declarative procedural inputs and outputs |
| [OMG — Systems Modeling Language v2.0][sysml], Part 1, §7.15 | Allocation |

### Supporting references

- [W3C — Dublin Core to PROV Mapping][prov-dc] (2013).
- [ISO 19450:2024 — Object-Process Methodology][opm].
- [The Open Group — ArchiMate][archimate].
- [SPDX 3.0.1 — RelationshipType][spdx].
- [OASIS — OSLC Configuration Management 1.0: Vocabulary][oslc-cm].
- [W3C — Defining N-ary Relations on the Semantic Web][nary] (2006).

[rdfs]: https://www.w3.org/TR/2014/REC-rdf-schema-20140225/
[dcmi]: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/2020-01-20/
[oslc-rm]: https://docs.oasis-open-projects.org/oslc-op/rm/v2.1/os/requirements-management-vocab.html
[prov-o]: https://www.w3.org/TR/2013/REC-prov-o-20130430/
[idef0]: https://www.iso.org/standard/60615.html
[ssn]: https://www.w3.org/TR/vocab-ssn-2017/#Procedure
[sysml]: https://www.omg.org/spec/SysML/2.0/
[prov-dc]: https://www.w3.org/TR/prov-dc/
[opm]: https://www.iso.org/standard/84612.html
[archimate]: https://www.opengroup.org/archimate-forum
[spdx]: https://spdx.github.io/spdx-spec/v3.0.1/model/Core/Vocabularies/RelationshipType/
[oslc-cm]: https://docs.oasis-open-projects.org/oslc-op/config/v1.0/os/config-vocab.html
[nary]: https://www.w3.org/TR/swbp-n-aryRelations/
