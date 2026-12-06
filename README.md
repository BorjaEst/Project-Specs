# Human-oriented specification structure

## Purpose

Establish a human-oriented organization of the specification that complements the semantic architecture represented by Floorplan.

The specification is decomposed into cohesive, independently maintainable documents connected through explicit semantic relationships. This decomposition supports selective context retrieval, but it does not necessarily establish a coherent reading progression for humans.

The objective is to organize the same specification collection into a comprehensible body of knowledge without duplicating content, modifying specification responsibilities or introducing a competing source of authority.

## Complementary views

Floorplan and MkDocs provide two complementary views of the same authoritative specification collection.

![Semantic navigation and human-oriented reading structure](assets/specification-views.svg)

| Perspective | Floorplan | MkDocs |
| --- | --- | --- |
| Primary purpose | Semantic navigation | Human comprehension |
| Organization | Relational graph | Hierarchical navigation |
| Navigation | Explicit semantic relationships | Topics and reading progression |
| Context retrieval | Selective and responsibility-oriented | Progressive and subject-oriented |
| Structure | Non-linear | Structured and ordered |

Floorplan identifies meaningful objects and relationships, allowing relevant specifications and references to be located according to a particular responsibility or question. MkDocs organizes the specification documents into a coherent reading structure.

Neither view introduces additional normative specification content. Both refer to the same authoritative specification documents.

## MkDocs as a specification organization mechanism

The immediate purpose of MkDocs is not website generation, visual presentation or deployment. Its native navigation configuration (`mkdocs.yml`) provides an explicit, human-oriented table of contents for the specification.

The navigation defines:

- Meaningful thematic groupings of specification documents.
- The order in which concepts are introduced.
- The progression from general principles to particular realizations.
- The conceptual prerequisites for understanding more specialized subjects.
- How independently maintained documents form a coherent specification as a whole.

The navigation hierarchy is a reading structure, not the semantic architecture. It may group and order documents differently from the graph or the physical repository structure.

## Separation of concerns

| Element | Responsibility |
| --- | --- |
| Specification allocation | Identifies the specification documents that must exist. |
| Specification responsibility | Defines what each document must describe and its boundaries. |
| Specification documents | Contain authoritative project-specific knowledge. |
| Floorplan | Represents meaningful knowledge objects and their semantic relationships. |
| MkDocs navigation | Defines how specification documents are organized for human reading. |
| External references | Provide authoritative knowledge maintained outside the project. |

Specification documents remain the authority for their content. The graph provides relational navigation, while the MkDocs configuration provides reading organization. External knowledge is referenced rather than unnecessarily reproduced.

## Information architecture for human comprehension

Design the reading structure from the allocated specification documents and their established responsibilities, considering their thematic relationships, conceptual dependencies and levels of abstraction.

The structure should support two complementary reading patterns: progressive understanding for a reader unfamiliar with the project, and direct access for a reader seeking specific information.

Do not mechanically reproduce the semantic graph, repository directory structure or software architecture in the navigation. Organizational groupings should serve human comprehension rather than imply additional semantic relationships or ownership boundaries.

## Expected result

A `mkdocs.yml` navigation configuration that expresses the coherent human-readable organization of the specification collection while preserving the responsibilities and semantic independence of its documents.

The navigation may subsequently serve as a reference for organizing the physical specification files where this improves maintainability. It must not require document duplication, responsibility reallocation or premature specification development.

Theme selection, website deployment, tooling integration and the final directory layout are outside the scope of this conceptual design.
