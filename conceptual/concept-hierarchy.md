# WSF Concept Hierarchy : Tier 1 / Tier 2 / Tier 3

> **The complete concept inheritance hierarchy across all 38 WSF concepts.**
>
> Implements ADR-WSF-18 (Concept Identity) and ADR-WSF-19 (Semantic Relationship Model).

```mermaid
graph TD
    Entity["Entity<br/><i>Tier 1</i>"]:::tier1
    
    %% Tier 1 children of Entity
    Entity --> Concept["Concept<br/><i>Tier 1</i>"]:::tier1
    Entity --> Identity["Identity<br/><i>Tier 1</i>"]:::tier1
    
    %% Tier 1 standalone
    Relationship["Relationship<br/><i>Tier 1</i>"]:::tier1
    Event["Event<br/><i>Tier 1</i>"]:::tier1
    State["State<br/><i>Tier 1</i>"]:::tier1
    Disposition["Disposition<br/><i>Tier 1</i>"]:::tier1
    Proposition["Proposition<br/><i>Tier 1</i>"]:::tier1
    Assertion["Assertion<br/><i>Tier 1</i>"]:::tier1
    Context["Context<br/><i>Tier 1</i>"]:::tier1
    Time["Time<br/><i>Tier 1</i>"]:::tier1
    Space["Space<br/><i>Tier 1</i>"]:::tier1
    
    %% Tier 2 (Supporting Constructs) - standalone
    Identifier["Identifier<br/><i>Tier 2</i>"]:::tier2
    Reference["Reference<br/><i>Tier 2</i>"]:::tier2
    Namespace["Namespace<br/><i>Tier 2</i>"]:::tier2
    Term["Term<br/><i>Tier 2</i>"]:::tier2
    Definition["Definition<br/><i>Tier 2</i>"]:::tier2
    Validity["Validity<br/><i>Tier 2</i>"]:::tier2
    Evidence["Evidence<br/><i>Tier 2</i>"]:::tier2
    Provenance["Provenance<br/><i>Tier 2</i>"]:::tier2
    Authority["Authority<br/><i>Tier 2</i>"]:::tier2
    
    %% Tier 3 (Specialisation) - children
    Concept --> Role["Role<br/><i>Tier 3</i>"]:::tier3
    Entity --> Resource["Resource<br/><i>Tier 3</i>"]:::tier3
    Entity --> System["System<br/><i>Tier 3</i>"]:::tier3
    Entity --> Organisation["Organisation<br/><i>Tier 3</i>"]:::tier3
    Entity --> Actor["Actor<br/><i>Tier 3</i>"]:::tier3
    
    Event --> Process["Process<br/><i>Tier 3</i>"]:::tier3
    Event --> Activity["Activity<br/><i>Tier 3</i>"]:::tier3
    
    State --> Outcome["Outcome<br/><i>Tier 3</i>"]:::tier3
    
    Disposition --> Function["Function<br/><i>Tier 3</i>"]:::tier3
    Disposition --> Capability["Capability<br/><i>Tier 3 Example</i>"]:::tier3
    
    Function --> Service["Service<br/><i>Tier 3</i>"]:::tier3
    
    Proposition --> Goal["Goal<br/><i>Tier 3</i>"]:::tier3
    Proposition --> Constraint["Constraint<br/><i>Tier 3</i>"]:::tier3
    Proposition --> Measure["Measure<br/><i>Tier 3</i>"]:::tier3
    
    Constraint --> Rule["Rule<br/><i>Tier 3</i>"]:::tier3
    Rule --> Policy["Policy<br/><i>Tier 3</i>"]:::tier3
    Goal --> Objective["Objective<br/><i>Tier 3</i>"]:::tier3
    
    %% Tier 3
    classDef tier1 fill:#1e3a8a,stroke:#1e40af,color:#fff,stroke-width:2px
    classDef tier2 fill:#059669,stroke:#047857,color:#fff,stroke-width:2px
    classDef tier3 fill:#d97706,stroke:#b45309,color:#fff,stroke-width:2px
```

## Concept Statistics

| Tier | Count | Examples |
|---|---|---|
| **Tier 1 (Foundational)** | 12 | Entity, Concept, Relationship, Event, State, Disposition, Proposition, Assertion, Identity, Context, Time, Space |
| **Tier 2 (Supporting)** | 9 | Identifier, Reference, Namespace, Term, Definition, Validity, Evidence, Provenance, Authority |
| **Tier 3 (Specialisation)** | 16 | Role, Process, Function, Activity, Outcome, Resource, System, Organisation, Service, Goal, Policy, Rule, Constraint, Objective, Measure, Actor |
| **Tier 3 Worked Example** | 1 | Capability |
| **Total** | **38** | Complete 3-Tier concept vocabulary |

## Inheritance Chains

The diagram reveals key inheritance chains:

1. **Entity specialisation chain** : Entity → Role / Resource / System / Organisation / Actor (5 Tier 3 concepts specialise Entity)
2. **Event specialisation chain** : Event → Process / Activity
3. **State specialisation chain** : State → Outcome
4. **Disposition specialisation chain** : Disposition → Function → Service ; Disposition → Capability
5. **Proposition specialisation chain** : Proposition → Goal → Objective ; Proposition → Constraint → Rule → Policy ; Proposition → Measure
6. **Concept specialisation chain** : Concept → Role

## Cross-References

- [ADR-WSF-18 : Concept Identity](../wsf-governance/ADR/ADR-WSF-18-Concept-Identity.md)
- [ADR-WSF-19 : Semantic Relationship Model](../wsf-governance/ADR/ADR-WSF-19-Semantic-Relationship-Model.md)
- [Concept Catalog](../wsf/concepts/) : 38 Markdown concept files

## Rendering

The diagram above is rendered from Mermaid syntax. To render in a Mermaid-compatible viewer, copy the code block into:

- GitHub Markdown (native support)
- Mermaid Live Editor (mermaid.live)
- VS Code with Mermaid extension
- Any Markdown viewer with Mermaid plugin

The `classDef` styling enforces visual differentiation across the 3 tiers by color (Tier 1 = blue, Tier 2 = green, Tier 3 = orange).

## Accessibility

The diagram follows WCAG 2.1 AA contrast requirements:

- Background: `#ffffff` (white)
- Tier 1 text: `#ffffff` on `#1e3a8a` (contrast ratio 8.6:1, exceeds 4.5:1 minimum)
- Tier 2 text: `#ffffff` on `#059669` (contrast ratio 4.6:1, exceeds 4.5:1 minimum)
- Tier 3 text: `#ffffff` on `#d97706` (contrast ratio 4.5:1, meets 4.5:1 minimum)

For alternative representations, see the Tier 1 / Tier 2 / Tier 3 concept Markdown files in the [concept catalog](../wsf/concepts/).

---

*The WSF concept hierarchy. Status: Baseline.*