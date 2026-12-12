---
title: "Ontology Workbench Project Contract Alignment"
status: "proposed"
last_reviewed: "2026-12-12"
---

# Ontology Workbench Project Contract Alignment

**Status:** UI architecture alignment; no runtime behavior implemented by this document  
**Owner:** Synanton UI  
**Backend authority:** Syntology / Platform  
**Related:** [Workbench proposal](./ontology-pipeline-workbench-proposal.md), [UI #37](https://github.com/synanton/ui/issues/37), [Platform #1079](https://github.com/synanton/platform/issues/1079), [Platform project contract](https://github.com/synanton/platform/blob/main/docs/architecture/syntology/ontology-pipeline-project-contract.md), [Platform #895](https://github.com/synanton/platform/issues/895), [Platform #896](https://github.com/synanton/platform/issues/896)

## 1. Canonical project model

The workbench presents one **Ontology Pipeline Project** as the user-facing lifecycle and release unit. Its vocabulary, metadata profile, taxonomy, thesaurus, ontology modules and graph contexts are internal project artifacts. They may have stable identities and revisions for traceability, but users do not independently assemble or publish each stage as a separate pipeline product.

The UI must distinguish:
- project identity;
- current project revision (mutable work-in-progress is represented by a new revision, not an in-place mutation of a prior snapshot);
- immutable ProjectRelease and its manifest digest;
- internal artifact identity/revision/content digest;
- ontology module identity and its exact OntologyRelease;
- validation runs and their input revision/digest;
- active/default binding, which is a separate authorized pointer and never changes historical bindings.

The UI must not invent or allocate canonical IDs. It renders IDs and revisions returned by Platform.

## 2. Project manifest and release presentation

The Platform manifest is authoritative. UI may render a summary but must not construct a competing manifest or compute the authoritative digest.

Project overview should expose:
- project ID, revision, owner/scope and declared profile;
- all six stages, with applicability and rationale for not-applicable stages;
- member artifacts with exact revisions and digests;
- dependency relationships and which checks/results are current or stale;
- last validation run, validator/profile version and diagnostics;
- immutable release history with release ID and manifest digest;
- ontology modules contained in each release.

A release action is enabled only when the server reports that the exact project revision is release-eligible. Client-side checks are advisory UX only; Platform performs authorization, validation and the atomic release transaction.

## 3. Editing and stale-state behavior

- An edit submits the expected project revision and the intended artifact change through the Platform API.
- A concurrency conflict requires refresh/reconciliation; the UI must not silently overwrite another editor's changes.
- A successful edit returns a new project revision.
- The UI displays server-derived stale state for dependent stage checks and outputs, with the upstream change that caused invalidation.
- Historical validation results and project releases remain inspectable and immutable.
- Re-running a check creates a new result for the new revision; it does not overwrite the old result.
- Not-applicable is an explicit state with a required rationale, not a way to bypass a failed required check.

The dependency graph is a Platform contract. UI may visualize it but must not independently infer semantic dependencies or declare a result current.

## 4. Ontology selection and run binding

Projects may include multiple ontology modules. A project release alone therefore does not select the ontology for a processing workflow.

For project-aware bindings, the UI must select and display:
- exact ProjectRelease ID and manifest digest;
- exact ontology definition/module ID;
- exact OntologyRelease ID and digest contained in that project release;
- operation/profile compatibility as reported by Platform.

The UI submits the binding request; Platform verifies membership, authorization and compatibility. Each processing run must display both package and selected module release provenance. A module release outside the selected ProjectRelease is rejected. Legacy ontology-only workflows remain visible and unchanged until Platform explicitly migrates them; no implicit rebinding or default switch is allowed.

## 5. Standards and capability UX

The UI must query and display server-advertised capabilities for the selected project profile and operation. It must not infer support from a file extension or standards label.

Show supported artifact kinds, profiles/versions, input/output formats, import/export modes, validation capabilities, round-trip/lossiness guarantees and unsupported constructs. Unsupported or lossy imports require explicit diagnostics and user acknowledgement where the API permits; the client must never silently discard content.

Current repository evidence establishes the existing HCL → JSON IR → OWL Turtle + SHACL Turtle compiler path for its implemented subset. It does not establish full OWL 2, arbitrary RDF round-trip, SKOS/SKOS-XL, N-Triples, JSON-LD, CSV or metadata-profile validation. The UI must show these as unsupported/unavailable unless Platform advertises a concrete capability.

## 6. API and UI ownership

| Concern | Authority |
|---|---|
| Project/artifact identities and revisions | Platform / Syntology |
| Manifest and authoritative digest | Platform / Syntology |
| Validation, diagnostics and release eligibility | Platform / Syntology |
| ProjectRelease and OntologyRelease publication | Platform / Syntology |
| Tenant identity, authorization and audit | Platform security context |
| Workbench navigation, editors and visualization | UI |
| Browser-side dirty state and presentation-only drafts | UI, never canonical |
| Evidence extraction candidates | Ontony proposal interface; human-governed before canonical changes |
| Research graph registries/projections | GraphLab; not production Syntology authority |

## 7. Acceptance tests for the workbench

- Two editors changing the same project revision receive a conflict; no silent lost update.
- Editing a vocabulary artifact creates a new project revision and marks only dependent checks stale.
- A previous ProjectRelease and its digest remain unchanged after subsequent edits.
- A not-applicable stage requires and displays rationale.
- A release action cannot proceed on client-side assumptions; the server's validation result for the exact revision controls eligibility.
- A project with two ontology modules requires an explicit module selection for processing.
- A binding to a module release not contained in the selected ProjectRelease is rejected by Platform and surfaced clearly.
- Run details show both project release and ontology module release/digests.
- Unsupported import constructs are surfaced as errors/warnings; no silent dropping.
- Existing Supply Chain and IT Books bindings/defaults are preserved.

## 8. Delivery boundary

This document aligns the UI proposal with the Platform P0 contract. It does not claim that project manifests, project-aware bindings, dependency invalidation or capability discovery are implemented. UI delivery remains coordinated by #37 and depends on Platform #895/#896 contract implementation.
