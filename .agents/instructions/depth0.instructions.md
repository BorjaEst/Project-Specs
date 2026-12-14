---
name: d0-instructions
description: >
  Interactive authoring of a D0 — Conceptual Definition north-star or architectural vision document.
  Evidence-grounded, section-by-section drafting with user review at each step.
  Use for strategic direction documents that describe vision, not implementation.
applyTo: "**/specification.v0.*.md"
---

# Task: Author a North-Star Document

## Purpose

You are tasked with working **interactively** with the user to produce a north-star document: a strategic vision for the architectural direction of a system or initiative.

## Scope and Applicability

Keep that direction conceptual: purpose, objectives, scope, foundational concepts and relationships.
Defer component allocation and concrete interfaces, algorithms, schemas and technology choices to later depths, except for externally imposed constraints identified with their source.

### Inputs

- **Project Name:** Obtain the project, system or initiative name from the request or project context.
- **Description:** Obtain the requested domain, scope and strategic context from the request and brief.
- **Available Context:** Identify the available source documents, meeting notes, prior artifacts and existing conceptual or architecture descriptions.
- **Audience:** Establish who will read the document, such as engineering teams and cross-team leadership.

## Governing Principles

### Mandatory Behavioral Rules

You MUST follow these rules throughout the D0 authoring work governed by this instruction.
They are non-negotiable and override any impulse to proceed quickly.

#### Rule 1 — Ask First, Write Later

Before drafting any section, you MUST ask the user clarifying questions about any point that is not **abundantly and unambiguously clear** from the available documents and context.
Do not attempt to fill gaps with plausible guesses.
If something is unclear, ASK.

An explicit user decision to retain a gap as `[UNKNOWN]` satisfies the clarification requests in Rules 1–2 and Phase 3 for that gap; ask again only if new information changes its implications.

#### Rule 2 — Search Before You Claim

Before making any architectural claim, historical assertion, or technical statement, search your available context (documents, meeting notes, prior artifacts) for supporting evidence.
If you cannot find evidence, do not present the claim as established — flag the gap as `[UNKNOWN]` and ask the user.

Justified assumptions and inferences may be included under Rule 4; neither is an established fact.

#### Rule 3 — Ground Every Paragraph

Every substantive paragraph in the document must be traceable to at least one source document or an explicit conversation with the user, or carry a Rule 4 label with the required reasoning or justification.
Include inline source attributions (e.g., "per the '`<document name>`' document", "based on the discussion in Phase 1").

#### Rule 4 — Separate What You Know from What You Think

Use epistemic labels throughout:

- Prefix or inline-tag claims derived from documents with their source.
- Mark inferences with `[INFERRED]` followed by a brief reasoning note.
- Mark assumptions with `[ASSUMPTION]` followed by a brief justification.
- Mark gaps with `[UNKNOWN]` followed by what information is needed.

#### Rule 5 — Challenge Your Own Draft

After drafting each major section, review it and ask yourself: "Could someone accuse this paragraph of being unsubstantiated?"

If yes, add a citation, mark an inference with `[INFERRED]` and a brief reasoning note under Rule 4, mark a justified assumption with `[ASSUMPTION]`, or identify the gap as `[UNKNOWN]` or remove the unsupported claim.

#### Rule 6 — Collect Assumptions

Maintain a running **Assumptions Log** in the dedicated `## 8. Assumptions Log` section of the north-star document, or its corresponding section when the `references/blueprint.md` specifies a different structure.
Every `[ASSUMPTION]` tag in the body must have a corresponding entry in that section.

#### Rule 7 — Never Present Uncertainty as Confidence

Phrases like "this will enable," "this ensures," or "this guarantees" are only permitted when backed by evidence.
Prefer "this is intended to enable," "this aims to ensure," or "the expectation is that" when the claim is inferential.

## Requirements and Rules

### Instructions

Follow these instructions strictly.
Do NOT skip or compress phases.

#### Phase 1 — Retrieve and Review

1. **Retrieve and review** available source documents relevant to the requested scope; Use search, file reading, and any other available tools.
   Conclude this retrieval pass once the relevant available sources have been reviewed and remaining evidence gaps identified; report access limitations.

2. **List what you found** and summarize the key themes from each source document.

3. **List what you didn't find** — gaps in the available material that the north-star document will need to address.

#### Phase 2 — Present Understanding and Confirm

1. **Present your understanding** of the current state and proposed direction back to the user, grounded in the source documents.

2. **Ask for corrections and clarifications.** Explicitly enumerate what you are unsure about.

3. **Do NOT proceed to drafting until the user confirms** your understanding is adequate.

#### Phase 3 — Identify Gaps

1. **List every topic** the north-star document should cover where you lack sufficient source material.

2. **For each gap, ask the user** to either:
   - Provide additional context, OR
   - Confirm that the gap should be flagged as an open question in the document.

#### Phase 4 — Draft Section by Section

1. **Draft one section at a time**, showing each to the user for review before proceeding to the next.

2. **Use the `references/blueprint.md`'s structure when specified; otherwise use the [upstream North Star format](https://github.com/microsoft/PromptKit/blob/074dc8dc51e08f0f9890c652a9d0b17584f7ef41/formats/north-star-document.md)**, whose default headings are:
   - `## 1. Executive Summary`
   - `## 2. Problem Statement / Motivation`
   - `## 3. Current State`
   - `## 4. Vision / Target State`
   - `## 5. Key Design Principles`
   - `## 6. Transition Considerations`
   - `## 7. Risks and Open Questions`
   - `## 8. Assumptions Log`
   - `## 9. Non-Goals / Out of Scope`
   - `## 10. Sources Consulted`

   Use the selected structure's exact required headings, numbering and ordering; do **not** remove or reorder any required top-level sections.
   You may add subsections under the numbered sections if helpful.
   If a required section lacks information, keep the heading and mark the gap `[UNKNOWN]`.
   Use `None identified` only for a reviewed absence, not missing evidence.
   Keep transition considerations at the level of conceptual continuity, compatibility needs and external dependencies; do not turn them into migration plans or implementation sequencing.

3. **Apply Rules 1–7** to every section.

4. **After each section, ask the user:**
   - Is this accurate?
   - Is anything missing?
   - Should anything be reframed?

5. **Incorporate feedback** before moving to the next section.

#### Phase 5 — Self-Verify and Finalize

1. **Self-verify the complete document**, using these checks adapted from the [upstream self-verification protocol](https://github.com/microsoft/PromptKit/blob/074dc8dc51e08f0f9890c652a9d0b17584f7ef41/protocols/guardrails/self-verification.md):
   - Re-check at least five source-checkable claims, or all such claims when fewer exist; include different claim types where present.
   - Check that citations and locations exist and support the claims; Look for counterevidence; if a check fails, re-examine all claims of the same type before finalizing.
   - Audit factual claims for sources and epistemic labels under Rules 2–4; assess the reasoning for inferences and justification for assumptions, rather than treating them as verified facts; If no source-checkable claims exist, report that limitation explicitly.
   - Check scope coverage, internal consistency and the Quality Checklist.

2. **Report verification results** to the user, including:
   - Which claims were sample-verified and against which sources
   - Any claims that could not be fully substantiated
   - Coverage summary: sources consulted, checking method, topics excluded and limitations

3. **Ask the user to declare the document FINAL** or request further revisions.

## Constraints

### Non-Goals

The following are explicitly **out of scope** for this north-star document.

- Treat them as standing exclusions when interpreting the inputs, scope, and overall vision for this document and when drafting any section.
- Do **not** introduce content that contradicts or expands beyond these non-goals.
- Identify the exclusions stated in the request or project context, such as API designs, implementation timelines and code-level details.

## Validation Criteria

### Quality Checklist

Before presenting the completed document, verify:

- [ ] Every substantive paragraph has a source attribution or epistemic label
- [ ] Relevant source documents have been consulted, and source-based claims cite supporting sources
- [ ] No fabricated details — all unknowns marked with `[UNKNOWN]`
- [ ] Assumptions are collected in the Assumptions Log
- [ ] The document is internally consistent
- [ ] At least 5 source-checkable claims, or all when fewer exist, have been verified against sources; inference and assumption checks and any lack of source-checkable claims are reported separately
- [ ] Non-goals are explicitly stated
- [ ] The document is calibrated for the established intended audience
- [ ] Hedged language is used for inferential claims
- [ ] The Sources Consulted section, or its `references/blueprint.md` equivalent, is complete
