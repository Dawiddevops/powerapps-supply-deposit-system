# System Architecture & Technical Design

This document presents a sanitized reference architecture for an operational record workflow built with Microsoft Power Platform. It focuses on reusable engineering decisions rather than organization-specific implementation details.

> **Scope:** This repository is a portfolio case study, not a production deployment record. The diagrams, examples, and patterns are illustrative; no company, tenant, operational dataset, or private application configuration is included.

## 1. High-level architecture

The design separates user interaction, persistent records, and workflow automation. Power Apps provides a focused interface; SharePoint stores structured records and reference data; Power Automate coordinates intake, validation, and exception handling.

```mermaid
flowchart LR
    P[External data source] --> D[Document intake]
    D --> W[Workflow validation]
    W --> R[(Structured record store)]
    A[Canvas application] -->|Filtered queries| R
    A -->|User actions| W
    W --> L[Audit and exception handling]
```

## 2. Design decisions

### Storage and data modeling

The reference design uses SharePoint lists for structured records and small reference sets. The choice illustrates a trade-off between leveraging an available Microsoft 365 data platform and using a more specialized relational service. The right storage layer depends on licensing, relationships, transaction requirements, security boundaries, and expected workload.

Keep the data model explicit:

- define a stable record reference and lifecycle state;
- represent dates, amounts, categories, and document references with appropriate types;
- index fields used by common server-side filters;
- keep reference data separate from transactional records where that improves stewardship.

See the [sanitized example schema](schema/sharepoint-lists-schema.json) for generic field patterns. It is not a tenant export.

### Delegation-first application queries

Power Apps should filter large data sources at the server. Prefer supported, delegable predicates on indexed fields; avoid loading a large source into a client collection before filtering. Keep local collections for small reference sets or deliberately bounded interaction state.

Schematic example (conceptual names, not an importable formula):

```powerfx
Filter(
    Records,
    State = SelectedState &&
    Sequence >= LowerBound &&
    Sequence <= UpperBound
)
```

Confirm delegation support against the selected connector and field types in the actual app. A formula that looks simple can still produce a delegation warning.

### Batch operations and reliability

Range-based changes benefit from a deliberate validation boundary:

1. Validate input and identify the intended record set.
2. Detect conflicts before writing.
3. Ask the user to confirm the proposed change.
4. Record an audit event and surface partial failures for review.

For retryable workflows, use an idempotency strategy so repeating a request does not unintentionally repeat its business effect. Where a multi-record operation cannot be atomic, document the recovery path instead of implying a database transaction.

## 3. Failure modes to design for

| Failure mode | Design consideration |
| --- | --- |
| Query is not delegable | Test against realistic data volume; use indexed, connector-supported filters and monitor delegation warnings |
| Duplicate submission | Make operations idempotent and clearly communicate completion state |
| Partial update | Track operation progress and define a compensating or manual recovery path |
| Concurrent edit | Detect stale records where supported and ask the user to refresh or resolve the conflict |
| Invalid source data | Validate at intake and route exceptions for human review |

These are engineering considerations, not claims about measured recovery times or rejection rates.

## 4. Security and governance

Apply least privilege to data sources and workflow connections. Separate routine user permissions from administrative ownership, avoid embedding secrets in app artifacts, and review access to audit records. Validate the actual connector, identity, and environment policies before deployment.

## 5. Public repository boundary

Only generalized design patterns and a reconstructed concept visual are published here. The repository excludes production screenshots, app exports, flow definitions, tenant details, company identifiers, personal data, and operational records. A real production review would require authorized access to the deployment, configuration, permissions, and test evidence.
