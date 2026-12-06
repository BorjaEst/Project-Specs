---
applyTo: "floorplan/**"
---

# Architecture instructions

Maintain an accurate, navigable representation of the project's planned or implemented architecture using Floorplan.

## References

Read the applicable guidance before creating or modifying architectural representations:

- [Blueprint](../../references/blueprint.md)
- [Schema](../../references/schema.md)
- [Choosing boundaries](../../references/choosing-boundaries.md)
- [Writing descriptions](../../references/writing-descriptions.md)

Use the Floorplan skill and its native schemas, workflows and validation scripts. Preserve upstream guidance and identify project-specific adaptations explicitly.

## Architectural representation

- Derive planned architecture from `specs/` and implemented architecture from source code. Distinguish planned, implemented and unresolved elements.
- Identify meaningful architectural responsibilities and explicit relationships. Do not equate directory structure with semantic structure.
- Preserve links to the relevant specification and supporting references where the native format permits them.
- Use native Floorplan node and relationship types according to their defined semantics. Do not force unsupported semantic relationships into misleading types.
- Record representation limitations. Propose extensions only when an established requirement cannot be represented adequately; preserve compatibility with the native schema.

## Maintenance

- Maintain `plan.json`, `architecture.json` and applicable descriptions using the Floorplan workflow.
- Regenerate generated artifacts through Floorplan; do not edit `graph.json` or `index.html` directly.
- Validate the representation and resolve inconsistencies against its source. Report unresolved warnings and coverage gaps.
- Respect Floorplan's local-output and version-control conventions; do not change tracking policy without approval.
