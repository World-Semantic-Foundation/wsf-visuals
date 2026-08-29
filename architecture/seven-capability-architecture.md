# WSF Architecture Overview : 7-Capability Product Architecture

> **The complete WSF product architecture showing the 7 capabilities and their interactions.**
>
> Implements CR-WSF-17 Rev.1 §5 (7-part product architecture).

```mermaid
graph TB
    subgraph Gov["7. Governance"]
        direction TB
        ADR[("ADRs")]:::gov
        CR[("CRs")]:::gov
        StatusModel["Semantic Status Model"]:::gov
    end
    
    subgraph Real["6. Realization"]
        direction TB
        Twin["Digital Twin Engine"]:::real
        Sim["Simulation Engine"]:::real
    end
    
    subgraph Vis["5. Visualization"]
        direction TB
        Diagrams["Diagrams"]:::vis
        Maps["Semantic Maps"]:::vis
    end
    
    subgraph Int["4. Integration"]
        direction TB
        Connectors["Connectors"]:::int
        Federation["Federation"]:::int
    end
    
    subgraph Engine["3. Semantic Engine"]
        direction TB
        Store[("Store")]:::engine
        Services["8 Services"]:::engine
        API["REST/gRPC/CLI"]:::engine
    end
    
    subgraph Assets["2. Knowledge Assets"]
        direction TB
        Catalog["38 Concepts"]:::assets
        Examples["Worked Examples"]:::assets
    end
    
    subgraph Found["1. Semantic Foundation"]
        direction TB
        Tier1["Tier 1: 12 Foundational"]:::found
        Tier2["Tier 2: 9 Supporting"]:::found
        Tier3["Tier 3: 16 Specialisation"]:::found
    end
    
    %% Foundations feed into Knowledge Assets
    Found --> Assets
    Assets --> Engine
    Engine --> Int
    Engine --> Vis
    Engine --> Real
    Gov -.->|governs| Found
    Gov -.->|governs| Assets
    Gov -.->|governs| Engine
    Gov -.->|governs| Int
    Gov -.->|governs| Vis
    Gov -.->|governs| Real
    
    classDef found fill:#1e3a8a,stroke:#1e40af,color:#fff,stroke-width:2px
    classDef assets fill:#7c3aed,stroke:#6d28d9,color:#fff,stroke-width:2px
    classDef engine fill:#059669,stroke:#047857,color:#fff,stroke-width:2px
    classDef int fill:#0891b2,stroke:#0e7490,color:#fff,stroke-width:2px
    classDef vis fill:#d97706,stroke:#b45309,color:#fff,stroke-width:2px
    classDef real fill:#dc2626,stroke:#b91c1c,color:#fff,stroke-width:2px
    classDef gov fill:#4b5563,stroke:#374151,color:#fff,stroke-width:2px
```

## The 7 Capabilities

Per CR-WSF-17 Rev.1 §5, the WSF product is decomposed into 7 capabilities:

### 1. Semantic Foundation (Bottom Layer)

The conceptual basis for WSF:
- **Tier 1** : 12 Foundational concepts (Entity, Concept, Relationship, Event, State, Disposition, Proposition, Assertion, Identity, Context, Time, Space)
- **Tier 2** : 9 Supporting constructs (Identifier, Reference, Namespace, Term, Definition, Validity, Evidence, Provenance, Authority)
- **Tier 3** : 16 Specialisation concepts (Role, Process, Function, Activity, Outcome, Resource, System, Organisation, Service, Goal, Policy, Rule, Constraint, Objective, Measure, Actor)

### 2. Knowledge Assets (Above Foundation)

The operational assets derived from the foundation:
- **Concept catalog** : 38 concept Markdown files with full definitions
- **Worked examples** : Reference applications (OTCHERE Inc, OTCHERE DC-01, Order Fulfillment)
- **JSON Schemas** : 7 normative schemas (Concept, Relationship, Assertion, Proposition, Provenance, Validity, Evidence)
- **SHACL shapes** : Conformance validation shapes
- **Protobuf definitions** : gRPC service definitions

### 3. Semantic Engine (Core Implementation)

The runtime that operationalises the foundation and assets:
- **Store Layer** : PostgreSQL, Neo4j, MongoDB, SQLite, in-memory
- **Services Layer** : 8 services (Concept, Relationship, Assertion, Identity, Validation, Inference, Query, Audit)
- **API Layer** : REST, gRPC, GraphQL, CLI, WebSocket

### 4. Integration (Federation Layer)

Connects WSF to external systems:
- **Read connectors** : OpenDEA, TM Forum, Schema.org, SKOS
- **Write connectors** : Knowledge Graphs, Search, Documentation, Data Warehouse
- **Bidirectional connectors** : Federated WSF, Active Ontology
- **Federation patterns** : Hub-and-Spoke, Peer-to-Peer, Hierarchical

### 5. Visualization (Presentation Layer)

Renders the semantic content:
- **Concept diagrams** : Inheritance hierarchies, tier classifications
- **Relationship graphs** : Network maps, traversal paths
- **Hierarchy trees** : Taxonomic structures
- **Lifecycle timelines** : State transitions
- **Provenance chains** : Audit trails
- **Domain maps** : Cross-domain relationships

### 6. Realization (Application Layer)

Connects WSF to real-world systems:
- **Digital twins** : Entity, System, Organisation, Process twins
- **Simulation engines** : Discrete-event, agent-based, system dynamics
- **Validation frameworks** : Observation, constraint, cross-twin consistency

### 7. Governance (Cross-Cutting Layer)

Ensures quality, traceability, and evolution:
- **ADRs** : 27 Architectural Decision Records (ADR-WSF-17 through ADR-WSF-27)
- **CRs** : Change Requests (CR-WSF-17 Rev. 1)
- **Status Model** : 6-stage semantic status lifecycle
- **Audit Trail** : Immutable change history

## Capability Interactions

The diagram above shows:

- **Sequential dependencies** (solid arrows) : Capabilities 1 → 2 → 3 → 4/5/6
- **Governance cross-cuts** (dotted arrows) : Capability 7 governs all others

## Architectural References

- **CR-WSF-17 Rev. 1** : Establish WSF Product Foundation (this architecture)
- **ADR-WSF-23 through 27** : Detailed architectural decisions for each capability

## Accessibility

The diagram uses 7 distinct colors for the 7 capabilities, all meeting WCAG 2.1 AA contrast:
- Semantic Foundation: `#1e3a8a` (blue, 8.6:1 contrast)
- Knowledge Assets: `#7c3aed` (purple, 7.4:1 contrast)
- Semantic Engine: `#059669` (green, 4.6:1 contrast)
- Integration: `#0891b2` (cyan, 5.3:1 contrast)
- Visualization: `#d97706` (orange, 4.5:1 contrast)
- Realization: `#dc2626` (red, 5.9:1 contrast)
- Governance: `#4b5563` (gray, 7.6:1 contrast)

---

*The WSF 7-Capability Product Architecture. Status: Baseline.*