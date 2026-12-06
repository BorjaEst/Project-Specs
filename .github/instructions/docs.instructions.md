---
name: mkdocs-instructions
description: >
  Maintain the human-oriented specification structure through MkDocs:
  information architecture, conceptual organization, reading progression,
  navigation naming and specification coverage.
applyTo: "mkdocs.yml,mkdocs.yaml"
---

# MkDocs instructions

Maintain a coherent, accessible, human-oriented representation of the project's specification.

## Information architecture

- Derive the navigation structure from the architecture, blueprint, schema and authoritative specification responsibilities.
- Organize specifications according to thematic cohesion, conceptual dependencies, abstraction levels and progressive understanding.
- Introduce foundational concepts before their specialized applications where appropriate.
- Use Floorplan to understand semantic relationships without mechanically reproducing the graph as a navigation hierarchy.
- Treat the navigation structure as the human-oriented table of contents of the specification.
- Avoid unnecessary navigation depth and organizational categories.

## Navigation naming

- Use concise, descriptive labels, preferably one to three words and no more than 30 characters.
- Exploit parent category context to eliminate redundant terminology.
- Preserve established scientific and technical names.
- Avoid unfamiliar abbreviations and unnecessarily qualified labels.
- Keep navigation labels independent of document titles, filenames and specification identities.

## Specification authority

- Reference authoritative specification documents without duplicating their content.
- Preserve specification responsibilities, boundaries and semantic relationships.
- Do not introduce specification content or architectural decisions through navigation.
- Do not mechanically reproduce the repository directory structure.
- Preserve the distinction between internal specifications, external references and native artifacts.

## Configuration

- Prefer native MkDocs functionality and established project conventions.
- Preserve compatible themes, plugins, extensions and settings.
- Do not introduce unnecessary dependencies or custom mechanisms.

## Verification

- Verify complete coverage of applicable specification documents.
- Verify navigation paths, naming consistency and reading progression.
- Validate the configuration using a strict MkDocs build.
- Report unresolved inconsistencies and verification limitations.
