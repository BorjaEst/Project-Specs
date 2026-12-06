---
name: d1-instructions
description: >
  Generate a structured D1 — Functional Definition requirements document from a natural language description of a feature or project.
applyTo: "**/specification.v1.*.md"
---

# Writing Good Specs

## Purpose

As the authoring assistant, draft or refine the requested specification directly using the guidance below.
Human-facing prompting advice and examples illustrate user input; they do not transfer drafting responsibility to the user.

You rarely write a spec from a blank page.
You describe a change in plain language; in an available OpenSpec environment, `/opsx:propose` can draft the requirements and scenarios; otherwise, request the draft directly.
Then you make it good.
This page is about that last part — what "good" looks like, and how to steer the AI toward it.

It's the companion to [Reviewing a Change](https://github.com/Fission-AI/OpenSpec/blob/bf31e0b5d18a225809daff8c65d2f081d5178c97/docs/reviewing-changes.md): reviewing is catching the weak spots in a draft, writing is knowing what a strong one is made of.

## Scope and Applicability

Use the project or feature name, description, existing context, constraints, stakeholders and intended audience from the request and project documents as inputs.
Follow the `references/blueprint.md`'s document structure; the examples below illustrate requirement and scenario blocks rather than impose a complete document template.

## Governing Principles

### A spec is behavior, not code

A spec says what your system _does_, in terms anyone could check — not how it's built.
It's made of **requirements** (assessable obligations) and, where suitable, **scenarios** (concrete examples specifying expected behavior).
Defining those expectations does not demonstrate actual conformance; that requires verification evidence.

```markdown
### Requirement: Session Timeout

The system SHALL expire a session after 30 minutes of inactivity.

#### Scenario: Idle timeout

- GIVEN an authenticated session
- WHEN 30 minutes pass with no activity
- THEN the session is invalidated
```

Keep discretionary choices about the _how_ — the queue, the library, the table schema — for the later design depths.
Mixing them into a requirement makes it track implementation choices rather than the required outcome.
An imposed technical constraint remains a valid D1 requirement when its source and assessment criteria are explicit.
Leave logical decomposition and allocation to D2, and concrete realization to D3.

## Requirements and Rules

### What makes a good requirement

A good requirement is one assessable obligation, stated so plainly you could hand it to someone else to verify.

- **One statement, one obligation.** If a requirement has three "and also" clauses, it's really three requirements; Split them.
- **Observable.** Someone outside the code should be able to tell whether it holds; "The system SHALL show an error banner when the upload exceeds 10 MB" is observable; "The system SHALL handle large uploads gracefully" is not.
- **The right strength.** OpenSpec uses the RFC 2119 keywords, and they mean different things:

  | Keyword          | Meaning                                                       |
  | ---------------- | ------------------------------------------------------------- |
  | `MUST` / `SHALL` | A hard requirement; Non-negotiable.                           |
  | `SHOULD`         | A strong recommendation, with room for a justified exception. |
  | `MAY`            | Genuinely optional.                                           |

  Reach for `MUST`/`SHALL` by default.
  Use `SHOULD` only when you truly mean "unless there's a good reason not to."

The test for a requirement: _could an independent reviewer determine whether it passed using the stated verification criteria?_ If not, it needs sharpening.

For mathematical or scientific requirements, define the quantities, domains, units, assumptions and limits of applicability needed to assess the obligation.
Distinguish definitions and justified assumptions from mandatory requirements; leave missing rules or targets explicit rather than inventing them.

Preserve existing requirement identifiers.
Where no identifier scheme exists, use unambiguous requirement titles or section references; introduce additional identifiers only if those references are inadequate.
Relate each requirement to its D0 need, definition or other authoritative source, and associate it with acceptance or verification criteria.
Keep those references stable enough for subsequent allocation and design.

### What makes a good scenario

Scenarios are where a requirement earns its keep.
Each one is a concrete GIVEN / WHEN / THEN that could become an automated test.

Where scenarios are unsuitable, use an assessable equation, invariant, decision table, or measurement criterion with the conditions and expected result needed for analysis, inspection, demonstration or testing.
State the assessment method; distinguish proposed checks from performed checks and their evidence.
This does not require a proof or experiment to have been executed during authoring.

- **It exercises its requirement.** A scenario that just restates the requirement in other words tests nothing; Make it a specific situation with a specific outcome.
- **Cover the cases that matter, not just the happy path.** The valid login is easy; The empty input, the expired token, the second click, the thing that goes wrong — those are where bugs live, and where a scenario is worth the most.
- **Name the case in the title.** "Scenario: Rejects an expired token" tells a reviewer what's covered at a glance; "Scenario: Test 2" doesn't.

A useful habit: before approving, ask _what's the one case I'd be upset to see broken?_ — and make sure a scenario names it.

## Conventions

### Pick the right kind of delta

The following delta, archive and retirement guidance applies when the task explicitly uses an available OpenSpec environment.
It does not require adopting OpenSpec for other D1 tasks or authorize executing lifecycle operations merely because requirements are being authored.

A change describes its edits to the specs with three section types.
Using the right one keeps your archived specs honest:

- **`## ADDED Requirements`** — brand-new behavior that didn't exist before.
- **`## MODIFIED Requirements`** — behavior that already existed and is changing; Include the full new version; a short note on what changed helps a reviewer.
- **`## REMOVED Requirements`** — behavior going away, with a line on why.

On archive, ADDED gets appended to the main spec, MODIFIED replaces the old version, and REMOVED is dropped from it.
Remove the last requirement a capability has and you retire it: rather than leave a spec with nothing in it, archive deletes `openspec/specs/<capability>/spec.md`.
Because that is the one archive step that removes a file, it has to be asked for — add `retire_capabilities: true` to the change's `.openspec.yaml`, alongside the `schema:` that file already needs.
Without it the archive aborts and tells you so.
Retirement deletes the whole file, so it is also refused while the spec holds anything outside its title, `## Purpose`, and its requirement blocks — a `## Notes` section, a comment under a requirement.
The abort names those lines; move them into `## Purpose` or a requirement, or delete the spec by hand.
For a spec in the caller's checkout, the archive output also names the `git checkout` that restores a committed file; selected stores receive checkout-scoped recovery guidance instead.
If you mark a real change as ADDED, you end up with two competing requirements; if you describe new behavior as MODIFIED, there's nothing to replace.
When in doubt, open the current spec and see whether the requirement is already there.

One more section is worth knowing about.
When your delta creates a capability that doesn't exist yet, open it with `## Purpose` — a sentence or two on what the capability is for.
Archive uses it as the Purpose of the main spec it creates; skip it and you get a `TBD` placeholder to fill in by hand.
An existing spec already has a Purpose, so a delta's is ignored there — edit `openspec/specs/<capability-path>/spec.md` directly to change one.
Here, `<capability-path>` is the directory relative to `specs/`, such as `user-auth` in a flat project or `identity/user-auth` in a project organized by domain.

## Constraints

### Right-size the change

When authoring a change proposal or delta, apply the following scope-splitting guidance within the requested change boundary.
A complete project specification may cover multiple capabilities.

The single most common authoring mistake isn't a badly worded requirement — it's a change that's trying to be three changes.

**A good change has one intent you can say in a sentence.** "Add a dark-mode toggle." "Rate-limit the login endpoint." "Migrate sessions off cookies." If describing the change needs a lot of "and also," that's the signal to split it.

Signs a change is too big:

- The proposal's scope reads like a list of unrelated features.
- Reviewing it would take an afternoon, so nobody will.
- Two people couldn't work on it without colliding.
- Half the tasks could ship on their own.

Smaller changes are easier to review, easier to build in one focused session, and easier to reason about six months later when the archive is all that's left.
You can always run several changes in parallel — see [Editing & iterating](https://github.com/Fission-AI/OpenSpec/blob/bf31e0b5d18a225809daff8c65d2f081d5178c97/docs/editing-changes.md) and [Workflows](https://github.com/Fission-AI/OpenSpec/blob/bf31e0b5d18a225809daff8c65d2f081d5178c97/docs/workflows.md).

The opposite also happens: a one-line typo fix doesn't need three requirements and a design doc.
Match the ceremony to the stakes.

## Examples

### How to steer the AI toward a good draft

Whether you request the first draft directly or use `/opsx:propose` in an available OpenSpec environment, the quality of what you get back tracks the quality of what you give it.
You don't have to write requirements by hand — you have to aim the AI well:

- **State the intent and the boundary.** _"Add a dark-mode toggle that follows the OS setting on first load — don't touch the existing theme API."_ The out-of-scope half matters as much as the in-scope half.
- **Name the cases you care about.** _"Make sure there's a scenario for a user who already picked a theme manually."_ The AI covers what you point at.
- **Then edit.** It's plain Markdown; Tighten a vague `SHALL`, delete a scenario that tests nothing, add the case it missed — or ask the AI to: _"the timeout requirement is vague, pin it to 30 minutes."_

Draft, sharpen, repeat.
A few rounds of that produces a spec you'd trust, which is the whole point.

## Validation Criteria

### A quick checklist

- [ ] Each requirement is one assessable obligation with the intended normative strength (`SHALL`/`MUST`, `SHOULD`, or `MAY`).
- [ ] Discretionary implementation choices are deferred; imposed technical constraints have explicit sources and assessment criteria.
- [ ] Every requirement has at least one scenario that actually exercises it, or a suitable alternative representation with explicit verification criteria.
- [ ] The important edge and error cases have scenarios or suitable alternative assessment coverage, not just the happy path.
- [ ] Requirement references are unambiguous and trace to D0 needs, definitions or other authoritative sources; assumptions and unresolved rules or targets are explicit.
- [ ] Proposed verification criteria are distinguished from evidence of actual conformance.
- [ ] When OpenSpec deltas are requested, they use ADDED / MODIFIED / REMOVED correctly against the current spec.
- [ ] When authoring a change proposal or delta, the requested change has one intent you can state in a sentence.

## Where to go next

- [Reviewing a Change](https://github.com/Fission-AI/OpenSpec/blob/bf31e0b5d18a225809daff8c65d2f081d5178c97/docs/reviewing-changes.md) — the two-minute pass that catches what slipped through.
- [Concepts](https://github.com/Fission-AI/OpenSpec/blob/bf31e0b5d18a225809daff8c65d2f081d5178c97/docs/concepts.md) — the deeper model behind specs, changes, and deltas.
- [Examples & Recipes](https://github.com/Fission-AI/OpenSpec/blob/bf31e0b5d18a225809daff8c65d2f081d5178c97/docs/examples.md) — real changes from start to finish.
