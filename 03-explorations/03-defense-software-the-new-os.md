# Defense Software: The New Operating System

**Exploratory briefing paper | December 18, 2026**  
**Status:** First-pass framework; platform claims should be tested against customer deployments, contracts, and operating evidence.

## Executive summary

Modern defense and aerospace systems are becoming software-defined. Sensors, vehicles, weapons, communications networks, and legacy platforms produce data and execute commands through increasingly connected software layers. The strategic question is no longer only which aircraft or drone has the best physical performance, but which system can fuse information, decide what to do, coordinate assets, and adapt faster than an adversary.

This shift makes software the central nervous system of a modern mission. Command-and-control platforms can connect fragmented inputs; simulation and digital twins can test concepts before expensive physical prototypes; and software-defined hardware can receive new behavior through updates rather than a complete redesign. The result is a new investment thesis: defense software is not merely an adjacent tool. It can become the integration layer, operating system, and data moat for a larger hardware and services ecosystem.

The procurement model has not caught up everywhere. Standalone defense software has historically struggled in the “valley of death”: promising pilots can fail to become funded programs, accredited systems, or repeat contracts. Programs such as DIU and Replicator aim to shorten that path, while software-defined hardware and integrated full-stack offerings can give the customer a complete mission outcome rather than an isolated application.

## 1. Battlefield operating systems and C2

### The integration problem

A modern battlefield or aerospace operation rarely has a single sensor or platform. It can include:

- Radar, optical, infrared, acoustic, and electronic-warfare sensors
- Manned aircraft, drones, ground vehicles, and maritime systems
- Legacy communications and command networks
- Human operators, intelligence products, and external data feeds
- Weapons, logistics, maintenance, and sustainment systems

These systems often have different formats, security boundaries, update cycles, and operating procedures. The problem is not just data volume. It is the inability to turn fragmented observations into a shared operational picture and a timely decision.

A battlefield operating system or command-and-control (C2) layer seeks to solve that problem. It creates a common data environment, connects sources, applies rules and models, presents options to operators, and helps coordinate action across assets.

### Anduril Lattice

Anduril's Lattice is presented as a software platform for connecting sensors, autonomous systems, and operators. The public model is an integrated mission system: software can fuse data, provide a common operating picture, and coordinate hardware across a network.

The strategic value is not simply “software for drones.” If Lattice becomes the integration layer used across multiple fielded systems, it can:

- Reduce the customer's need to build a custom interface for every sensor
- Improve the consistency of operator workflows
- Create a data and software feedback loop across deployments
- Increase switching costs when a customer builds processes around the platform
- Attach recurring software, support, and updates to physical systems

The claim must be tested against actual interoperability, security accreditation, field reliability, and customer adoption. A platform can be technically capable yet remain a custom integration project if its interfaces, deployment model, or authority structure do not scale.

### Palantir AIP and Gotham

Palantir's Gotham and Artificial Intelligence Platform (AIP) represent a different but related approach. Gotham is associated with data integration and operational decision support, while AIP is designed to run AI and large-language-model workflows over an organization's private data and operational environment.

For defense users, the important architecture is the ability to:

- Integrate and govern data across source systems
- Maintain a traceable operational ontology or data model
- Present information to analysts and operators
- Add AI-assisted suggestions while preserving human control
- Deploy within security and network constraints

The value proposition is not that an AI model alone understands the battlefield. It is that the platform can connect the data, permissions, workflows, and tools needed for a user to make and execute a decision. The central risk is that AI output can be plausible but wrong, stale, or misaligned with operational authority. A credible platform therefore needs data lineage, security controls, auditability, human review, and clear escalation rules.

### What makes a C2 system defensible?

The moat may come from:

- **Interoperability:** many interfaces and field-tested integrations
- **Operational data:** data that improves workflows and models over time
- **Workflow embedding:** operators and mission teams rely on the system daily
- **Security and accreditation:** the platform can operate within government constraints
- **Deployment experience:** the company understands field use, not only a laboratory demo
- **Hardware-software coupling:** a full-stack company can tune the system across sensors, compute, communications, and platforms

The strongest evidence is repeat use across customers and missions, not a polished demonstration.

## 2. Digital twins and simulation

### Why virtual testing matters

Hardware development is expensive because a physical prototype may require tooling, specialized materials, facilities, qualified components, and multiple test cycles. A failed design can be discovered only after metal is cut or a system is assembled.

Digital twins and simulation create a virtual representation of a system, process, or operating environment. The goal is to test:

- Geometry and manufacturability
- Aerodynamics, thermal behavior, structural loads, and failure modes
- Sensor and communications performance
- Mission scenarios and operator behavior
- Factory throughput, yield, and maintenance

The claim that virtual testing cuts R&D timelines from years to months is directionally plausible, but the duration depends on the program, the fidelity of the model, and the amount of physical validation still required. Simulation is valuable when it removes expensive iterations; it is misleading when it substitutes a low-fidelity model for real qualification evidence.

### A digital twin is not a 3D model

A useful twin should connect geometry and physics with live or historical data. It can be used for:

- Design exploration before a physical build
- Hardware-in-the-loop and software-in-the-loop testing
- Training and mission rehearsal
- Predictive maintenance and failure detection
- Factory scheduling and capacity planning

The moat comes from model fidelity, validated data, and the ability to update the twin as the physical system changes. A static visualization is not a digital twin in the operational sense.

### From virtual test to fielded system

The strongest workflow is a closed loop:

1. Build a virtual model from design and operating data.
2. Test configurations and scenarios faster than physical prototypes allow.
3. Use the best candidate to guide a limited physical build.
4. Compare measured results with the model.
5. Update the model and repeat.

This loop can shorten R&D, improve first-pass design quality, and reduce test cost. It can also create a long-term customer dependency because the digital model contains design history, operational data, simulation rules, and institutional knowledge.

## 3. Software-defined hardware

Software-defined hardware uses software, modular interfaces, and reconfigurable compute to change system behavior after deployment. It can be more important than a single model or algorithm because it changes the economics of adaptation.

Examples include:

- Updating mission logic or sensor processing
- Reconfiguring payloads or communications
- Adding new AI models or detection rules
- Applying a new navigation or control mode
- Using one common platform for multiple missions

Software-defined capability can shorten the cycle between a field observation and an update. It can also create a new risk: a software update can change safety, security, or mission behavior, so configuration control, testing, rollback, and authority are essential.

The investment case is strongest when software creates a recurring update, support, and improvement cycle around durable hardware. It is weakest when the hardware is commoditized and the software cannot demonstrate a measurable operational advantage.

## 4. The procurement shift: from valley of death to repeat programs

### Why standalone software struggled

Defense software has historically faced a “valley of death”: a promising prototype can win a demonstration but fail to reach production, accreditation, or a funded program of record.

The barriers include:

- Long appropriations and acquisition cycles
- Security and accreditation requirements
- Legacy architectures and limited interoperability
- Government ownership, data, and contracting constraints
- A buyer's need for an accountable prime contractor
- Procurement vehicles that favor established vendors
- Pilots without a funded path to scale

The result is a classic venture mismatch. A startup can demonstrate a product quickly, but the customer may need years to authorize, integrate, and purchase it. A pilot can look like traction while still producing no repeat revenue.

### DIU and faster commercial pathways

The Defense Innovation Unit (DIU) is designed to connect the Department of Defense with non-traditional and commercial technology. Its model is to identify commercial products, run prototypes, and help transition promising solutions into operational use.

DIU can reduce the first part of the valley—finding a customer and demonstrating value—but a successful prototype still needs:

- A program owner
- Funding and a procurement vehicle
- Security and operational approval
- An integration plan
- A path to scale and sustainment

The key diligence question is whether a DIU or other prototype award has an identifiable transition sponsor and budget. A demonstration is not the same as a program.

### Replicator and scalable fielding

Replicator is a U.S. Department of Defense initiative intended to field thousands of attritable autonomous systems at a rapid pace. It represents a procurement philosophy that favors speed, scale, and commercially available technology rather than a traditional, long-cycle acquisition.

The initiative's relevance to software is that large-scale autonomous systems require a software layer for:

- Fleet control and mission planning
- Data fusion and communications
- Autonomy and reconfiguration
- Rapid software updates
- Sustainment and fleet-wide observability

Replicator also illustrates a risk: an initiative can create demand for a category without guaranteeing a specific company a contract. The investable question is which vendor can pass security, production, and scale requirements and earn repeat orders.

### Why VCs now underwrite defense software alongside hardware

Venture investors may now fund defense software because several conditions have changed:

- **Customer urgency:** geopolitical competition and operational lessons increase demand for faster adoption.
- **Faster procurement pathways:** DIU and related programs can bring commercial products into prototypes more quickly.
- **Software-defined hardware:** the software can expand the value of a physical system over time.
- **Full-stack delivery:** integrated products reduce the customer's integration burden.
- **Recurring value:** support, updates, workflow integration, and mission data can create repeat revenue.
- **Strategic scarcity:** a platform that becomes the operating layer can have high switching costs.

The underwriting case remains conditional. Investors should separate:

- A pilot from a funded program
- Contract ceiling from obligated spending
- Revenue from backlog
- One-time integration from recurring software
- Demonstrated field performance from a marketing claim

## 5. The software moat and the bear case

Defense software can create a moat through integration, workflow, data, and customer trust. It can also become a services-heavy custom integration business with low repeatability.

The bear case includes:

- Government customers retain control over data and interfaces.
- Prime contractors capture the customer relationship and most of the margin.
- Security and accreditation slow release cycles.
- A model's outputs require extensive human validation.
- A single contract creates revenue concentration.
- The platform's technical advantage can be copied or replaced by a customer-owned tool.
- The company cannot fund the transition from prototype to production.

The practical test is whether the software becomes an operating dependency. Evidence includes daily usage, integration breadth, renewal behavior, user workflow adoption, software attach to fielded hardware, and a clear path to repeat procurement.

## 6. Follow-up questions

1. **Which C2 platform is actually becoming a system of record?** What evidence shows daily operational use, data ownership, and repeat expansion across missions?
2. **How much of Lattice or Palantir's defense value comes from software versus integration and services?** Can revenue and margin be separated by layer?
3. **What does a validated digital twin prove?** Which physical test results are used to calibrate the model, and how much R&D time or cost is demonstrably removed?
4. **Which DIU or Replicator prototype has a funded transition sponsor?** What contract, appropriations, and production milestone convert the pilot into repeat revenue?
5. **Where does AI improve a defense decision without creating unacceptable liability?** Which human-review, audit, security, and rollback controls are required before deployment?

## Selected references and caveats

- [Anduril — Lattice](https://www.anduril.com/lattice/): company framing for an integrated mission system; product claims require independent deployment evidence.
- [Palantir — Artificial Intelligence Platform](https://www.palantir.com/platforms/aip/): company description of private-network AI workflows.
- [Palantir — Gotham](https://www.palantir.com/platforms/gotham/): company description of data integration and operational decision support.
- [Defense Innovation Unit](https://www.diu.mil/): primary source for DIU's mission and commercial engagement model.
- [Department of Defense — Replicator](https://www.defense.gov/News/News-Stories/Article/Article/3518060/replicator-dod-unveils-new-initiative-to-field-thousands-of-autonomous-systems/): primary policy context for rapidly fielding attritable autonomous systems.
- [U.S. Department of Defense — National Defense Industrial Strategy](https://www.defense.gov/News/Releases/Release/Article/3659324/department-of-defense-releases-first-ever-national-defense-industrial-strategy/): primary policy context for industrial capacity and resilient supply chains.

These references describe official positioning or policy. They do not independently prove a platform's deployed performance, contract value, recurring revenue, or security accreditation.
