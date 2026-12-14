---
name: d2-instructions
description: >
  Author and assess D2 — Logical Design specifications: functional, structural,
  behavioral and temporal architecture, logical information, abstract contracts,
  allocation, rationale and cross-view consistency.
applyTo: "**/specification.v2.*.md"
---

# D2 — Logical Design

## Purpose

Express how the D1 functional definition is realized through a coherent logical architecture, sufficiently defined for D3 technical design.

## Scope and Applicability

Use the `references/blueprint.md`'s content and organization; the concerns below are authoring obligations, not mandatory specification chapters or an engineering workflow.

## Requirements and Rules

### Logical architecture coverage

- **Functions and flows:** Define logical transformations and sub-functions with their inputs, outputs and control flows, including relevant information, material or energy exchanges.
  Explain how decomposed behavior preserves the parent function.
  Describe functions separately from the elements realizing them; a function need not correspond to a separate software component.
- **Structure and responsibilities:** Establish the overall system context, logical elements, boundaries, responsibilities, dependencies and external relationships.
  Use black-box descriptions for exposed obligations and white-box descriptions for relevant internal collaboration.
  Support hierarchies with operational scenarios; a decomposition tree alone is insufficient.
  Refine where complexity, risk or required assessment justifies it, rather than to an arbitrary number of levels.
  Decomposition levels are distinct from D0–D3 refinement depths.
- **Behavior:** Describe how elements collaborate in operational scenarios, including stimuli, execution conditions, control and information flows, modes, state transitions and relevant failure paths.
  Identify detection, handling and recovery responsibilities.
  Distinguish a particular scenario trace from a description of all permitted behavior; make consequential alternatives and concurrency explicit.
- **Time:** State relevant ordering, synchronization, execution frequencies, durations, response constraints, timeouts and termination conditions.
  Distinguish event-driven from periodic behavior where needed.
  Relate temporal obligations to their sources or explain their derivation; identify missing timing information instead of inventing values.
- **Information and interfaces:** Define logical entities, relationships, meanings and exchanged information.
  Describe provided and required capabilities and their interaction semantics.
  Reference established D1 quantities and definitions rather than changing their meaning.
  For software and scientific systems, make applicable domains, units, coordinate/index conventions, conversions and compatibility conditions explicit.
- **Contracts:** Express applicable preconditions, guarantees, invariants and failure semantics at logical boundaries.
  Show that consumers meet provider preconditions, that provider guarantees meet consumer expectations, and how shared contracts compose.
  Distinguish the abstract information model and contract from a concrete schema, wire format or programming-language interface.

### Allocation and architectural rationale

- Use established D1 requirements, constraints, operational context and available validation evidence as the architectural basis.
  Identify unresolved or unvalidated inputs and their consequences; do not invent a different problem to fit a preferred architecture.
- Trace required functions to realizing elements, individually or collaboratively, and applicable requirements to functions, elements or governing contracts.
  Preserve existing identifiers or unambiguous references in both directions.
  Explain shared allocations and expose gaps, overlaps or conflicting allocations.
  Requirement allocation is not the same as assigning software to hardware or work to teams.
- Identify additional requirements introduced by architectural choices as derived requirements, with their rationale, parent references and responsible elements.
  Distinguish proposed obligations from established ones.
  When decomposition exposes an upstream inconsistency, identify the affected definitions and implications for reconsideration rather than silently redefining them; refinement is iterative and recursive.
- Explain significant partitioning, responsibility and interface decisions against governing requirements and stakeholder concerns.
  Record material alternatives, selection rationale, tradeoffs, assumptions and limitations.
  Explain dependency types and consequences; distinguish harmful coupling from intentional feedback and justify retained cycles.

## Conventions

### Views and representations

Select complementary views for the stakeholders' questions and the architecture's significant concerns.
Cover applicable functional, structural, behavioral and temporal relationships; combine views when their meanings remain clear.
Identify each view's purpose, scope, element and relationship meanings, notation and relevant constraints.
Support diagrams with enough text, tables or formal definitions to interpret their semantics.

| Information to communicate             | Suitable representations, selected as needed                                                                       |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Functions and transformations          | Functional hierarchies, activity or functional-flow diagrams with inputs, outputs and controls                     |
| Logical structure and responsibilities | Overview/decomposition diagrams, responsibility tables, black-box and white-box descriptions                       |
| Interactions, modes and states         | Sequence/activity diagrams, interaction descriptions, state machines or transition tables                          |
| Temporal relationships                 | Timing diagrams, ordering constraints and synchronization descriptions                                             |
| Logical information                    | Conceptual entity/class models, entity relationships or mathematical relations                                     |
| Interfaces and contracts               | Abstract interface descriptions, contract tables or formal predicates                                              |
| Allocation and rationale               | Requirement/function allocation matrices or equivalent references, explanatory prose and justified decision tables |

Use established notation, including PlantUML, mathematical notation and tables where appropriate.
Diagram types are options, not architectural patterns or required chapters.
Make relationship direction, exchanged items, guards and timing meanings clear; boxes and arrows alone do not define a contract.
Let the requested artifact and `references/blueprint.md` determine diagram placement and embedding.

Keep shared definitions authoritative and explain correspondences between views, including many-to-many mappings.
Check that names, quantities, responsibilities, interactions, states and constraints describe the same system.
A behavioral participant must map to a logical element or an explicitly identified external actor; a modeled exchange must agree with the corresponding interface.

Where LEAN, ESSENTIAL or THOROUGH detail settings are used, vary exposition rather than engineering coverage: LEAN can use concise overviews and tables, ESSENTIAL adds element descriptions, and THOROUGH adds justified deeper views.
None exempts applicable behavior, timing, contracts or allocation from being expressed.

## Constraints

### Refinement boundary

Keep D1 problem definitions and required behavior authoritative while defining their decomposition, collaboration and allocation.
Classify mathematical content by its role: a problem definition belongs to D1, a logical relationship or invariant may belong to D2, and a selected computational realization belongs to D3.

Preserve justified upstream technical constraints and identify their architectural implications.
Defer discretionary language-specific signatures, concrete classes, physical schemas, storage/wire formats, frameworks, deployment configurations, implementation algorithms and source-code layouts to D3.
Existing technical mappings may be referenced with their origin; they do not justify imposing unrelated realization choices.

## Validation Criteria

### Assessment criteria

- **Coverage and composition:** Trace relevant D1 requirements through functions, collaborations and contracts to the expected system behavior.
  Check that inputs and controls have identified sources, outputs have defined destinations or purposes, and parent obligations remain covered by their decomposition.
  Identify gaps rather than declaring an incomplete architecture complete.
- **Behavioral and temporal adequacy:** Use representative operational and failure scenarios to check interactions, states, ordering and synchronization.
  Examine consequential alternatives, concurrency and possible deadlock or nontermination where applicable; a few successful traces do not establish complete behavior.
- **Consistency and rationale:** Check allocation references, provider/consumer compatibility, information semantics and cross-view correspondences.
  Ensure derived requirements and significant decisions are justified and traceable.
  Identify unresolved conflicts and the claims they prevent assessing.
- **Reviewability and D3 readiness:** Assess whether intended readers can locate responsibilities, understand exchanges and constraints, follow a requirement to its logical realization, and identify the decisions left for D3.
  Support findings with specific passages and explain the impact of omissions; documentation usability is distinct from architecture correctness.
- **Evidence:** State how significant architectural claims can be assessed by review, analysis, demonstration, simulation or testing, with source-based or justified criteria.
  Separate proposed checks, completed assessments and their evidence.
  Architecture documentation and model checks alone do not demonstrate implementation conformance or empirical scientific validity.

## Methodological references

- [SEBoK — Logical Architecture](https://sebokwiki.org/wiki/Logical_Architecture), revision 78376, lead authors Alan Faisandier and Garry Roedler: functional, behavioral and temporal models, semantic representations, granularity and pitfalls.
- [NASA Systems Engineering Handbook, SP-2016-6105 Rev 2, §4.3](https://www.nasa.gov/reference/4-3-logical-decomposition/) and [§4.0](https://www.nasa.gov/reference/4-0-system-design-processes/): architectural relationships, functional/requirement allocation, derived requirements, rationale and iterative refinement.
- SEI Views and Beyond: [approach brochure](https://sei.cmu.edu/library/views-and-beyond-the-sei-approach-for-architecture-documentation/) (2018) and [documentation template](https://sei.cmu.edu/library/views-and-beyond-documentation-template/) (05 February 2006): stakeholder-relevant views, supporting semantics and information across views; the template is not adopted as the `references/blueprint.md`.
- Bachmann et al., [Documenting Behavior, CMU/SEI-2002-TN-001](https://sei.cmu.edu/library/documenting-software-architecture-documenting-behavior/), §§2–6: interactions, ordering, state and complementary behavioral representations.
- Nord et al., [A Structured Approach for Reviewing Architecture Documentation, CMU/SEI-2009-TN-030](https://sei.cmu.edu/library/a-structured-approach-for-reviewing-architecture-documentation/), §§2–4: review purpose, stakeholder questions, evidence and documentation fitness for use.

The explicit contract obligations and scientific information conventions above are local application rules extending these foundations, not claims that NASA or SEBoK prescribes every listed convention.
These references establish provenance; the operative rules are contained here and do not depend on automatically loading the linked documents.
