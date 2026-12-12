---
title: "Ontology Pipeline Workbench — Product and UX Design"
status: "proposed"
last_reviewed: "2026-12-12"
---

# Ontology Pipeline Workbench — Product and UX Design

**Owner:** Synanton UI / Syntology  
**Implementation home:** `synanton/ui`, `apps/web`  
**Semantic authority:** Syntology through the Synanton Platform API (`synapt`)  
**Related:** [Knowledge Discovery UI proposal](./knowledge-discovery-ui-proposal.md), [UI ontology workspace #33](https://github.com/synanton/ui/issues/33), [UI ontology editor #34](https://github.com/synanton/ui/issues/34), [UI ontology selection #35](https://github.com/synanton/ui/issues/35), [Platform ontology management API #895](https://github.com/synanton/platform/issues/895), [Platform ontology binding #896](https://github.com/synanton/platform/issues/896).

## 1. Product decision

Synanton should provide a first-class **Ontology Workbench** inside the existing web workbench. It should be a structured environment for building and governing semantic assets, not merely a class/property editor or a graph visualization page.

Use [Ontology Pipeline Studio](https://jesstalisman-ia.github.io/ontology-pipeline/) as a concrete reference example to **analyze the interface**, not merely as a list of stages. Review its project overview and project switching, six-stage navigation, stage-specific forms and panels, progressive guidance, contextual checklists, ontology sub-tabs (CBox/TBox/ABox/Check), RDF inspection/export, and the Query/Graph views. Assess which interaction patterns make the pipeline understandable and inspectable, what should be adapted for Synanton's multi-user governed workbench, and what should be deliberately changed (especially persistence, permissions, validation authority, release management and stage gating). Adopt useful patterns, not its implementation: do not copy its book text, visual assets, or sample project data. The Synanton implementation remains one versioned Ontology Pipeline Project package, with internally versioned artifacts.

The Synanton workbench should support these stages:

1. **Controlled vocabulary** — terms, preferred labels, alternatives, definitions, provenance and editorial rules.
2. **Metadata application profile** — metadata elements, obligations, cardinality, value/encoding rules and system crosswalks.
3. **Taxonomy** — concept schemes and explicitly typed hierarchical relations.
4. **Thesaurus** — associative relations, scope notes, collections, lexical variants and mappings to external vocabularies.
5. **Ontology** — ontology governance record (CBox), classes and properties (TBox), test individuals (ABox), and validation including SHACL.
6. **Knowledge graph** — query and inspect instance graphs, ontology structure and evidence-backed graph projections.

The pipeline is a guided method, not a requirement that every project must use every artifact. Stages can be marked not applicable with a rationale. Users can revisit earlier stages; changes must mark dependent validations and derived artifacts stale rather than silently rewriting them.

## 2. Product boundaries and ownership

| Concern | Owner | Workbench responsibility |
|---|---|---|
| Ontology identity, drafts, releases, stable IDs, validation, governance, publication | **Syntology** in `synanton/platform` | Present platform capabilities and workflows; never create a second semantic authority |
| Vocabulary, metadata profile, taxonomy, thesaurus, ontology authoring | **Syntology** domain model and APIs | Structured forms, tables, trees, inspectors, diffs and validation diagnostics |
| Search, entity and evidence navigation | Platform APIs / existing knowledge workbench | Preserve shared context and provenance |
| Canonical source assertions, evidence graph, graph identity and projections | GraphLab research PoC; platform graph modules for integrated runtime | Show graph data returned by the relevant API; do not make GraphLab's local registry canonical |
| Model-generated extraction or semantic candidates | **Ontony** | Surface candidates only when an explicit proposal contract exists; always show evidence and provenance |
| Human decision, approval and publication | Syntology governance | Permissioned review and publication; model output is never auto-canonical |

The browser uses the existing public Platform API and authenticated session. It must not call Syntology storage, Jena, graph databases, internal services, or GraphLab internals directly.

### Important semantic distinctions

- A **controlled vocabulary** is an editorially governed set of terms. It is not automatically a taxonomy or ontology.
- A **metadata application profile** describes how metadata terms are used in a specific record context. It is not the same thing as metadata describing the ontology release itself.
- A **taxonomy** expresses hierarchical relations such as broader/narrower or subclass, with an explicit relation meaning. A parent-child edge must not be assumed to mean `is-a` without validation.
- A **thesaurus** adds associative relations, scope notes, lexical variants and mappings. Relatedness is not equivalence.
- An **ontology** defines classes, properties, axioms and constraints. It can reuse concepts from the vocabulary, taxonomy and thesaurus but does not erase their source identity or governance.
- A **knowledge graph** contains individuals, assertions and evidence. It is not the ontology schema graph.

## 3. Information architecture

Keep the feature inside `apps/web` and the existing shared shell. Add an Ontology workspace with a persistent project header and stage navigation.

Suggested layout:

```text
Ontology Workbench
  Project: Insurance Claims Ontology     Draft 0.4.0     Validation: Needs review

  Overview | Vocabulary | Metadata | Taxonomy | Thesaurus | Ontology | Graph | Releases

  Stage navigation             Main editor                  Inspector
  - Scope & governance          Structured forms/tables      Selected term
  - 1 Vocabulary                Tree / relation editor       Definition
  - 2 Metadata profile          Validation checklist         Sources
  - 3 Taxonomy                  Diff / import preview         Provenance
  - 4 Thesaurus                 Query / graph view            Usage
  - 5 Ontology
  - 6 Knowledge graph
```

The project overview records pipeline name, domain, purpose, audience, steward, authority, scope, source inventory and licensing/rights status. Show the effective ontology ID, namespace, draft/release identity and digest wherever a user is editing or reviewing a versioned artifact.

Each stage should have:
- a concise purpose and prerequisites;
- structured editing surfaces suited to the data (forms, tables, trees, relation matrices);
- a checklist with blocking errors and non-blocking warnings;
- artifact preview and provenance;
- stage status: not started, draft, needs review, valid, stale, blocked, or not applicable;
- links to dependent and upstream artifacts.

Do not use a graph canvas as the only editor. All essential operations must also be possible through accessible structured controls.

## 4. Stage contracts and UI capabilities

### 4.1 Controlled vocabulary

Manage concepts and terms separately.

A concept can have a stable identifier, preferred term, alternative labels, definitions, language, status, source, steward and editorial notes. Preserve the distinction between a concept and its lexical labels. Support provenance for candidate terms and record where a term came from.

Provide:
- candidate-term capture and review;
- preferred and alternative labels;
- definition and scope;
- language and editorial/style rules;
- source registry with publisher, URL/reference, document/revision, rights status and permitted use;
- duplicate and homonym warnings;
- approval status and change history.

### 4.2 Metadata application profile

Let users select metadata terms from governed vocabularies and define their use in a specific record type.

For each element support, where the platform contract allows:
- property/term identifier and label;
- definition and usage note;
- required / recommended / optional obligation;
- minimum and maximum occurrence;
- datatype, controlled value set or encoding rule;
- language and value constraints;
- source vocabulary/standard;
- crosswalk to fields in external systems.

Keep the application profile separate from the ontology's own descriptive record. A profile change should not silently alter ontology class/property definitions.

### 4.3 Taxonomy

Support multiple concept schemes per project. Provide a tree/table editor with explicit relation type and concept identity.

Capabilities:
- create and version schemes;
- place concepts in schemes;
- add broader/narrower relationships;
- reorder only where ordering is meaningful and explicitly represented;
- record exclusions and unplaced concepts;
- detect cycles, orphan concepts and multiple-parent cases according to scheme policy;
- validate the semantic meaning of hierarchy edges.

Do not collapse `skos:broader`, `rdfs:subClassOf` and organizational containment into one generic parent edge.

### 4.4 Thesaurus

Extend concepts without turning every association into hierarchy.

Capabilities:
- related concepts (`skos:related`);
- scope and editorial notes;
- preferred, alternative and hidden labels where supported;
- concept collections for display/grouping, not hierarchy;
- mappings to external schemes (`skos:exactMatch`, `closeMatch`, `broadMatch`, `narrowMatch`, `relatedMatch`) with source, evidence and review state;
- explicit distinction between synonymy, equivalence, broader/narrower and contextual relatedness.

Mappings are governed assertions. Matching strings alone must never create equivalence.

### 4.5 Ontology

Use structured tabs or sub-stages:

- **CBox / governance:** competency questions, namespaces, ontology record, imports, scope, owner and version metadata.
- **TBox / schema:** classes, object/data properties, labels, definitions, domain/range, subclass relations, disjointness and supported axioms.
- **ABox / test individuals:** representative test instances and assertions exercising the schema.
- **Check:** syntax, identifier, structural, SHACL and supported semantic validation, with actionable diagnostics.

Show reusable standards and imported vocabularies before encouraging users to define duplicates. Allow a concept to be promoted into a class only through an explicit reviewed operation that preserves the source concept identity and records the relationship.

Validation is performed by Syntology. The UI renders diagnostics and maps them to the affected term/property/path; it does not implement its own OWL/SHACL validator.

### 4.6 Knowledge graph

Provide two distinct graph modes:

1. **Schema graph** — classes, properties, subclass/domain/range and other ontology constructs.
2. **Instance/evidence graph** — concrete entities, assertions, relationships and source evidence.

The UI must label which graph is shown. Schema graph is an ontology authoring/inspection view; instance/evidence graph is a derived knowledge view and remains governed by GraphLab/platform graph contracts.

Capabilities:
- graph visualization with search, filters, bounded expansion and node/edge inspector;
- equivalent paginated tree/table/list alternatives;
- show edge direction, relation type, ontology/release context and validation status;
- open evidence and source passages for instance/evidence edges when available;
- run competency questions through supported query APIs and display query/result provenance;
- show RDF/Turtle or other supported serialization for the selected layer;
- export supported artifacts such as Turtle, N-Triples, JSON-LD or CSV only when the server advertises the capability.

Never imply that a drawn edge is evidence or that a schema relation is an observed instance relation.

## 5. Standards and serialization

Use established semantic standards through explicit, versioned mappings rather than inventing a parallel vocabulary:

| Workbench concept | Standards / representations to evaluate |
|---|---|
| Vocabulary and thesaurus | SKOS, SKOS-XL, RDF, Dublin Core Terms |
| Metadata profile | Dublin Core Terms and application-profile constraints; document crosswalks explicitly |
| Taxonomy | SKOS concept schemes and broader/narrower; OWL/RDFS subclass only when semantically justified |
| Ontology | RDF, RDFS, OWL 2 profile selected by Syntology, SHACL |
| Provenance | PROV-O and Synanton's canonical source/run provenance contracts |
| Graph exchange | Turtle, N-Triples, JSON-LD; CSV only as a documented lossy tabular export |

Do not assume every standard or serialization is supported by the current Syntology implementation. The API must advertise supported formats, profiles and validation capabilities. Unsupported constructs must be preserved, rejected or reported explicitly according to import policy; never silently drop them.

## 6. Project, artifact and release lifecycle

Use **one versioned Ontology Pipeline Project as the canonical packaged unit**. The six stages are parts of one coherent pipeline and must not be split into independently assembled or independently published pipeline products. A project is created, edited, validated, reviewed and released as a whole.

Internal artifacts retain their own stable identities, provenance, revision/version metadata and validation state. Those internal versions support traceability, dependency tracking, diffs and incremental validation; they do not create independent project lifecycles or permit a stage to be detached and published as a separate pipeline. A project release identifies the exact set of artifact revisions included in the package, plus the project-level manifest/digest and validation results.

The project may contain multiple concept schemes, metadata profiles, taxonomies, thesauri, ontology modules and graph contexts, but they remain governed within the same project package. A project-level change creates a new project revision/release; immutable published releases preserve the complete artifact set they contain.

Proposed logical records:
- PipelineProject: identity, name, domain, purpose, audience, steward, authority and scope.
- SourceReference: source identity/revision, publisher, location, rights/access assessment and provenance.
- Vocabulary/ConceptScheme/Concept/Label records.
- MetadataProfile and profile-element constraints.
- Taxonomy and thesaurus relationships/mappings.
- OntologyDefinition and mutable Draft.
- ValidationRun tied to an exact artifact digest.
- Immutable OntologyRelease and publication audit.
- KnowledgeGraphQuery and query result provenance.

Published ontology releases remain immutable. A change creates a new draft/release. Editing an upstream stage marks dependent artifacts/checks stale and shows the impact; it does not mutate prior releases or historical graph projections.

The guided pipeline may recommend the next stage, but users can work on independent artifacts when dependencies permit. A project can contain multiple schemes, profiles, ontology modules and graph contexts.

## 7. Governance and safety

Reuse the Syntology governance proposal:
- model-generated suggestions are proposals, never direct ontology mutations;
- every proposal carries source evidence, model/run provenance and base release;
- authorized humans edit and decide;
- edits create immutable proposal revisions;
- validation is deterministic and server-side;
- approval is bound to the exact proposal revision and base release;
- publication creates a new immutable release;
- downstream recalculation and graph projection are separate lifecycle steps.

No client-supplied tenant identity. No draft may be selected for processing where a published release is required. No silent change to an active/default ontology. Preserve audit and historical provenance.

## 8. Integration with existing Synanton projects

### `synanton/ui`

This is the product implementation home. Extend the existing Knowledge Discovery UI proposal and issues #33–35. Keep a single `apps/web` deployment and feature module; do not create a separate ontology-editor app.

### `synanton/platform` / Syntology

Syntology is a module/boundary inside the platform repository, not a separate repository in the current repository inventory. It owns the canonical semantic model, ontology registry, draft/release lifecycle, validation, governance, publication and public API contracts. Extend existing #895 (management API) and #896 (binding resolution); do not introduce a parallel ontology service.

The current [ontology governance proposal](https://github.com/synanton/platform/blob/main/docs/architecture/syntology/ontology-governance.md) already defines proposals, human review, deterministic validation and immutable publication. This work adds the authoring-stage artifact model and the UI-facing capabilities; it does not supersede that governance design.

### `synanton/graphlab`

GraphLab remains a standalone research PoC for canonical evidence graphs, ontology-neutral source assertions, independent ontology projections, retrieval and comparison. Its local ontology registry and Ontology Library UI are useful for experiments, but are not the production Syntology registry and must not become a second editor implementation.

The GraphLab multi-ontology work (#51–57) should continue to test independent projections and comparison. Do not add a runtime dependency on Synanton Platform to the standalone PoC. When integrated product APIs exist, the UI may consume platform graph/projection contracts separately.

### `synanton/ontony`

Ontony remains the semantic extraction and model-research project. It can eventually produce evidence-backed candidate terms, concepts, relations or ontology-change proposals through an explicit versioned proposal contract. It does not own ontology identity, editing, validation, approval or publication.

Given the current v0.4 semantic-audit findings, Ontony outputs must remain experimental candidates and must not be promoted automatically or treated as training gold.

## 9. Delivery sequence

1. **Reference interface analysis and design alignment:** analyze the [Ontology Pipeline Studio interface](https://jesstalisman-ia.github.io/ontology-pipeline/) against Synanton's product requirements; document reusable interaction patterns and differences, then agree artifact vocabulary, ownership, identifiers, stage dependencies and supported formats with Platform/Syntology.
2. **Ontology catalog and project shell:** extend existing UI #33; show projects, ontology IDs, namespaces, draft/release status and capability support.
3. **Structured editor foundation:** extend #34 with metadata and vocabulary editing, validation feedback, draft concurrency and immutable publication.
4. **Taxonomy and thesaurus:** add concept-scheme hierarchy and associative/mapping relations with semantic distinction and diagnostics.
5. **Ontology CBox/TBox/ABox:** add staged schema authoring, test individuals, SHACL validation and release diff.
6. **Graph views:** schema graph first; instance/evidence graph through the existing platform graph APIs. Keep GraphLab-specific comparison as a separate research view.
7. **Workflow binding:** extend #35 and platform #896 to select and pin exact published releases.
8. **Candidate review integration:** only after a stable Ontony-to-Syntology proposal contract and independently evaluated candidate quality exist.

Each stage must be backed by API contract tests, accessible structured alternatives, authorization tests, version/provenance tests and real platform integration before being described as implemented.

## 10. Acceptance criteria

- One ontology workbench exists inside the current Synanton web application.
- Users can navigate the six stages and inspect the artifacts produced by each.
- Vocabulary, metadata profile, taxonomy, thesaurus and ontology are distinct but linked models.
- Hierarchical, associative, mapping and instance relations remain semantically distinct.
- Users can edit through structured controls without relying on graph manipulation.
- Schema graph and instance/evidence graph are visibly different modes.
- All edits target drafts; published releases are immutable.
- Syntology performs validation and returns stable diagnostics.
- Every release and processing run records exact ontology ID, release ID and digest.
- Changes to upstream artifacts make dependent results visibly stale without changing historical records.
- Imports/exports preserve identifiers and report unsupported constructs.
- All data access is tenant-authorized through the public Platform API.
- Ontony suggestions remain reviewable candidates; GraphLab remains a separate research PoC.
- Existing search, ingestion, entity, graph and evidence journeys remain functional.

## 11. Open decisions

1. Which SKOS/SKOS-XL, RDF, OWL and SHACL profiles are supported by the current Syntology compiler and runtime?
2. Which internal artifact types need independent revision numbers and digests while remaining members of the single versioned project package?
3. What is the project-release manifest format, and how does it pin the exact internal artifact revisions, validation results and provenance included in each immutable release?
4. Which metadata-profile constraints can be represented and validated by the existing schema compiler?
5. Which constructs survive import/export round trips without loss?
6. What is the canonical identity and mapping contract for promoting a SKOS concept into an OWL class?
7. Which graph/query capabilities are available through the public Platform API?
8. What is the supported relationship between pipeline project versions and multiple ontology bindings?
9. Which source-rights states permit storage, indexing, display, teacher processing and export?

Resolve these with Platform/Syntology owners before implementation. This proposal is a product/UX target, not a claim that all six stages or formats are already implemented.
