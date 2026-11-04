# Operational Records Management | Power Platform Case Study

> **A spreadsheet-heavy process, redesigned around structured data, delegated queries, and reviewable workflows.**

A sanitized portfolio case study demonstrating how Power Apps, SharePoint, and Power Automate can work together to support an operational record lifecycle.

[![Architecture](https://img.shields.io/badge/Architecture-design%20document-blue)](ARCHITECTURE.md)
[![Schema](https://img.shields.io/badge/Schema-SharePoint%20JSON-green)](schema/sharepoint-lists-schema.json)

> **Portfolio scope:** This repository contains generalized design documentation, a generic example schema, and a reconstructed concept visual. It contains no production app, company or tenant configuration, personal data, or operational records.

## The 60-second reviewer path

1. Read [Solution at a glance](#solution-at-a-glance) to understand the business flow.
2. Open [ARCHITECTURE.md](ARCHITECTURE.md) for the decisions, constraints, and failure modes.
3. Inspect [`schema/sharepoint-lists-schema.json`](schema/sharepoint-lists-schema.json) for a generic data-model example.

This order is intentional: it shows the business problem first, then the reusable engineering decisions, then a generic schema example.

## What this project demonstrates

- Translating a spreadsheet-based operational process into a maintainable Power Platform design.
- Designing structured SharePoint fields and indexes for operational records.
- Keeping Power Apps queries delegable and limiting client-side collections to small reference data.
- Modeling batch operations, reconciliation, auditability, and failure handling.
- Documenting trade-offs clearly instead of hiding platform constraints.

## Problem → solution → intended result

| Challenge | Design response | Intended result |
| --- | --- | --- |
| A growing spreadsheet is difficult to query and maintain | Structured records with indexed fields and delegation-first app queries | Filtering is designed to run at the data source |
| Range updates are repetitive and error-prone | Pre-commit validation, collision checks, and audit events | Batch work becomes reviewable instead of cell-by-cell |
| External data needs manual comparison | Power Automate intake and validation flow | Exceptions become explicit work items for review |
| Operational knowledge is difficult to hand over | Architecture, schema, and design decisions are documented in a reusable package | A future maintainer can understand the approach more easily |

The table describes a generalized design approach. This public repository does not include runtime telemetry or a deployable environment, so it does not claim measured production outcomes.

## Business context

The generalized example tracks operational records through a lifecycle, while external data may support reconciliation.

The design addresses common spreadsheet-management challenges:

- slow searches and filtering as the ledger grows;
- concurrent editing and file-locking risk;
- unclear ownership and handover risk;
- manual reconciliation between external reports and internal records.

## Solution at a glance

```mermaid
flowchart LR
    P[External source data] --> L[Document intake]
    L --> F[Power Automate validation]
    F --> M[(Structured records)]
    A[Canvas app] -->|delegable queries| M
    A -->|review and submit| F
    F --> H[Audit and exception records]
```

The detailed architecture, decision records, failure modes, and security considerations are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Reconstructed interface preview

The repository does not include an app export or original screen definitions. The image below is a **reconstructed concept visual**, not an extracted screenshot or faithful representation of a deployed application. It illustrates generic search and validation patterns only and contains no production data or private application details.

<p align="center">
  <img src="docs/reconstructed-power-app-preview.svg" alt="Reconstructed privacy-safe concept visual of record search and batch validation" width="100%">
</p>

## Capability snapshot

| Area | Evidence in this repository |
| --- | --- |
| Power Apps | Delegable filter pattern, scoped working sets, batch-operation design |
| SharePoint | Structured schema patterns, indexing considerations, lifecycle modeling |
| Power Automate | Intake, validation, retry-safety, and exception-routing patterns |
| Solution architecture | ADRs covering storage choice, delegation limits, and resilience |
| Engineering communication | Mermaid diagrams, failure-mode matrix, contribution and scope guidance |

## Repository map

| Path | Purpose |
| --- | --- |
| [`README.md`](README.md) | Project positioning, scope, and evaluation guide |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Architecture overview, ADRs, resilience, and security design |
| [`schema/sharepoint-lists-schema.json`](schema/sharepoint-lists-schema.json) | Generic operational-record schema example |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Documentation and design-review contribution guidelines |

## Evidence and boundaries

The evidence available here is the relationship between the architecture documentation and the generic schema artifact: the architecture explains the design constraints, while the JSON illustrates typed fields and indexing choices.

The repository intentionally does **not** present fabricated screenshots, fake records, tenant URLs, or copied production exports. Where a Power Apps or flow example is illustrative, it is labelled as such.

## Data model

The JSON schema illustrates a generic operational-record entity. It includes:

- a stable record reference and sequence number;
- lifecycle state and category fields;
- typed category and value fields;
- date and document-reference fields.

The schema is a generic design example. It does not reflect internal column names or an export of any live environment.

## Design highlights

### Delegation-first querying

Large data sources require server-side filtering. The intended Power Apps pattern is to filter on indexed fields with delegable operators before loading a bounded working set into memory:

```powerfx
Filter(
    Records,
    State = SelectedState &&
    Sequence >= LowerBound &&
    Sequence <= UpperBound
)
```

This is schematic Power Fx using generic names; it is not an app formula copied from a tenant or a directly importable screen.

### Controlled batch operations

Range-based updates are designed around pre-commit validation, collision detection, and an audit record. This makes high-volume operations reviewable and safer than cell-by-cell spreadsheet edits.

### Explicit failure handling

The architecture documents idempotency, optimistic concurrency, compensating updates, and exception routing. These are design requirements for the private implementation, not claims that executable flows are present in this repository.

## How to review this repository

1. Start with the problem-to-solution table above.
2. Read [ARCHITECTURE.md](ARCHITECTURE.md) for the system boundary and trade-offs.
3. Inspect [`schema/sharepoint-lists-schema.json`](schema/sharepoint-lists-schema.json) to see how the conceptual model becomes concrete fields and indexes.
4. Compare the failure-mode matrix with the delegation and concurrency constraints.
5. Use [CONTRIBUTING.md](CONTRIBUTING.md) to review the repository's privacy and documentation standards.

## Current status and limitations

This is a portfolio-safe architecture package, not a runnable application. It does not contain:

- a `.msapp` or Power Platform solution export;
- Power Automate flow definitions;
- tenant connection details or credentials;
- a local application or automated integration test suite.

Those omissions are intentional: the repository demonstrates reusable design skills without disclosing company implementation details.
