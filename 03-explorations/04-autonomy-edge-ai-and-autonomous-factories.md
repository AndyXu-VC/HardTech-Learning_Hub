# Autonomy: Edge AI and Autonomous Factories

**Exploratory briefing paper | December 18, 2026**  
**Status:** First-pass framework; company claims, field performance, and economics require independent verification.

## Executive summary

The 2026 autonomy boom has two distinct but connected fronts: autonomous systems in contested environments and autonomous factories in constrained industrial environments.

On the battlefield, cheap autonomous drones, unmanned surface vessels (USVs), and aircraft can be deployed in larger numbers, replaced more easily, and used for missions that are too dull, dangerous, or distributed for a human operator. This attritable model challenges the economics of “exquisite” platforms that cost billions and take decades to develop.

On the factory floor, robotics, computer vision, planning software, and automated CNC machining can reduce dependence on scarce skilled labor. A software-defined factory may quote, schedule, inspect, and produce parts with less manual intervention. The result can be a more credible U.S. reshoring model—but only if automation improves yield, utilization, quality, and throughput enough to offset capital, integration, and maintenance costs.

The common breakthrough is the physical-software loop. A system senses the world, makes a decision locally, and acts on it. The loop becomes valuable when it works in degraded communications, adapts to changing conditions, and produces data that improves future operations.

## 1. Attritable systems replace exquisite platforms

### The strategic economics

Traditional defense platforms can be highly capable, but they are expensive to procure, slow to replace, and difficult to scale. A large aircraft or ship may represent a major national investment. Losing it is both operationally and financially costly.

Attritable systems accept lower individual cost and survivability in exchange for:

- Faster production
- Easier replacement
- Larger numbers
- Distributed sensing and effects
- Lower cost of experimentation
- A smaller loss when a unit is destroyed

The model is not “cheap always wins.” A low-cost platform must still complete the mission, survive enough of the engagement, communicate with the wider force, and be available in sufficient numbers. A swarm of unreliable vehicles may be less valuable than a small number of highly capable ones.

### Unmanned aircraft

Autonomous aircraft can perform reconnaissance, surveillance, targeting, electronic warfare, logistics, or strike missions. The physical platform matters, but the autonomy stack determines whether the aircraft can navigate, recognize objects, coordinate with other assets, and respond to operator intent.

Shield AI is a representative full-stack example. Its public positioning combines autonomy software, simulation, aircraft, and an integrated mission system. The important diligence question is whether the company can demonstrate reliable autonomy across platforms and environments, not merely a successful laboratory demonstration.

Skydio is a prominent example of autonomous aerial robotics. Its products emphasize obstacle avoidance, automated flight, and data capture for public safety, infrastructure inspection, and national-security missions. The business model may combine hardware, software, support, and recurring workflow use.

### Unmanned surface vessels

Unmanned surface vessels (USVs) can extend maritime sensing, reconnaissance, patrol, logistics, or strike capability while keeping personnel away from high-risk environments. A USV must handle navigation, weather, collision avoidance, communications, and the reliability of a system operating for long periods at sea.

Saronic is an example of a company building autonomous surface vessels for defense. The investable question is not simply the number of hulls sold. It is whether the software, sensors, communications, maintenance, and field support create a repeatable fleet capability.

### Attritable does not mean disposable

The term “attritable” can be misleading. A system may be less costly than an exquisite platform but still require:

- Secure communications
- Navigation and sensing
- Mission software
- Production and supply-chain capacity
- Maintenance and spares
- Training and operator support
- Cybersecurity and configuration control

A low-cost system with an expensive support layer may not be economically attritable. The correct unit of analysis is the full mission cost, including acquisition, deployment, maintenance, and replacement.

## 2. Edge AI and GPS-denied environments

### Why edge inference matters

Many autonomous missions cannot rely on continuous cloud connectivity. Communications can be jammed, intercepted, delayed, or physically unavailable. A system that sends every sensor observation to a remote model may fail when the link disappears.

Edge AI puts inference or control logic directly on the vehicle or device. The system can:

- Detect and classify objects
- Navigate around obstacles
- Estimate position and orientation
- Decide whether to continue, hold, or return
- Execute a predefined mission behavior
- Compress and prioritize data for a limited uplink

The edge is not a replacement for cloud compute. It is a division of labor: edge systems handle latency-sensitive and survival-critical decisions; cloud or ground systems can support planning, training, fleet analytics, and large-model computation.

### GPS-denied environments

GPS denial is a major operational problem. A platform may lose satellite signals because of jamming, spoofing, terrain, building geometry, or deliberate electronic warfare. A resilient system may combine:

- Visual or thermal odometry
- Inertial measurement units
- Radar or lidar
- Maps and terrain models
- Radio or communications-based positioning
- Sensor fusion and error checking

The technical breakthrough is not a single sensor or model. It is a resilient architecture that can detect degraded information, estimate confidence, and switch behavior without requiring continuous human control.

### The reliability threshold

An AI model that performs well in a benchmark can still fail in the field. The operational test is:

- Does the model work across weather, lighting, terrain, and sensor drift?
- Can it detect when its confidence is low?
- Does it preserve a safe fallback mode?
- Can it be updated without destabilizing the system?
- Is the system auditable and recoverable after a failure?

The most important edge-AI question is therefore not “Can the model run locally?” It is “Can the system make a safe, useful decision under degraded conditions, and can operators understand when it cannot?”

## 3. Autonomous manufacturing

### The skilled-labor constraint

Precision manufacturing depends on skilled machinists, programmers, quality inspectors, and manufacturing engineers. A shortage of these workers can constrain throughput even when demand and machines are available.

Autonomous manufacturing attempts to reduce manual bottlenecks through:

- Automated quoting and manufacturability analysis
- Robotic part handling and setup
- Computer vision for inspection and process control
- Automated CNC programming and tool selection
- Scheduling and capacity optimization
- Predictive maintenance
- Closed-loop quality feedback

The goal is not necessarily a completely human-free factory. It is to reduce repetitive, error-prone work and let a smaller team supervise more machines and more process variation.

### Hadrian: factory autonomy

Hadrian publicizes an “Opus” operating system for factory automation, with manufacturing and inspection software, robotics, and automated production. Its model includes production on demand, manufacturing-as-a-service, and factories-as-a-service.

The company is useful as a case study, but its public claims require operating evidence:

- How much of the workflow is truly automated?
- What is the yield and first-pass quality across part types?
- How long does a new part take to quote, program, and produce?
- How much human intervention is required for setup, inspection, and recovery?
- Which processes are standardized, and which remain custom?

The moat would come from a repeatable data and process loop, not merely the existence of robots.

### Amca: software-enabled precision production

The starting thesis describes Amca as a software-enabled manufacturing company for bespoke defense and aerospace parts. Its public website presents an engineering system for improving how physical industries design and build products. The financing claim and detailed operating model remain unverified.

The diligence test is to determine whether Amca owns production assets, coordinates external capacity, acquires shops, or combines these models. The key evidence is:

- Repeat customer orders and qualification status
- Yield, on-time delivery, and lead-time performance
- Utilization and product mix
- Working capital and cash conversion
- The role of software in improving a measurable factory outcome

### “Lights-out” is a spectrum

A lights-out factory may imply unattended operation, but most real systems operate across a spectrum:

- **Automated:** a machine performs a repeatable task with human setup or oversight.
- **Autonomous:** the system can adapt within a bounded process and recover from defined exceptions.
- **Unattended:** the system runs without operators during a shift or scheduled period.
- **Lights-out:** the facility operates with minimal or no on-site staff for a defined process.

The labels are easy to overstate. A factory can be highly automated in one cell while still requiring substantial manual work for material movement, inspection, quality release, maintenance, or exception handling.

### Can reshoring become economically viable?

Automation can improve U.S. reshoring economics by:

- Reducing labor hours per unit
- Increasing utilization and throughput
- Improving yield and repeatability
- Shortening lead times
- Reducing the cost of high-mix production
- Improving traceability and quality

It does not eliminate the cost of land, equipment, materials, energy, skilled technicians, compliance, or working capital. A reshoring model is credible only when the cost per conforming part and the cash-conversion cycle compare favorably with qualified global capacity.

## 4. The shared autonomy flywheel

The battlefield and factory-floor cases share a useful structure:

1. A system senses a changing environment.
2. A local model or control system interprets the information.
3. The system acts within a bounded operating envelope.
4. The result is measured.
5. Data improves the model, process, or fleet.

The flywheel is powerful when:

- Data is difficult to reproduce
- The system operates in many environments
- Deployment creates better training or process data
- The software can be updated across a fleet or factory
- Reliability and safety improve as the system gains experience

The flywheel is weak if every deployment requires custom integration, the data cannot be reused, or the model is not validated against field outcomes.

## 5. Investment and operating questions

The autonomy thesis may support a higher valuation when it combines:

- A differentiated physical platform
- Proprietary edge models or control logic
- Field data and deployment experience
- Repeat customer or fleet revenue
- A software update and support layer
- Evidence of improving reliability and economics

The bear case is equally important:

- Hardware and software are not yet reliable enough for broad deployment.
- Every customer requires a custom integration.
- Field data cannot be reused across missions or product lines.
- Edge compute and sensors are commoditized.
- The company relies on a single contract or program.
- The factory's automation does not improve unit economics.
- Human intervention remains expensive and unpredictable.

The right model separates the physical asset, the autonomy software, the recurring workflow, and the customer relationship. A company should be valued for the evidence each layer provides—not for the word “autonomy.”

## 6. Follow-up questions

1. **What is the minimum reliable mission or factory task?** Which measurable task demonstrates that autonomy creates economic or operational value today?
2. **How does edge AI perform under communications and GPS denial?** What independent tests show degradation, fallback behavior, and recovery?
3. **Which autonomy company owns a reusable data flywheel?** What field data improves the next model or deployment, and how difficult is it for a competitor to reproduce?
4. **What is the full cost of an attritable fleet?** How do production, communications, maintenance, spares, operator support, and replacement change the cost per successful mission?
5. **Can autonomous manufacturing prove a lower cost per conforming part?** Which yield, utilization, lead-time, and labor metrics validate the lights-out factory claim?

## Selected references and caveats

- [Shield AI](https://shield.ai/): company positioning for autonomy, simulation, and autonomous aircraft.
- [Skydio](https://www.skydio.com/): company positioning for autonomous aerial robotics and national-security use cases.
- [Saronic](https://saronic.com/): company positioning for autonomous surface vessels.
- [Hadrian](https://hadrian.co/): company positioning for factory automation and manufacturing-as-a-service.
- [Amca](https://www.amca.com/): company description for an engineering and manufacturing system; detailed operating and financing claims remain unverified.
- [Defense Innovation Unit](https://www.diu.mil/): government commercial-engagement pathway; prototype awards do not guarantee repeat procurement.

These sources establish company and program positioning. They do not independently prove field reliability, security accreditation, production scale, customer repeat orders, or unit economics.
