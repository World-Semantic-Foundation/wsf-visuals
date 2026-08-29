# WSF Relationship Model : 12 Relationship Kinds

> **The complete relationship model showing how WSF concepts connect via the 12 canonical relationship kinds.**
>
> Implements ADR-WSF-19 (Semantic Relationship Model).

```mermaid
graph LR
    %% Subjects
    Concept_A["Concept A"]:::node
    Entity_X["Entity X"]:::node
    Org["Organisation"]:::node
    Actor["Actor"]:::node
    Activity["Activity"]:::node
    Assertion["Assertion"]:::node
    Policy["Policy"]:::node
    Sys["System"]:::node
    Component["Component"]:::node
    
    %% Specialises / Generalises (taxonomic)
    Concept_A -->|specialises| Concept_Parent["Parent Concept"]:::node
    Concept_Parent -->|generalises| Concept_A
    
    %% Part of / Has part (mereological)
    Component -->|part_of| Sys
    Sys -->|has_part| Component
    
    %% Instantiation
    Entity_X -->|instantiates| Concept_A
    Concept_A -->|instance_of| Entity_X
    
    %% Relates (generic)
    Actor -->|relates| Org
    
    %% Depends on
    Activity -->|depends_on| Sys
    
    %% References
    Concept_A -->|references| Entity_X
    
    %% Asserts
    Actor -->|asserts| Assertion
    
    %% Evidenced by
    Assertion -->|evidenced_by| Activity
    
    %% Governed by
    Entity_X -->|governed_by| Policy
    
    classDef node fill:#1e3a8a,stroke:#1e40af,color:#fff,stroke-width:2px
```

## The 12 Relationship Kinds

Per ADR-WSF-19 §5, WSF defines 12 canonical relationship kinds:

### Taxonomic Relationships (inheritance chains)

1. **`specialises`** : A Concept is a specialisation of a parent Concept (e.g., Role specialises Entity). Inverse: `generalises`.
2. **`generalises`** : A Concept generalises a child Concept. Inverse: `specialises`.

### Mereological Relationships (composition)

3. **`part_of`** : An Entity is part of a larger whole (e.g., Component part_of System). Inverse: `has_part`.
4. **`has_part`** : A whole has a part. Inverse: `part_of`.

### Instantiation Relationships (concept-entity bridge)

5. **`instantiates`** : An Entity instantiates a Concept (e.g., Kwesi instantiates Actor). Inverse: `instance_of`.
6. **`instance_of`** : An Entity is an instance of a Concept. Inverse: `instantiates`.

### Dependency and Reference

7. **`depends_on`** : A Concept or Entity depends on another for existence or operation.
8. **`references`** : A Concept or Entity references another via an Identifier.

### Assertion and Evidence

9. **`asserts`** : An Actor asserts a Proposition about something.
10. **`evidenced_by`** : An Assertion is evidenced by an Evidence reference.

### Governance

11. **`governed_by`** : An Entity is governed by an Authority or Policy.

### Generic

12. **`relates`** : A generic typed relationship between Concepts or Entities (use when none of the above apply).

## Inverse Pairs

| Relationship | Inverse |
|---|---|
| specialises | generalises |
| part_of | has_part |
| instantiates | instance_of |

## Cross-References

- [ADR-WSF-19 : Semantic Relationship Model](../wsf-governance/ADR/ADR-WSF-19-Semantic-Relationship-Model.md)
- [wsf/relationships/](../wsf/) : Relationship definitions in TypeScript and JSON Schema
- [RelationshipKind enum](../wsf-software/src/types/index.ts) : Canonical type definition

## Relationship Cardinality

Per ADR-WSF-19 §6, relationships have explicit cardinality:

- **1:1** : One-to-one (e.g., Entity : Identity)
- **1:N** : One-to-many (e.g., System : Components)
- **N:1** : Many-to-one (e.g., Activities : Function)
- **N:M** : Many-to-many (e.g., Actors : Roles)

## Domain and Range Constraints

Each relationship kind has defined domain and range:

| Kind | Domain | Range |
|---|---|---|
| specialises | Concept | Concept |
| generalises | Concept | Concept |
| part_of | Entity | Entity |
| has_part | Entity | Entity |
| instantiates | Entity | Concept |
| instance_of | Entity | Concept |
| depends_on | Entity or Concept | Entity or Concept |
| references | Entity or Concept | Entity or Concept |
| asserts | Actor | Proposition or Assertion |
| evidenced_by | Assertion | Evidence |
| governed_by | Entity | Authority or Policy |
| relates | Entity or Concept | Entity or Concept |

## Accessibility

The diagram follows WCAG 2.1 AA contrast requirements. Background: white. Node color: `#1e3a8a` (contrast ratio 8.6:1). Edges: black, default width.

---

*The WSF relationship model. Status: Baseline.*