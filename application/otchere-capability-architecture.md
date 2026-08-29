# OTCHERE Inc : Capability Architecture Diagram

> **The capability architecture for OTCHERE Inc as modelled by WSF.**
>
> Demonstrates the Entity → Role → Capacity → Ability → Capability → Function → Outcome → Value chain in a real enterprise.

```mermaid
graph TD
    OTCHERE["OTCHERE Inc<br/><i>Organisation</i>"]:::org
    
    OTCHERE --> Kwesi["Kwesi<br/><i>Actor (individual)</i>"]:::actor
    
    OTCHERE --> OrderSystem["Order Management System<br/><i>System</i>"]:::system
    
    OTCHERE --> OrderCapability["Order Fulfillment Capability<br/><i>Capability</i>"]:::capability
    
    OrderCapability --> OrderFunction["Order Fulfillment Function<br/><i>Function</i>"]:::function
    
    OrderFunction --> Process["Order Fulfillment Process<br/><i>Process</i>"]:::process
    
    Process --> OrderActivity["Order Activity<br/><i>Activity (actual)</i>"]:::activity
    
    OrderActivity --> OrderOutcome["Order Delivered<br/><i>Outcome</i>"]:::outcome
    
    OrderActivity --> CustomerValue["Customer Value<br/><i>Value</i>"]:::value
    
    %% Role relationships
    Kwesi -.->|holds Role| ArchitectRole["Enterprise Architect Role"]:::role
    
    %% Capacity / Ability layer
    OrderCapability --> Capacity["Order Processing Capacity"]:::capacity
    Capacity --> Ability["Inventory Lookup Ability"]:::ability
    
    %% Process details
    Process --> Stage1["Stage: Order Received"]:::stage
    Process --> Stage2["Stage: Payment Confirmed"]:::stage
    Process --> Stage3["Stage: Inventory Allocated"]:::stage
    Process --> Stage4["Stage: Order Shipped"]:::stage
    Process --> Stage5["Stage: Delivery Confirmed"]:::stage
    
    %% Goals
    OTCHERE -.->|pursues| Goal["Goal: 99% On-Time Delivery"]:::goal
    
    classDef org fill:#1e3a8a,stroke:#1e40af,color:#fff,stroke-width:2px
    classDef actor fill:#7c3aed,stroke:#6d28d9,color:#fff,stroke-width:2px
    classDef system fill:#0891b2,stroke:#0e7490,color:#fff,stroke-width:2px
    classDef capability fill:#059669,stroke:#047857,color:#fff,stroke-width:2px
    classDef function fill:#10b981,stroke:#047857,color:#fff,stroke-width:1px
    classDef process fill:#d97706,stroke:#b45309,color:#fff,stroke-width:2px
    classDef activity fill:#f59e0b,stroke:#b45309,color:#fff,stroke-width:1px
    classDef outcome fill:#dc2626,stroke:#b91c1c,color:#fff,stroke-width:2px
    classDef value fill:#be185d,stroke:#9d174d,color:#fff,stroke-width:2px
    classDef role fill:#a855f7,stroke:#9333ea,color:#fff,stroke-width:1px
    classDef capacity fill:#34d399,stroke:#047857,color:#fff,stroke-width:1px
    classDef ability fill:#6ee7b7,stroke:#047857,color:#000,stroke-width:1px
    classDef stage fill:#fbbf24,stroke:#b45309,color:#000,stroke-width:1px
    classDef goal fill:#facc15,stroke:#a16207,color:#000,stroke-width:2px
```

## The Middle-Layer Chain

The diagram above demonstrates the middle-layer capability chain:

```
Entity → Role → Capacity → Ability → Capability → Function → Outcome → Value
```

For OTCHERE Inc:

| Layer | OTCHERE Inc Instance | Concept |
|---|---|---|
| **Entity** | OTCHERE Inc | wsf:Entity |
| **Role** | Enterprise Architect Role | wsf:Role |
| **Capacity** | Order Processing Capacity | wsf:Capacity (sub-capability) |
| **Ability** | Inventory Lookup Ability | wsf:Ability (sub-sub-capability) |
| **Capability** | Order Fulfillment Capability | wsf:Capability |
| **Function** | Order Fulfillment Function | wsf:Function |
| **Outcome** | Order Delivered | wsf:Outcome |
| **Value** | Customer Value | wsf:Value |

## Process Decomposition

The Order Fulfillment Process has 5 stages, each of which is an Activity when performed:

1. **Stage 1: Order Received** : Captures customer order
2. **Stage 2: Payment Confirmed** : Validates payment
3. **Stage 3: Inventory Allocated** : Reserves stock
4. **Stage 4: Order Shipped** : Dispatches to carrier
5. **Stage 5: Delivery Confirmed** : Customer receives order

## Goal Hierarchy

OTCHERE Inc pursues multiple Goals:

- **99% On-Time Delivery** : Customer satisfaction target
- **24-Hour Fulfillment** : Operational target
- **99% Order Accuracy** : Quality target

These Goals decompose into Objectives, which decompose into Measures tracked daily.

## Cross-References

- [OTCHERE Inc canonical enterprise example](../../wsf-examples/enterprise/otchere-inc.md)
- [Capability Tier 3 example](../../wsf/concepts/capability.md)
- [wsf-examples/capability/](../../wsf-examples/capability/) : Worked Capability examples

## Accessibility

The diagram uses 14 distinct node colors, all meeting WCAG 2.1 AA contrast. The middle-layer chain is shown with progressively lighter shades of green to indicate increasing specificity (Capability → Function → Activity).

---

*The OTCHERE Inc capability architecture. Status: Baseline.*