# Hard Tech Market Maps

The figures and company descriptions below are a visual research framework, not independently verified market data. See the [source log](../02-sources/sources-log.md) for verification status.

## 2026 Hard Tech Market Map

```mermaid
flowchart TD
    MARKET["2026 Hard Tech Market Map<br/>$155B Boom"]

    subgraph AUT["Autonomy"]
        A1["Skydio"]
        A2["Shield AI"]
        A3["Saronic"]
        A4["Edge AI"]
    end

    subgraph DEF["Defense and Aerospace"]
        D1["Anduril"]
        D2["Castelion"]
        D3["Impulse Space"]
        D4["Amca"]
        D5["Hadrian"]
    end

    subgraph SW["Defense Software"]
        S1["Palantir"]
        S2["Lattice"]
        S3["C2 and Simulation"]
        S4["Digital Twins"]
    end

    subgraph NON["Non-Pure-Play Manufacturing"]
        N1["Software Enabled Factory"]
        N2["Full Stack Prime"]
        N3["Industrial Roll-Up"]
        N4["Hardware as a Service"]
    end

    subgraph VC["Leading VC Backers"]
        V1["Founders Fund"]
        V2["a16z American Dynamism"]
        V3["Lux Capital"]
    end

    MARKET --> AUT
    MARKET --> DEF
    MARKET --> SW
    MARKET --> NON

    V1 --> A2
    V1 --> D1
    V2 --> D2
    V2 --> D3
    V2 --> S1
    V3 --> A1
    V3 --> D4
    V3 --> N1

    A2 --> S2
    A2 --> N2
    D1 --> S2
    D4 --> N1
    D5 --> N1
    S1 --> S3
    S3 --> S4
    N1 --> D4
    N2 --> D1
    N3 --> D4
    N4 --> D5
```

## Defense and Aerospace Supply Chain Bottleneck

```mermaid
flowchart LR
    RAW["Raw Materials<br/>Alloys and Forgings"]
    T3["Tier-3<br/>Specialty Materials"]
    T2["Tier-2 / Tier-3<br/>Precision Parts and Bolts"]
    AMCA["Amca<br/>$960M Series C Bottleneck"]
    SUB["Sub-Systems<br/>Propulsion and Avionics"]
    NEO["Neo-Primes<br/>Anduril Castelion Impulse"]
    LEG["Legacy Primes<br/>Lockheed RTX Northrop"]
    SW["Software and Autonomy<br/>C2 Edge AI Digital Twins"]
    OUT["Faster Lead Times<br/>Qualified Capacity"]

    RAW --> T3
    T3 --> T2
    T2 --> AMCA
    AMCA --> SUB
    SUB --> NEO
    SUB --> LEG
    SW --> NEO
    SW --> LEG
    SW --> OUT
    NEO --> OUT
    LEG --> OUT

    classDef bottleneck fill:#ffcc66,color:#111827,stroke:#f59e0b,stroke-width:3px
    classDef software fill:#1f2937,color:#e5e7eb,stroke:#22d3ee,stroke-width:2px
    class AMCA bottleneck
    class SW software
```

## Reading the diagrams

- **Market map:** representative companies are grouped by research pillar and connected to plausible investor and model relationships.
- **Supply chain:** the highlighted Amca node represents the user-supplied $960M Series C hook, which remains unverified.
- **Software compression:** software and autonomy can shorten quoting, design, integration, and mission lead times, but they do not remove physical qualification or production constraints.
