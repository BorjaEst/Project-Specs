# Repository instructions

## Information authority

- `references/` contains external sources, reference implementations and methodological guidance.
- `drafts/` contains provisional specification work.
- `specs/` defines the accepted scientific and technical specification.
- `floorplan/` represents the planned or implemented software architecture.
- `docs/` explains the project to its intended audiences.
- Source code represents the implemented behavior.

## Working principles

- Read the applicable specifications, references and instructions before making decisions or changes.
- Reuse established standards, schemas, tools and skills before introducing project-specific alternatives.
- Retrieve relevant context through explicit references and architectural relationships; expand the scope when necessary to verify completeness or consistency.
- Preserve accepted decisions. Identify inconsistencies, assumptions, unsupported claims and unresolved questions explicitly.
- Maintain a single authoritative definition of each subject. Reference it instead of duplicating it.
- Update affected specifications, architecture and documentation when an authorized change requires it.
- Do not silently change project scope, accepted requirements, scientific semantics or repository versioning.
- For cross-cutting work, read the relevant files in `.github/instructions/` explicitly, even when path-specific activation does not load them.
