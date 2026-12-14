---
name: d3-instructions
description: >
  Author and assess D3 — Detailed Design specifications: hierarchical design units,
  concrete interfaces, data and execution semantics, scientific computation,
  technical rationale and implementation readiness.
applyTo: "**/specification.v3.*.md"
---

# D3 — Detailed Design

## Purpose

Define the technical realization of D1 requirements and D2 allocations and logical contracts precisely enough for subsequent implementation and testing.

## Scope and Applicability

Use the `references/blueprint.md`'s content and organization; the concerns below are applicable authoring obligations, not mandatory chapters, a fixed document template or an engineering workflow.

Obtain the governing requirements, logical design, existing technical context, constraints and intended audience from the request and project documents.
Equations, pseudocode and implementation-oriented examples may clarify the design; do not implement or deploy the system as part of design authoring.

## Governing Principles

### Design scope and refinement

- Identify system-wide technical decisions, shared constraints and dependencies, then describe the design units that realize the allocated responsibilities.
  A unit may be a subsystem, component, module, class, routine, database or computational mechanism; it need not correspond to a source-code file.
- Apply the relevant concerns recursively to subordinate units until their responsibilities, interactions and processing are sufficiently defined for coding and testing.
  Explain how subordinate units collectively preserve parent obligations and boundary contracts.
  Simple units can be concise; complex units may require extensive subordinate descriptions.
- Technical decomposition remains D3 regardless of hierarchy depth or document length.
  Distinguish revealing a unit's internal organization from selecting a concrete realization of an abstract D2 element.
  Neither implies additional refinement depths.
- Explain how concrete design choices realize the logical design; reference its architecture rather than duplicating it.
  If detailed design exposes an inadequate D2 decision or an upstream inconsistency, identify the affected definitions, evidence, consequences and proposed correction for reconsideration.
  Do not silently change the governing architecture or preserve a demonstrated defect merely to maintain traceability.

## Requirements and Rules

### Design-unit coverage

Address the following concerns where applicable.
Combine or reference descriptions when that preserves clarity; do not generate eleven mandatory subsections for every unit.
Explain consequential exclusions or unresolved information.

- **Identification and responsibility:** Unambiguous unit name or existing identifier, purpose, boundary, allocated responsibilities and position in the design hierarchy.
- **Traceability:** Governing D1 requirements, D2 allocations and contracts, and applicable parent-unit obligations, using established identifiers or unambiguous linked references.
- **Interfaces:** Provided and consumed interfaces; participants, signatures or protocols, inputs and outputs, types, units, ranges, preconditions, guarantees, errors and compatibility/versioning rules.
  Define ordering, timing and interaction semantics where consequential.
- **Internal organization:** Subordinate units, their responsibilities, dependencies, collaboration and composition; concrete mappings to execution or deployment elements where needed.
- **Data and state:** Concrete structures, schemas, representations, relationships and invariants; ownership, initialization, lifecycle, persistence, access and synchronization.
  Define state transitions and serialization or storage details where applicable.
- **Processing:** Algorithms and control/data flow, execution order, branching, concurrency, synchronization, scheduling, timing, termination and externally observable effects.
  Specify enough logic to resolve consequential implementation choices.
- **Technical constraints:** Governing technologies and dependencies, configuration, environmental assumptions, resource budgets, performance limits and capacity under stated conditions; distinguish imposed constraints from selected solutions.
- **Failure behavior:** Detection, error representation and propagation, timeouts, retries, recovery, degraded operation and cleanup, with consistency and state effects where relevant.
- **Security and operation:** Trust boundaries, validation and access controls, sensitive-data handling, deployment/configuration, observability, rollback and recovery as applicable.
  Reference shared designs and completed assessments with their scope.
- **Verification:** Conformance and correctness criteria, review/analysis/test methods, representative nominal, boundary and failure cases, and expected outcomes or tolerances with their basis.
- **Rationale:** Significant choices, viable alternatives, selection basis, tradeoffs, assumptions, limitations and consequences of later changes; distinguish proposed from accepted decisions.

Specify interfaces and data at their authoritative location.
Use dedicated interface descriptions, data dictionaries, schemas or shared algorithm descriptions when justified by complexity, and link the units that provide or consume them.
Their placement as sections, appendices or separate artifacts follows the `references/blueprint.md`.
Do not duplicate authoritative contracts or create a separate document for every unit or depth by default.

### Scientific and computational design

For mathematical models, simulations, numerical algorithms, stochastic mechanisms or learning procedures, establish the applicable computational details alongside the unit's software design:

- **Mathematical realization:** State the selected formulation and its relationship to the D1 problem definition and D2 logical relationships.
  Reference scientific assumptions, intended use, boundary conditions and known limitations; identify additional assumptions introduced by the realization.
- **Quantities and configuration:** Define variable and parameter types, dimensions, domains, units, coordinate/index conventions, representations, initialization, admissible values and configuration dependencies.
  Reference authoritative definitions rather than changing their meaning.
- **Algorithms and execution:** Define computational steps, update order, stopping conditions and relevant complexity and memory needs.
  For stochastic behavior, specify distributions, sampling and random-state semantics.
  For learning, specify objective realization, update rules, initialization and stopping criteria as applicable.
- **Numerical behavior:** Explain precision, approximation and discretization choices, error controls, stability, convergence, conditioning and exceptional numerical behavior where relevant.
  Give tolerances and resource estimates with their assumptions and justification; do not invent guarantees.
- **Reproducibility:** Specify relevant inputs and their provenance, configurations, seeds/random-state handling, dependency/environment conditions and nondeterminism limits needed to reproduce the claimed computational behavior.
- **Assessment basis:** Define analytical checks, independent reference cases, expected outcomes and justified numerical tolerances.
  Distinguish verification of the implementation against the mathematical model, verification of computational solutions, and validation against appropriate referents for the intended use.
  State the domains and limitations of available evidence; proposed checks do not establish achieved conformance or empirical validity.

These are local scientific-computing authoring concerns informed by NASA modeling guidance, not a claim that every item is a requirement of NASA-STD-7009B.
Reference applicable model-credibility assessments and methods rather than reproducing their full procedures here.

### Traceability and unresolved decisions

Trace design choices to governing requirements directly or through their D2 allocation or parent contract.
Expose gaps and justify unallocated design elements as proposals rather than inventing requirements.
Distinguish inherited requirements, accepted derived requirements and proposed new obligations; give derived obligations their rationale and parent references.

Keep unsupported information explicit as `[UNKNOWN]`.
For unresolved decisions, identify the missing information, alternatives, affected units/contracts and impact on implementation or verification readiness.
Do not present discretionary choices as externally imposed constraints.
Preserve the user's acceptance and revision conventions; include revision history only when requested.

## Conventions

### Document presentation

Follow the `references/blueprint.md`'s organization and use headings to make units and shared definitions easy to locate.
Use labeled bullets or short paragraphs for explanatory coverage; reserve tables for comparisons, mappings and records whose columns support a common reading task.

For tables in D3 documents:

- Keep each body cell to at most 25 words and each body row to at most 50 words across all cells.
  Count visible text, including identifiers and link labels; exclude Markdown syntax and link destinations.
- Keep one independently understandable item per row.
  Move longer explanations, conditions, rationale and procedures into adjacent prose or a dedicated subsection, and link from the row.
- Preserve complete technical definitions, qualifications, traceability and verification criteria at their authoritative location.
  The word limits govern table presentation, not engineering coverage; do not omit obligations or split a single explanation into artificial rows to fit.
- Split wide tables by reader purpose when columns cannot be read comfortably together; preserve the identifiers needed to relate the views.

Use equations for mathematical definitions, pseudocode for processing logic and diagrams for relationships or behavior where they improve understanding.
Support diagrams with explicit semantics and references; a structural picture does not replace processing, state or interface definitions.
Prefer maintainable text-based representations where suitable.

## Validation Criteria

### Assessment criteria

- **Coverage and readiness:** Check that relevant requirements and D2 obligations reach concrete units and that each unit's applicable concerns are sufficiently defined for coding and testing.
  Identify consequential choices still left to implementers and qualify readiness by scope; document size does not establish completeness.
- **Composition and consistency:** Check parent/subordinate obligations, provider/consumer compatibility, shared data definitions, state effects, execution ordering, resource constraints and scientific conventions.
  Review affected dependencies and contracts when a local design changes; local completeness does not establish system-wide consistency.
- **Rationale and feasibility:** Check significant alternatives, technical assumptions, resource/performance claims, security and failure paths against governing inputs.
  Identify upstream corrections needed and the claims unresolved decisions prevent assessing.
- **Reviewability:** Check that readers can locate unit responsibilities, shared technical definitions, governing references and verification criteria through the `references/blueprint.md`'s organization.
  Concise summaries should preserve access to significant decisions without repeating detailed authoritative content.
- **Evidence:** Check source-based claims and references against available evidence, including contrary evidence.
  Report examined scope, methods, exclusions and limitations.
  Distinguish design review, planned verification, executed checks and their results; design documentation alone proves neither implementation correctness nor model validity.

## Methodological references

- [NASA SWEHB §5.13 — Software Design Description](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695674/5.13+-+SwDD+-+Software+Design+Description), especially §§3.1, 3.3 and 3.4: primary authoring content model for shared decisions, decomposition and detailed software-unit design.
  Its architectural material is referenced through D2 where appropriate.
- [NASA SWE-058 — Detailed Design, Version D](https://swehb.nasa.gov/pages/viewpage.action?pageId=211386519): engineering obligations for sufficient component definition, interfaces, processing, constraints, review and iteration with architecture.
- [NASA SWEHB §5.02 — Interface Design Description](https://swehb.nasa.gov/spaces/SWEHBVC/pages/50888761/5.02+-+IDD+-+Interface+Design+Description) and [§5.07 — Software Data Dictionary](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695667/5.07+-+SDD+-+Software+Data+Dictionary): complementary interface and data descriptions, not additional required documents or depth instructions.
- [NASA Systems Engineering Handbook §4.4 — Design Solution Definition](https://www.nasa.gov/reference/4-4-design-solution-definition/): realization choices, design definition, rationale and consistency with governing requirements.
- [NASA-STD-7009B](https://standards.nasa.gov/sites/default/files/standards/NASA/B/1/NASA-STD-7009B-Final-3-5-2024.pdf), especially §4.2: model-development evidence, mathematical representation, assumptions, verification, validation and uncertainty; a model-credibility reference rather than a software-design template.

These sources provide methodological provenance for this project adaptation; the operative rules are contained here.
This instruction does not assert compliance with NASA standards or adopt their entire document outlines.
The SWEHB mappings above follow the supplied research; direct acquisition of the linked SwDD, SWE-058, IDD and Data Dictionary pages remained unavailable during this revision, so their source review remains open.
