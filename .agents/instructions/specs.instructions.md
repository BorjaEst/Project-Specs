---
applyTo: "specs/**,drafts/**"
---

# Specification instructions

Develop and maintain coherent, precise and traceable scientific and technical specifications. `specs/` contains accepted definitions; `drafts/` contains provisional work.

## Specification structure

- Identify coherent, independently referable knowledge objects: concepts, requirements, responsibilities, contracts, mechanisms, procedures and decisions.
- Use the architectural boundary and description guidance in [choosing-boundaries.md](../../references/choosing-boundaries.md) and [writing-descriptions.md](../../references/writing-descriptions.md) where applicable. Do not confuse specification decomposition with software decomposition.
- Organize content by semantic cohesion and information locality. Keep explicit references to related definitions and supporting evidence.
- Define each concept authoritatively once. Use stable references rather than repeating definitions.

## Specification content

- Preserve the required level of abstraction and accepted scientific meaning.
- Specify applicable inputs, outputs, constraints, invariants, mathematical definitions, state transitions and acceptance conditions with sufficient precision for the intended purpose.
- Distinguish established knowledge, adopted requirements, hypotheses, assumptions and unresolved decisions.
- Ground scientific and technical claims in relevant sources from `references/`. Reconcile material differences between publications and reference implementations; do not invent evidence.
- Keep provisional changes in `drafts/` until authorized for inclusion in `specs/`.

## Verification

- Check completeness, consistency, traceability, terminology and mathematical correctness across affected definitions.
- Maintain semantic density without removing necessary conditions, qualifications or evidence.
- Identify downstream architectural, implementation and documentation impacts. Report unresolved questions and limitations instead of silently resolving them.
