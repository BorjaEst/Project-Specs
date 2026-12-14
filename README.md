# Human-oriented specification structure

## Purpose

Establish a human-oriented organization of the specification that complements the semantic specification graph represented by Specplan.

The specification is decomposed into cohesive, independently maintainable documents connected through explicit semantic relationships. This decomposition supports selective context retrieval, but it does not necessarily establish a coherent reading progression for humans.

The objective is to organize the same specification collection into a comprehensible body of knowledge without duplicating content, modifying specification responsibilities or introducing a competing source of authority.

## Complementary views

Specplan and MkDocs provide two complementary views of the same authoritative specification collection.

![Semantic navigation and human-oriented reading structure](assets/specification-views.svg)

| Perspective       | Specplan                                                | MkDocs                           |
| ----------------- | ------------------------------------------------------- | -------------------------------- |
| Primary purpose   | Semantic navigation                                     | Human comprehension              |
| Organization      | Assertion graph with a configured vocabulary            | Hierarchical navigation          |
| Navigation        | Explicit semantic relationships                         | Topics and reading progression   |
| Context retrieval | Selective, evidence-bounded and responsibility-oriented | Progressive and subject-oriented |
| Structure         | Non-linear                                              | Structured and ordered           |

Specplan identifies meaningful specification objects and evidence-backed assertions, allowing relevant specifications and references to be located according to a particular responsibility or question. MkDocs organizes the specification documents into a coherent reading structure.

Neither view introduces additional normative specification content. Both refer to the same authoritative specification documents.

## MkDocs as a specification organization mechanism

The immediate purpose of MkDocs is not website generation, visual presentation or deployment. Its native navigation configuration (`mkdocs.yml`) provides an explicit, human-oriented table of contents for the specification.

The navigation defines:

- Meaningful thematic groupings of specification documents.
- The order in which concepts are introduced.
- The progression from general principles to particular realizations.
- The conceptual prerequisites for understanding more specialized subjects.
- How independently maintained documents form a coherent specification as a whole.

The navigation hierarchy is a reading structure, not the Specplan graph. It may group and order documents differently from the graph or the physical repository structure.

## Separation of concerns

| Element                      | Responsibility                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Specification allocation     | Identifies the specification documents that must exist.                                                       |
| Specification responsibility | Defines what each document must describe and its boundaries.                                                  |
| Specification documents      | Contain authoritative project-specific knowledge.                                                             |
| Specplan                     | Represents meaningful specification objects and evidence-backed assertions with their semantic relationships. |
| MkDocs navigation            | Defines how specification documents are organized for human reading.                                          |
| External references          | Provide authoritative knowledge maintained outside the project.                                               |

Specification documents remain the authority for their content. The Specplan graph provides relational navigation, while the MkDocs configuration provides reading organization. External knowledge is referenced rather than unnecessarily reproduced.

## Information architecture for human comprehension

Design the reading structure from the allocated specification documents and their established responsibilities, considering their thematic relationships, conceptual dependencies and levels of abstraction.

The structure should support two complementary reading patterns: progressive understanding for a reader unfamiliar with the project, and direct access for a reader seeking specific information.

Do not mechanically reproduce the semantic graph, repository directory structure or software architecture in the navigation. Organizational groupings should serve human comprehension rather than imply additional semantic relationships or ownership boundaries.

## Expected result

A `mkdocs.yml` navigation configuration that expresses the coherent human-readable organization of the specification collection while preserving the responsibilities and semantic independence of its documents.

The navigation may subsequently serve as a reference for organizing the physical specification files where this improves maintainability. It must not require document duplication, responsibility reallocation or premature specification development.

Theme selection, website deployment and the final directory layout remain outside the scope of this design. The following quickstart describes how to use the two existing navigation mechanisms locally.

## Quickstart

Run the following commands from the project repository root. The specification documents, Specplan graph and MkDocs navigation must already be prepared, or be created through their respective authoring workflows. Neither rendering process resolves specification content.

### 1. Specplan — validate and explore the semantic specification graph

Specplan requires Node.js 18 or newer and an installed Specplan skill. Check Node.js with:

```bash
node --version
```

Use the directory containing the skill's `SKILL.md` as `<specplan-skill-directory>`. Install the locked runtime dependencies once:

```bash
npm ci --prefix "<specplan-skill-directory>" --omit=dev --ignore-scripts
```

**Author the graph.** Specplan models independently identifiable specification objects and evidence-backed assertions. The authoring inputs are:

- `specplan/specification.json` — the project name, nodes and assertions.
- `specplan/config.json` — the project vocabulary and persistence settings; when present, it replaces the bundled defaults.

Invoke the Specplan skill in the repository and instruct the agent to use the specification allocation, responsibility definitions and semantic relationships as its inputs. Files and folders do not determine the graph; documents supply the evidence. Follow the skill's modelling guides for object boundaries, assertions and descriptions, and preserve stable identities when the graph already exists.

**Validate and build the map.**

```bash
node "<specplan-skill-directory>/scripts/build.mjs" . --check
node "<specplan-skill-directory>/scripts/build.mjs" .
```

Validation checks the v1 JSON structure, the configured vocabulary, unique identifiers and graph integrity. Building emits `specplan/generated/graph.json` and an offline `specplan/generated/index.html`. Replace `<specplan-skill-directory>` with the actual installed skill directory containing `SKILL.md` and `scripts/`. Use the reported output directory when `persistence.outputDirectory` overrides the default.

**Open the generated map.** Open `specplan/generated/index.html` directly in a browser. The viewer needs no scanner, live server or codebase access.

**Query the graph.** Use the query CLI against the generated `graph.json` for exact records or bounded context:

```bash
node "<specplan-skill-directory>/scripts/query.mjs" specplan/generated/graph.json relationships NODE_ID
node "<specplan-skill-directory>/scripts/query.mjs" specplan/generated/graph.json freshness .
```

Relationships keep the original assertion direction and evidence. A traversal or context selection is navigation, not a new claim.

**Update the map.** After changing the authoritative sources, update the authoring graph using the skill's maintenance workflow, validate the affected claims and dependencies, then rebuild. Do not manually edit generated `graph.json` or `index.html`. Report unresolved claims outside the graph with their locators. Rebuilding does not reconcile stale authoring data; run the freshness check when the representation may be out of date.

### 2. MkDocs — preview and build the human-readable specification

Use the project's Python environment and existing documentation dependencies. For a minimal installation, if MkDocs is not already provided:

```bash
python -m pip install mkdocs
```

The existing `mkdocs.yml` must identify the specification source directory and define the human-oriented `nav` hierarchy. For a specification collection under `specs/`, the relevant setting is:

```yaml
docs_dir: specs
```

Keep the actual navigation entries aligned with the existing specification documents. Navigation paths are relative to `docs_dir`. Do not create a second collection of Markdown files simply to publish the specification.

**Preview the specification.**

```bash
mkdocs serve
```

Open <http://127.0.0.1:8000>. MkDocs normally rebuilds the preview as source files change. Stop the development server with `Ctrl+C`.

**Validate and build the specification.**

```bash
mkdocs build --strict
```

The static site is written to the configured `site_dir` (default: `site/`). Strict mode treats build warnings as errors. Review any reported problems, including invalid navigation targets or links, without inventing specification content to make the build pass.

If the repository uses a differently named configuration file, select it explicitly with `-f` for both commands. Do not initialize a new MkDocs project over an existing specification collection.

### 3. Maintenance workflow

1. Update the authoritative specification documents when their content changes.
2. Update the Specplan authoring graph when semantic objects or assertions change, validate it, then rebuild the map.
3. Update the MkDocs navigation when the reading organization or document paths change, then validate the build.

A successful render confirms that the relevant tooling can build its representation; it does not establish scientific correctness, semantic coverage or specification acceptance.

## Tool references

- [Specplan — skill workflow](.agents/skills/specplan/SKILL.md)
- [Specplan — graph contract](.agents/skills/specplan/references/schema.md)
- [Specplan — maintaining graphs](.agents/skills/specplan/references/maintaining-graphs.md)
- [MkDocs — getting started](https://www.mkdocs.org/getting-started/)
- [MkDocs — configuration](https://www.mkdocs.org/user-guide/configuration/)
- [MkDocs — command-line interface](https://www.mkdocs.org/user-guide/cli/)
