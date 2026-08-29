# WSF Lifecycle : Semantic Status Model

> **The 6-stage lifecycle for all WSF concepts, assertions, and namespaces.**
>
> Implements SEMANTIC-STATUS-MODEL (per ADR-WSF-22 §3 and CR-WSF-17 Rev.1 §17).

```mermaid
stateDiagram-v2
    [*] --> Candidate : New submission
    Candidate --> Investigating : Active research
    Investigating --> Proposed : Evidence sufficient
    Investigating --> Candidate : Insufficient evidence
    Proposed --> Normative : Adopted as standard
    Proposed --> Candidate : Reverted for more work
    Normative --> Deprecated : Superseded
    Deprecated --> Retired : Permanently removed
    Normative --> Retired : Direct retirement (rare)
    Retired --> [*]
    
    note right of Candidate : Initial state for new concepts
    note right of Investigating : Active research and evaluation
    note right of Proposed : Ready for adoption decision
    note right of Normative : Official WSF standard
    note left of Deprecated : Still readable, discouraged for new use
    note right of Retired : Permanently removed
```

## The 6 Stages

Per SEMANTIC-STATUS-MODEL:

| Stage | Description | Status Indicator |
|---|---|---|
| **Candidate** | Newly submitted, awaiting initial review | Yellow |
| **Investigating** | Active research and evaluation in progress | Orange |
| **Proposed** | Ready for adoption decision, evidence complete | Blue |
| **Normative** | Official WSF standard, recommended for use | Green |
| **Deprecated** | Still readable but discouraged for new use | Gray |
| **Retired** | Permanently removed, no longer accessible | Red |

## Transition Rules

Per SEMANTIC-STATUS-MODEL §4, transitions follow these rules:

1. **Candidate → Investigating** : When active research begins
2. **Investigating → Proposed** : When evidence is sufficient and review is complete
3. **Investigating → Candidate** : If evidence is insufficient, returning to initial state
4. **Proposed → Normative** : When adopted as an official standard (requires ADR approval)
5. **Proposed → Candidate** : If reverted for additional work
6. **Normative → Deprecated** : When superseded by a newer approach
7. **Deprecated → Retired** : When permanently removed from the catalog
8. **Normative → Retired** : Direct retirement (rare, exceptional cases only)

## Status Applicability

The lifecycle applies to all status-bearing entities in WSF:

- **Concepts** : All 38 WSF concepts (currently 12 Normative + 26 Baseline)
- **Assertions** : Lifecycle (submitted, under_review, accepted, rejected, retired, disputed)
- **Namespaces** : All registered namespaces
- **ADRs** : Lifecycle (Proposed → Accepted → Superseded)
- **CRs** : Lifecycle (Draft → Under Review → Approved → Implemented → Closed)

## Current Status Distribution

Per the live WSF GitHub state:

- **Tier 1 (12 concepts)** : All Normative
- **Tier 2 (9 concepts)** : All Baseline
- **Tier 3 (16 concepts)** : All Baseline
- **Tier 3 Example (1)** : Baseline
- **ADRs (27)** : 22+ Baseline (ADR-WSF-17 + 18-27)
- **CRs (1)** : CR-WSF-17 Rev. 1 Approved

## Cross-References

- [ADR-WSF-22 : Assertion and Provenance Model](../wsf-governance/ADR/ADR-WSF-22-Assertion-Provenance-Model.md)
- [SEMANTIC-STATUS-MODEL](../wsf-governance/GOVERNANCE/SEMANTIC-STATUS-MODEL.md)
- [CHANGE-CONTROL-LIFECYCLE](../wsf-governance/GOVERNANCE/CHANGE-CONTROL-LIFECYCLE.md)

## Accessibility

The diagram uses Mermaid `stateDiagram-v2` syntax with text notes. All status names are explicit, providing accessibility for screen readers and non-visual rendering.

---

*The WSF lifecycle. Status: Baseline.*