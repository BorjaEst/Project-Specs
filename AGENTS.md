# Repository instructions

## Information authority

- `references/` contains external sources, reference implementations and methodological guidance.
- `drafts/` contains provisional specification work.
- `specs/` defines the accepted scientific and technical specification.
- `floorplan/` contains the navigable map of the specifications and their relationships, including planned or implemented architecture where applicable.
- `docs/` explains the project to its intended audiences.
- Source code represents the implemented behavior.

## Graph-based specification management

Use the Floorplan skill to maintain and navigate a graph of the project specifications.
Reuse its native schemas, tools and workflows, guided by `references/blueprint.md`, `references/schema.md`, `references/choosing-boundaries.md` and `references/writing-descriptions.md`.

- Represent coherent, independently identifiable specification objects with stable identities, concise descriptions and references to their authoritative definitions in `specs/`.
- Represent explicit, directed relationships supported by the specifications.
  Use native Floorplan node and edge semantics; use labels and descriptions to clarify relationships.
  Do not infer semantic dependencies from document proximity or directory structure.
- Before specification-dependent work, locate the relevant objects in the graph, follow their dependencies to retrieve the required context, and read the authoritative specification files.
  Follow incoming relationships to assess the impact of proposed changes.
  Expand the traversal where necessary for correctness; do not load unrelated content by default.
- When specifications change, reconcile affected objects and relationships, update the map and run the applicable Floorplan validation.
  Report missing references, incomplete coverage, unsupported relationships and discrepancies rather than treating an incomplete graph as authoritative.
- If the map is missing, stale or insufficient, consult the source specifications directly and identify the gap.
  Never use graph summaries as substitutes for authoritative content.

Maintain compatibility with Floorplan.
Do not introduce parallel graph formats or custom tooling unless a demonstrated requirement cannot be satisfied by its native capabilities.

## Working principles

- Read the applicable specifications, references and instructions before making decisions or changes.
- Reuse established standards, schemas, tools and skills before introducing project-specific alternatives.
- Retrieve context using the specification graph as described below.
- Preserve accepted decisions.
  Identify inconsistencies, assumptions, unsupported claims and unresolved questions explicitly.
- Maintain a single authoritative definition of each subject.
  Reference it instead of duplicating it.
- Update affected specifications, architecture and documentation when an authorized change requires it.
- Do not silently change project scope, accepted requirements, scientific semantics or repository versioning.
- For cross-cutting work, read the relevant files in `.github/instructions/` explicitly, even when path-specific activation does not load them.
