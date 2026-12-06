---
applyTo: "floorplan/**"
---

# Schema instructions

Maintain an accurate, navigable representation of the project's specification architecture using Floorplan.

## References

Use the Floorplan data model defined in [Schema](../../references/schema.md) as the authoritative reference.

Read the following guidance when applicable:

- [Blueprint](../../references/blueprint.md)
- [Choosing boundaries](../../references/choosing-boundaries.md)
- [Writing descriptions](../../references/writing-descriptions.md)

Use the Floorplan skill and its native schemas, workflows and validation scripts. Do not duplicate or redefine upstream guidance.

## Project conventions

- Represent independently identifiable specification units as nodes and explicit semantic relationships as edges.
- Establish node boundaries according to specification responsibilities rather than directory structure alone.
- Use native node and relationship kinds according to their defined semantics.
- Use relationship labels to express project-specific semantics without misrepresenting native relationship kinds.
- Maintain traceability between architecture nodes, authoritative specifications and supporting references.
- Distinguish planned, implemented and unresolved elements.
- Document representation limitations and propose extensions only when established requirements cannot be represented adequately.

## Maintenance

- Maintain architecture representations in accordance with the referenced schemas and Floorplan workflow.
- Preserve consistency between the architecture, specifications and implementation.
- Generate derived artifacts through Floorplan rather than modifying them directly.
- Validate changes using native validation scripts and report unresolved inconsistencies and coverage gaps.
- Preserve upstream references and existing version-control conventions.
