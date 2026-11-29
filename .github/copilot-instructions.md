
# Specification engineering

## Purpose

Use [NASA Systems Engineering](https://www.nasa.gov/reference/systems-engineering-handbook/) as the methodological foundation.
The four refinement depths are a project adaptation, not a NASA-prescribed document sequence.

## Scope and Applicability

### Task depth and context

Use the depth explicitly selected for the task:

- [D0 — Conceptual Definition](instructions/depth0.instructions.md)
- [D1 — Functional Definition](instructions/depth1.instructions.md)
- [D2 — Logical Design](instructions/depth2.instructions.md)
- [D3 — Detailed Design](instructions/depth3.instructions.md).

Exactly one primary authoring instruction governs each depth.
If a required depth is unspecified, ask for it.

Before specification work, read the requested target and relevant project context; before authoring, explicitly load or read the applicable depth instruction.
Links and filename matching alone do not guarantee context inclusion or select task depth.
For work spanning depths, identify the scope governed by each instruction.

Missing or empty project documents limit project-specific assessment; continue work independent of those gaps and do not invent requirements or claim compliance with unavailable criteria.

## Governing Principles

### Responsibilities and authority

- The [brief](../brief.md) owns project purpose, objectives and scope; the [blueprint](../blueprint.md) owns project-specific content, structure and acceptance obligations.
- Agents provide specialized expertise independent of depth.
  Depth instructions provide authoring rules and abstraction boundaries.
  Skills provide reusable engineering methods.
- The target specification and user-identified accepted baselines contain established definitions, requirements and decisions.
  Preserve their meaning and trace refinements to their governing sources; raise proposed changes explicitly.
- The user controls acceptance, versioning and publication.
  Do not introduce revision files, historical review records or acceptance administration unless requested.

### Recursive refinement

Apply the four refinement depths recursively to systems and their constituent elements.
Abstraction depth is independent of decomposition granularity, system complexity, document organization and length.

Refine elements to the extent required by their responsibilities and the applicable depth.
Maintain consistency with parent definitions, shared contracts and related elements.
Reference authoritative definitions rather than duplicating them.

## Constraints

### Scope and conflicts

Edit only artifacts authorized by the request.
Implementation and delivery management are outside specification engineering; analytical reasoning and verification supporting the requested specification remain within scope.
Distinguish evidence and executed checks from assumptions, proposals and unexecuted procedures.

Preserve upstream skills unchanged.
Invoke a skill only when its mandatory obligations and dependencies fit the task; do not invoke it and then selectively ignore incompatible rules.

Report conflicts between applicable artifacts before affected work.
Resolve them at their source through an authorized correction rather than assuming shared instructions override agent rules.
Preserve compatible specialized methods, workflows and quality criteria.
