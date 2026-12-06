# Human-oriented specification structure

## Purpose

Establish a human-oriented organization of the specification that complements the semantic architecture represented by Floorplan.

The specification is decomposed into cohesive, independently maintainable documents connected through explicit semantic relationships. This decomposition supports selective context retrieval, but it does not necessarily establish a coherent reading progression for humans.

The objective is to organize the same specification collection into a comprehensible body of knowledge without duplicating content, modifying specification responsibilities or introducing a competing source of authority.

## Complementary views

Floorplan and MkDocs provide two complementary views of the same authoritative specification collection.

![Semantic navigation and human-oriented reading structure](assets/specification-views.svg)

| Perspective | Floorplan | MkDocs |
| --- | --- | --- |
| Primary purpose | Semantic navigation | Human comprehension |
| Organization | Relational graph | Hierarchical navigation |
| Navigation | Explicit semantic relationships | Topics and reading progression |
| Context retrieval | Selective and responsibility-oriented | Progressive and subject-oriented |
| Structure | Non-linear | Structured and ordered |

Floorplan identifies meaningful objects and relationships, allowing relevant specifications and references to be located according to a particular responsibility or question. MkDocs organizes the specification documents into a coherent reading structure.

Neither view introduces additional normative specification content. Both refer to the same authoritative specification documents.

## MkDocs as a specification organization mechanism

The immediate purpose of MkDocs is not website generation, visual presentation or deployment. Its native navigation configuration (`mkdocs.yml`) provides an explicit, human-oriented table of contents for the specification.

The navigation defines:

- Meaningful thematic groupings of specification documents.
- The order in which concepts are introduced.
- The progression from general principles to particular realizations.
- The conceptual prerequisites for understanding more specialized subjects.
- How independently maintained documents form a coherent specification as a whole.

The navigation hierarchy is a reading structure, not the semantic architecture. It may group and order documents differently from the graph or the physical repository structure.

## Separation of concerns

| Element | Responsibility |
| --- | --- |
| Specification allocation | Identifies the specification documents that must exist. |
| Specification responsibility | Defines what each document must describe and its boundaries. |
| Specification documents | Contain authoritative project-specific knowledge. |
| Floorplan | Represents meaningful knowledge objects and their semantic relationships. |
| MkDocs navigation | Defines how specification documents are organized for human reading. |
| External references | Provide authoritative knowledge maintained outside the project. |

Specification documents remain the authority for their content. The graph provides relational navigation, while the MkDocs configuration provides reading organization. External knowledge is referenced rather than unnecessarily reproduced.

## Information architecture for human comprehension

Design the reading structure from the allocated specification documents and their established responsibilities, considering their thematic relationships, conceptual dependencies and levels of abstraction.

The structure should support two complementary reading patterns: progressive understanding for a reader unfamiliar with the project, and direct access for a reader seeking specific information.

Do not mechanically reproduce the semantic graph, repository directory structure or software architecture in the navigation. Organizational groupings should serve human comprehension rather than imply additional semantic relationships or ownership boundaries.

## Expected result

A `mkdocs.yml` navigation configuration that expresses the coherent human-readable organization of the specification collection while preserving the responsibilities and semantic independence of its documents.

The navigation may subsequently serve as a reference for organizing the physical specification files where this improves maintainability. It must not require document duplication, responsibility reallocation or premature specification development.

Theme selection, website deployment and the final directory layout remain outside the scope of this design. The following quickstart describes how to use the two existing navigation mechanisms locally.


## Quickstart

Run the following commands from the project repository root. The specification documents, Floorplan architecture and MkDocs navigation must already be prepared, or be created through their respective authoring workflows. Neither rendering process resolves specification content.

### 1. Floorplan — generate and explore the semantic architecture

Floorplan requires Node.js 18 or newer and an installed Floorplan skill. Check Node.js with:

```bash
node --version
```

If the skill is not yet available, follow the [Floorplan installation guide](https://github.com/haydenschmitty/floorplan/blob/main/docs/getting-started.md) for your agent. Use the existing project installation when available.

**Generate the planned map.** Invoke the Floorplan skill in the repository and instruct the agent to use the specification allocation, responsibility definitions and semantic relationships as its inputs. Use the blueprint workflow for planned architecture; do not infer implementation from specification placeholders.

When `floorplan/plan.json` and `floorplan/architecture.json` have been prepared for the native blueprint workflow, the corresponding validation and build commands are:

```bash
node "<floorplan-skill-directory>/scripts/plan.mjs" .
node "<floorplan-skill-directory>/scripts/build.mjs" .
```

Replace `<floorplan-skill-directory>` with the actual installed skill directory containing `SKILL.md` and `scripts/`. If the project uses an adapted workflow, follow its documented build procedure instead. The native blueprint workflow produces the rendered graph and HTML viewer from the authored architecture and plan.

**Open the generated map.** Open `floorplan/index.html` directly in a browser, or start Floorplan's generated local server:

```bash
node floorplan/serve.mjs
```

Open <http://127.0.0.1:4378>. The server enables interactive agent-backed features when supported by the installed agent; the standalone HTML viewer does not require the server for basic navigation.

Stop the server with:

```bash
node floorplan/serve.mjs --stop
```

**Update the map.** After changing the authored architecture or blueprint, use the installed skill's refresh workflow:

```bash
node "<floorplan-skill-directory>/scripts/refresh.mjs" .
```

Do not manually edit generated `graph.json` or `index.html`. Preserve the specification-oriented representation and check reported validation issues. Upstream Floorplan normally ignores its output directory in Git; any decision to version authored architecture files is a project-specific policy, not part of this quickstart.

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
2. Update the Floorplan architecture when semantic objects or relationships change, then regenerate the map.
3. Update the MkDocs navigation when the reading organization or document paths change, then validate the build.

A successful render confirms that the relevant tooling can build its representation; it does not establish scientific correctness, semantic coverage or specification acceptance.

## Tool references

- [Floorplan — getting started](https://github.com/haydenschmitty/floorplan/blob/main/docs/getting-started.md)
- [Floorplan — skill workflow](https://github.com/haydenschmitty/floorplan/blob/main/skills/floorplan/SKILL.md)
- [MkDocs — getting started](https://www.mkdocs.org/getting-started/)
- [MkDocs — configuration](https://www.mkdocs.org/user-guide/configuration/)
- [MkDocs — command-line interface](https://www.mkdocs.org/user-guide/cli/)
