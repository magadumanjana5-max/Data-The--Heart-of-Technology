# Data: The Heart of Technology

> **A practical interview pocket guide to 26 connected areas of technology.**
> Learn how data is created, moved, protected, stored, analyzed, and turned into useful outcomes.

The examples use **Amazon, YouTube, Google Maps, Netflix, and wearable technology** as familiar product contexts. They explain common design patterns; they are illustrative and do not claim to describe any company's private implementation.

## Contents

- [How to use this guide](#how-to-use-this-guide)
- [The data journey at a glance](#the-data-journey-at-a-glance)
- [Product examples](#product-examples)
- [26 interview topic guides](#26-interview-topic-guides)
  1. [Devices and edge hardware](#1-devices-and-edge-hardware)
  2. [Operating systems](#2-operating-systems)
  3. [Application ecosystem](#3-application-ecosystem)
  4. [Frontend engineering](#4-frontend-engineering)
  5. [Backend engineering](#5-backend-engineering)
  6. [Databases and storage](#6-databases-and-storage)
  7. [Infrastructure](#7-infrastructure)
  8. [Cloud computing](#8-cloud-computing)
  9. [AI and machine learning](#9-ai-and-machine-learning)
  10. [Quantum computing](#10-quantum-computing)
  11. [DevOps and platform engineering](#11-devops-and-platform-engineering)
  12. [Cybersecurity and privacy](#12-cybersecurity-and-privacy)
  13. [Networking and communication](#13-networking-and-communication)
  14. [Data engineering](#14-data-engineering)
  15. [Analytics and business intelligence](#15-analytics-and-business-intelligence)
  16. [Multimedia and digital content](#16-multimedia-and-digital-content)
  17. [Software testing and quality](#17-software-testing-and-quality)
  18. [Observability and monitoring](#18-observability-and-monitoring)
  19. [Distributed systems](#19-distributed-systems)
  20. [Software architecture](#20-software-architecture)
  21. [Automation and robotics](#21-automation-and-robotics)
  22. [Blockchain and Web3](#22-blockchain-and-web3)
  23. [Digital business and e-commerce](#23-digital-business-and-e-commerce)
  24. [Research and emerging technology](#24-research-and-emerging-technology)
  25. [Healthcare](#25-healthcare)
  26. [Banking and finance](#26-banking-and-finance)
- [Quick revision checklist](#quick-revision-checklist)
- [Further reading](#further-reading)

## How to use this guide

Each topic contains ten interview questions with short, direct answers. Use an answer as a starting point: explain the trade-off, give an example, and state how you would measure success. Product examples are deliberately revisited across the topics because real systems combine hardware, software, networks, data, and people.

## The data journey at a glance

Data creates value only when a full lifecycle works: capture, transfer, processing, storage, protection, analysis, and useful action. Failures or poor decisions at any stage can reduce quality, trust, and availability.

```mermaid
flowchart LR
    A[People, devices, content] --> B[Capture]
    B --> C[Transmit]
    C --> D[Validate and process]
    D --> E[Store]
    E --> F[Secure and govern]
    F --> G[Analyze or learn]
    G --> H[Product action]
    H --> I[Feedback and measurement]
    I --> B
```

### Conceptual product architecture

This simplified view shows how familiar applications can use the same broad building blocks. A wearable may send measurements through a phone gateway; a video, shopping, or maps app may receive different event types.

```mermaid
flowchart TB
    subgraph Sources
      U[Web and mobile apps]
      W[Wearable sensors]
      C[Video, maps, and commerce content]
    end
    U --> G[API gateway]
    W --> G
    C --> G
    G --> S[Application services]
    S --> Q[Event queue or stream]
    S --> DB[(Operational databases)]
    Q --> P[Validation and data pipelines]
    P --> L[(Analytics and media storage)]
    L --> M[Analytics and ML]
    M --> S
    S --> CDN[Cache and content delivery]
    CDN --> U
    S --> O[Logs, metrics, traces, and alerts]
    P --> O
```

### A small data-quality example

Validate incoming measurements before storing or analyzing them. Real systems also need authentication, schema/version management, consent checks, and appropriate handling of invalid records.

```python
def normalize_reading(reading):
    required = {"device_id", "timestamp", "heart_rate"}
    if not required.issubset(reading):
        raise ValueError("Reading is missing required fields")

    rate = reading["heart_rate"]
    if not isinstance(rate, (int, float)) or not 20 <= rate <= 250:
        raise ValueError("Heart rate is outside the accepted range")

    return {
        "device_id": str(reading["device_id"]),
        "timestamp": reading["timestamp"],
        "heart_rate": rate,
    }
```

## Product examples

| Product context | Example data | Example engineering concern |
|---|---|---|
| Amazon-style commerce | Catalog, searches, carts, orders, inventory | Correct prices, secure checkout, reliable stock updates |
| YouTube-style video | Video files, captions, views, playback events | Encoding, delivery latency, moderation, creator analytics |
| Google Maps-style navigation | Roads, locations, traffic, route requests | Freshness, location privacy, fast route recalculation |
| Netflix-style streaming | Titles, playback sessions, preferences | Smooth playback, content delivery, recommendations |
| Wearable technology | Sensor readings, device status, activity events | Battery, connectivity, consent, data quality, safety |

## 26 interview topic guides

### 1. Devices and edge hardware

1. **What is edge computing?** Processing data near the device or source, which can reduce latency and network use.
2. **Why do devices have different hardware constraints?** Battery, memory, CPU, sensors, cost, and environment vary; a wearable has far less power than a data-center server.
3. **What is a sensor?** A component that measures a physical condition, such as location, motion, temperature, or heart rate.
4. **How does a device turn a measurement into usable data?** It samples a signal, applies calibration or filtering, adds context such as time, then encodes it for transmission.
5. **What is firmware?** Low-level software that controls a device's hardware and often has strict memory, power, and update constraints.
6. **Why might a device process data locally?** To respond quickly, work offline, reduce transmission costs, or avoid sending unnecessary sensitive data.
7. **What is a device gateway?** A trusted intermediary that connects constrained devices to broader networks and may buffer, translate, or validate messages.
8. **How can device data be made more reliable?** Calibrate sensors, timestamp readings, detect gaps and outliers, and record device and firmware versions.
9. **What makes wearable data challenging?** Sensors can be noisy, devices may be worn inconsistently, and connectivity and battery life are limited.
10. **How would you update a fleet of devices safely?** Sign updates, stage gradual rollouts, verify compatibility, monitor failures, and provide a recovery path.

### 2. Operating systems

1. **What does an operating system do?** It manages hardware resources and provides services and abstractions for applications.
2. **What is the difference between a process and a thread?** A process has its own execution and memory context; threads share a process's resources while running independently.
3. **What is virtual memory?** An abstraction that gives processes address spaces and manages physical memory, isolation, and paging.
4. **Why do mobile operating systems restrict background work?** To protect battery life, performance, and user privacy.
5. **What is a system call?** A controlled interface through which a program requests an operating-system service, such as file or network access.
6. **How does the OS help isolate applications?** Through permissions, process boundaries, resource controls, and sandboxing.
7. **Why test across operating systems?** APIs, hardware behavior, permissions, rendering, and supported features can differ.
8. **What does an OS scheduler do?** It allocates CPU time to runnable tasks to balance responsiveness, fairness, and throughput.
9. **How do operating systems matter in streaming apps?** They supply media, networking, storage, and power-management APIs that affect playback behavior.
10. **What is a secure OS update practice?** Verify signed updates, communicate support periods, deploy gradually, and retain a way to recover.

### 3. Application ecosystem

1. **What is an application ecosystem?** The applications, services, platforms, APIs, devices, and users that work together to deliver capabilities.
2. **What distinguishes web, mobile, desktop, and embedded apps?** Their runtime, distribution, device access, connectivity assumptions, and interaction patterns.
3. **What is SaaS?** Software delivered as a service, usually operated centrally and accessed over a network.
4. **What is an API in an application ecosystem?** A defined interface that lets software components exchange requests and data.
5. **Why do applications integrate with third parties?** To reuse capabilities such as payments, maps, identity, or delivery rather than build every function themselves.
6. **What is an application lifecycle?** Design, development, release, operation, maintenance, and eventual retirement.
7. **How should an application handle an unavailable dependency?** Use bounded timeouts, retries where safe, graceful degradation, and clear user feedback.
8. **Why are app versions important?** Versioning helps teams manage compatibility, staged releases, migrations, and support.
9. **How do Amazon-style commerce and Netflix-style streaming differ operationally?** Commerce emphasizes transactional correctness; streaming emphasizes continuous media delivery and playback quality.
10. **What makes an ecosystem extensible?** Stable documented interfaces, compatibility guarantees, access controls, and clear ownership.

### 4. Frontend engineering

1. **What is frontend engineering?** Building the user-facing interface and client-side behavior of a digital product.
2. **What are HTML, CSS, and JavaScript used for?** HTML structures content, CSS styles it, and JavaScript adds behavior.
3. **What is a component?** A reusable UI unit that encapsulates a portion of presentation and behavior.
4. **Why is accessibility important?** It makes products usable by people with different abilities and often improves clarity for everyone.
5. **What is responsive design?** Adapting layout and interaction to different screen sizes and input methods.
6. **How can frontend performance be improved?** Reduce unnecessary work and payloads, optimize images, cache carefully, and measure real-user performance.
7. **What is client-side state?** Data currently needed by the interface, such as selected filters or an open menu.
8. **How should a frontend display loading and error states?** Make progress and recovery options clear, preserve user input where possible, and avoid misleading success.
9. **Why validate forms on both client and server?** Client checks improve usability; server checks are required for correctness and security.
10. **How might a maps UI handle changing data?** Render current route and traffic information clearly, indicate freshness, and update without disrupting navigation.

### 5. Backend engineering

1. **What does a backend do?** Implements application rules, data access, integrations, and APIs behind the user interface.
2. **What is a REST API?** A resource-oriented interface commonly using HTTP methods and status codes to communicate state and actions.
3. **What is input validation?** Checking that incoming values have expected types, formats, ranges, and business meaning before use.
4. **Why separate business logic from transport logic?** It makes core rules easier to test and reuse across APIs, jobs, or interfaces.
5. **What is idempotency?** Repeating an operation with the same input has the same intended effect; useful for safe payment or order retries.
6. **When should a service use a cache?** When repeated reads can be served faster and the system has a clear freshness and invalidation strategy.
7. **What is a background job?** Work performed asynchronously outside the immediate user request, such as video transcoding or report generation.
8. **How should APIs handle errors?** Return consistent status and error formats without exposing secrets or internal implementation details.
9. **What is horizontal scaling?** Adding service instances to handle more work, typically requiring shared or externalized state.
10. **How would you design a checkout endpoint?** Validate the request, authenticate and authorize, prevent duplicate processing, persist transactionally, and expose an auditable result.

### 6. Databases and storage

1. **How do relational and NoSQL databases differ?** Relational databases model structured relations and constraints; NoSQL is a broad family optimized for varied data and access patterns.
2. **What is a primary key?** A stable identifier for a row or record.
3. **What is an index?** An auxiliary structure that speeds selected queries at the cost of storage and write work.
4. **What does ACID mean?** Atomicity, consistency, isolation, and durability—properties associated with reliable transactions.
5. **What is a database transaction?** A group of operations treated as one logical unit, such as reserving inventory and creating an order.
6. **When might Redis be useful?** For low-latency, often temporary data such as cache entries, counters, or short-lived coordination.
7. **What is a data lake versus a data warehouse?** A lake stores diverse data for flexible processing; a warehouse organizes data for governed analysis and reporting.
8. **What is replication?** Keeping copies of data on multiple nodes for availability, read capacity, or disaster recovery.
9. **How do you choose a data store?** Start with access patterns, consistency needs, scale, operational skills, retention, and cost.
10. **What should a video or commerce system store differently?** Large media objects suit object storage; orders and inventory often need transactional records with strong integrity.

```sql
-- Example: aggregate daily playback events by title
SELECT title_id, CAST(played_at AS DATE) AS play_date, COUNT(*) AS plays
FROM playback_events
WHERE played_at >= :start_time AND played_at < :end_time
GROUP BY title_id, CAST(played_at AS DATE);
```

### 7. Infrastructure

1. **What is infrastructure?** The compute, network, storage, facilities, and foundational services that applications rely on.
2. **What is virtualization?** Abstracting physical resources so multiple isolated virtual machines can share a host.
3. **How are containers different from virtual machines?** Containers share the host kernel and package an application environment; VMs virtualize a full guest operating system.
4. **What is a load balancer?** A component that distributes requests across eligible service instances.
5. **What is capacity planning?** Estimating future resource needs from demand, growth, redundancy, and performance targets.
6. **Why use redundancy?** To continue operating through some component failures, provided failover is tested and dependencies are also resilient.
7. **What is a data center?** A facility housing compute, storage, network equipment, power, and cooling.
8. **What is a content delivery network (CDN)?** A distributed set of edge locations that serves content closer to users.
9. **How can infrastructure affect wearable services?** Backend availability and regional network paths determine whether device data can sync and be processed.
10. **What infrastructure metrics matter?** Resource saturation, request latency, error rates, capacity headroom, and recovery time.

### 8. Cloud computing

1. **What is cloud computing?** On-demand access to shared computing resources through a provider, often with elastic capacity and usage-based pricing.
2. **What are IaaS, PaaS, and SaaS?** Infrastructure, platform, and software services with progressively more provider-managed layers.
3. **What is a managed database?** A database service where the provider handles some operational tasks such as backups, patching, or failover.
4. **What is serverless computing?** A model where the provider manages server capacity and execution infrastructure; it does not mean servers do not exist.
5. **What is a hybrid cloud?** An architecture spanning private infrastructure and public cloud services.
6. **How can cloud cost be controlled?** Tag resources, measure usage, right-size capacity, set budgets, and review data transfer and storage retention.
7. **What is a cloud region?** A geographic area containing cloud infrastructure; regions often include multiple availability zones.
8. **What is the shared-responsibility model?** Security duties are divided between the cloud provider and customer, with the exact split depending on the service.
9. **Why avoid hard dependency on one provider's service?** Portability and bargaining options may improve, but abstraction can add cost and complexity; choose deliberately.
10. **How might streaming use cloud capabilities?** For elastic application compute, managed storage, analytics pipelines, and integration with content delivery networks.

### 9. AI and machine learning

1. **What is machine learning?** Methods that fit patterns from data to make predictions or decisions rather than encoding every rule manually.
2. **What is supervised learning?** Learning from examples paired with target labels, such as classifying content using reviewed examples.
3. **What is a recommendation system?** A system that ranks or suggests items based on signals such as context, preferences, and item attributes.
4. **What is overfitting?** A model learns training-specific patterns that do not generalize well to new data.
5. **What is feature engineering?** Transforming raw inputs into useful model variables while preserving appropriate meaning and timing.
6. **What is model drift?** A change in data or relationships that makes a model's performance degrade over time.
7. **How should recommendations be evaluated?** Combine offline metrics with online experiments and guardrails for relevance, diversity, latency, and user outcomes.
8. **What are generative AI risks?** Outputs can be inaccurate, biased, privacy-invasive, or unsafe; use evaluations, safeguards, and human oversight appropriate to the task.
9. **How could maps use prediction?** Estimate travel times from historical and current signals, while monitoring freshness and uncertainty.
10. **What makes wearable ML sensitive?** Health-adjacent inferences can affect people; use consent, data minimization, validation, transparency, and careful claims.

### 10. Quantum computing

1. **What is a qubit?** A quantum information unit whose state can exhibit superposition and entanglement.
2. **How is a qubit different from a classical bit?** A classical bit is 0 or 1; a qubit is described by a quantum state and measurement yields a classical outcome.
3. **What is superposition?** A quantum state can combine basis states until measurement; it is not simply a classical bit holding many readable values.
4. **What is entanglement?** A joint quantum relationship that cannot be described as independent states of the parts.
5. **What is a quantum gate?** An operation that transforms one or more qubits.
6. **Why is quantum error correction difficult?** Quantum states are fragile, and errors must be detected and corrected without directly copying unknown states.
7. **What is a quantum algorithm?** A procedure using quantum operations and measurement to solve a problem or provide a potential advantage.
8. **What is quantum simulation?** Using a controllable quantum system to model aspects of another quantum system.
9. **Will quantum computers replace classical computers?** No; near-term systems are specialized research tools, and classical computing remains essential.
10. **What is a practical interview answer about quantum ML?** It is an active research area; claims of advantage need rigorous comparisons, realistic hardware, and reproducible evidence.

### 11. DevOps and platform engineering

1. **What is DevOps?** A set of practices and cultural principles that improve collaboration and delivery between development and operations.
2. **What is CI/CD?** Continuous integration validates changes frequently; continuous delivery or deployment automates preparing or releasing them.
3. **What is infrastructure as code?** Defining and reviewing infrastructure through version-controlled machine-readable configuration.
4. **Why use containers?** They package applications and dependencies consistently across compatible environments.
5. **What does Kubernetes do?** Orchestrates containerized workloads, including scheduling, service discovery, and desired-state management.
6. **What is a deployment rollback?** Returning to a known prior version when a release causes unacceptable problems.
7. **What is a platform team?** A team that provides reusable tools and paved paths so product teams can deliver safely and efficiently.
8. **Why use feature flags?** To separate deployment from exposure and enable controlled rollout or rapid disablement.
9. **What is a software supply chain?** The code, dependencies, build tools, artifacts, and processes used to produce software.
10. **How would you release a recommendation change safely?** Test offline, stage deployment, run a controlled experiment, monitor guardrails, and retain a rollback option.

### 12. Cybersecurity and privacy

1. **What is the CIA triad?** Confidentiality, integrity, and availability—three core security objectives.
2. **What is authentication versus authorization?** Authentication establishes who or what is making a request; authorization determines what it may do.
3. **What is encryption at rest and in transit?** Protection for stored data and data moving across a communication channel, respectively.
4. **What is least privilege?** Giving each identity only the permissions needed for its task.
5. **What is multi-factor authentication?** Requiring independent types of evidence to verify an identity.
6. **How does privacy differ from security?** Security protects systems and data; privacy concerns appropriate collection, use, sharing, and retention of personal information.
7. **What is data minimization?** Collecting and retaining only what is needed for a defined purpose.
8. **What should happen after a suspected data breach?** Follow the incident plan: contain, preserve evidence, assess impact, notify appropriate stakeholders, remediate, and learn.
9. **How can location data be protected?** Limit collection and retention, restrict access, communicate purpose, and aggregate or coarsen data when suitable.
10. **What is threat modeling?** Identifying assets, trust boundaries, likely threats, and mitigations during design rather than only after release.

### 13. Networking and communication

1. **What is DNS?** The naming system that maps domain names to network records such as IP addresses.
2. **What is the difference between TCP and UDP?** TCP provides ordered reliable delivery; UDP is connectionless and leaves reliability and ordering to the application when needed.
3. **What is HTTP?** An application protocol for exchanging requests and responses, commonly used by web APIs.
4. **What is TLS?** A protocol that provides authenticated, encrypted communication over a network.
5. **What is latency?** The time taken for data or a request to travel between endpoints and be processed.
6. **What is bandwidth?** The capacity of a link to carry data over time.
7. **Why use a message queue?** To decouple producers and consumers, buffer bursts, and support asynchronous processing.
8. **What causes a network timeout?** A response did not arrive within a chosen time limit; causes can include congestion, failures, or slow processing.
9. **How does a CDN improve video delivery?** It can serve cached content from a location closer to the viewer.
10. **What connectivity issues affect wearables?** Intermittent Bluetooth, Wi-Fi, or mobile connections require buffering, retry policies, timestamps, and duplicate handling.

### 14. Data engineering

1. **What is data engineering?** Designing and operating systems that reliably collect, transform, store, and serve data.
2. **What is ETL versus ELT?** ETL transforms before loading to a target; ELT loads first and transforms within the destination environment.
3. **What is a data pipeline?** A sequence of steps that moves and transforms data from source to useful destination.
4. **What is batch processing?** Processing a bounded group of records on a schedule or trigger.
5. **What is stream processing?** Processing events continuously or with low delay as they arrive.
6. **Why validate schemas?** To detect missing, malformed, or incompatible fields before they silently corrupt downstream results.
7. **What is data lineage?** A record of where data came from and how it was transformed or used.
8. **How do pipelines handle duplicates?** Use stable event identifiers, idempotent writes, and deduplication rules appropriate to the business meaning.
9. **What does data quality include?** Accuracy, completeness, consistency, timeliness, validity, and fitness for the intended use.
10. **How might a video platform use a pipeline?** Collect playback events, validate and aggregate them, then provide metrics and features for product analysis.

```python
def process_event(event, seen_ids, output):
    event_id = event.get("event_id")
    if not event_id:
        raise ValueError("event_id is required")
    if event_id in seen_ids:
        return  # Idempotent handling for a previously processed event

    if event.get("event_type") not in {"play", "pause", "complete"}:
        raise ValueError("Unsupported event type")

    output.write(event)
    seen_ids.add(event_id)
```

### 15. Analytics and business intelligence

1. **What is business intelligence (BI)?** The practice and tooling used to turn business data into reports, dashboards, and decisions.
2. **What is a KPI?** A key performance indicator tied to an important outcome or objective.
3. **How does a metric differ from a dimension?** A metric is a measured value; a dimension is a way to group or filter it, such as region or device type.
4. **What is a dashboard?** A visual summary of selected measures, trends, and status for a particular audience or decision.
5. **Why define metrics carefully?** Ambiguous definitions produce conflicting reports and poor decisions.
6. **What is a cohort?** A group sharing a defined characteristic or starting event, analyzed over time.
7. **What is an A/B test?** A controlled experiment comparing variants under a defined assignment and measurement plan.
8. **Why is correlation not causation?** Two variables can move together due to confounding, coincidence, or reverse influence.
9. **What metrics could evaluate streaming quality?** Startup delay, rebuffering, playback errors, completion, and user-reported experience.
10. **How do you prevent a dashboard from misleading?** Show definitions, units, time ranges, data freshness, and meaningful comparison baselines.

### 16. Multimedia and digital content

1. **What is a codec?** A method for encoding and decoding audio or video.
2. **What is transcoding?** Converting media into another format, resolution, bitrate, or codec.
3. **What is adaptive bitrate streaming?** Selecting among media quality levels as bandwidth and device conditions change.
4. **Why use a CDN for media?** To reduce delivery distance and origin load by caching content near viewers.
5. **What is metadata?** Descriptive data such as title, duration, language, rights, or creation time that helps manage and find content.
6. **What is a digital asset workflow?** Ingest, validate, process, catalog, protect, distribute, and eventually retire content.
7. **Why provide captions and transcripts?** They improve accessibility, searchability, and usability in noisy or muted environments.
8. **What is digital rights management (DRM)?** Technologies and policies that control access to protected digital content.
9. **How can image and video storage costs be managed?** Use appropriate encodings, caching, lifecycle tiers, and retention policies while maintaining required quality.
10. **What content signals might improve discovery?** Accurate metadata, user-selected preferences, contextual signals, and responsibly assessed engagement patterns.

### 17. Software testing and quality

1. **What is unit testing?** Testing a small unit of behavior in isolation.
2. **What is integration testing?** Verifying that components work together across an interface or dependency.
3. **What is end-to-end testing?** Exercising a user workflow across multiple system layers.
4. **What is regression testing?** Checking that existing behavior remains correct after changes.
5. **What is performance testing?** Measuring behavior under defined load, stress, or duration conditions.
6. **What is test coverage?** A measure of which code or behavior tests exercise; high coverage alone does not prove correctness.
7. **What is a test pyramid?** A strategy favoring many fast, focused tests and fewer broad, expensive tests.
8. **How should flaky tests be handled?** Find and fix nondeterminism, isolate external dependencies, and avoid treating repeated reruns as a real solution.
9. **What should be tested in a payment flow?** Correct totals, authorization, duplicate requests, failure handling, audit records, and safe recovery.
10. **How can wearable data quality be tested?** Test missing, delayed, duplicated, out-of-range, and version-changed measurements.

### 18. Observability and monitoring

1. **What is observability?** The ability to infer a system's internal state from its external outputs.
2. **What are logs, metrics, and traces?** Logs record events, metrics summarize measurements over time, and traces follow a request across components.
3. **What is an alert?** A notification triggered by a condition that needs investigation or action.
4. **What is an SLI?** A service-level indicator: a measured view of service behavior such as successful request rate.
5. **What is an SLO?** A target for an SLI over a defined period.
6. **What is an error budget?** The acceptable unreliability implied by an SLO, used to balance reliability work and change.
7. **Why use distributed tracing?** To find latency and failures across a request path spanning multiple services.
8. **What makes a useful alert?** It is actionable, timely, low-noise, and connected to a documented response.
9. **How should telemetry protect privacy?** Avoid unnecessary personal data, redact sensitive fields, restrict access, and set retention limits.
10. **What would you monitor for video playback?** Startup time, buffering, playback failures, delivery errors, and regional or device-specific patterns.

### 19. Distributed systems

1. **What is a distributed system?** Multiple networked computers coordinating to provide a service or process data.
2. **Why is distributed computing difficult?** Networks fail, messages are delayed or duplicated, clocks differ, and nodes can fail independently.
3. **What is eventual consistency?** Replicas may temporarily differ but are expected to converge if updates stop and communication recovers.
4. **What is the CAP theorem in practical terms?** During a network partition, a distributed data system must make trade-offs between serving every request and returning strongly consistent results.
5. **What is a message broker?** Infrastructure that routes or stores messages between producers and consumers.
6. **What is at-least-once delivery?** A message is retried until acknowledged, so consumers should tolerate duplicates.
7. **What is a circuit breaker?** A pattern that temporarily stops calls to a failing dependency to limit cascading failures.
8. **Why are distributed transactions challenging?** Independent services and stores cannot always commit atomically; workflows often use compensating actions.
9. **How can a system survive regional failure?** Replicate critical data and services, define failover behavior, and regularly test recovery objectives.
10. **Why might a maps application need distributed processing?** Many geographically distributed requests and rapidly changing signals require scalable services and careful freshness decisions.

### 20. Software architecture

1. **What is software architecture?** The important structures and decisions that shape a system's components, interactions, and evolution.
2. **What is a monolith?** An application deployed as one unit; it can be simple to operate initially but may need modular boundaries as it grows.
3. **What is a microservice?** A separately deployable service organized around a bounded capability, with network and operational costs to manage.
4. **What is domain-driven design?** An approach that aligns software models and boundaries with domain concepts and business language.
5. **What is a design pattern?** A reusable solution shape for a recurring design problem, not a rule to apply everywhere.
6. **How do you choose between synchronous and asynchronous communication?** Use synchronous calls for immediate results; use asynchronous messaging when decoupling, buffering, or deferred work is valuable.
7. **What is a bounded context?** A boundary within which a domain model and its terms have a consistent meaning.
8. **What is graceful degradation?** Preserving core functionality when optional or dependent capabilities are unavailable.
9. **How do you evaluate an architecture?** Check functional needs, quality attributes, constraints, trade-offs, failure modes, and operational ownership.
10. **What architectural trade-off appears in streaming?** Pre-positioning content can improve playback latency but increases storage and cache-management complexity.

### 21. Automation and robotics

1. **What is automation?** Using software or machines to perform repeatable tasks with reduced manual intervention.
2. **What is RPA?** Robotic process automation that operates software interfaces to automate structured, repetitive workflows.
3. **How does industrial automation differ from RPA?** Industrial automation controls physical processes or equipment; RPA automates digital tasks through software workflows.
4. **What is a feedback control loop?** Measure a system, compare it with a target, and adjust an action based on the difference.
5. **What is an autonomous system?** A system that senses and acts with some independence within defined goals and constraints.
6. **Why is sensor fusion useful in robotics?** Combining sensors can improve estimates when each individual sensor is noisy or incomplete.
7. **What is a digital twin?** A digital representation connected to a physical asset or process, used for monitoring, analysis, or simulation.
8. **What makes robotics safety-critical?** Software actions can affect physical people and equipment, requiring risk analysis, safeguards, and fail-safe behavior.
9. **How can a warehouse use automation?** Robots can move goods or assist picking, while inventory and task data coordinate operations.
10. **What should be measured in an automation rollout?** Accuracy, throughput, downtime, exceptions, safety incidents, and human override rates.

### 22. Blockchain and Web3

1. **What is a blockchain?** A replicated ledger where records are grouped and cryptographically linked according to a consensus protocol.
2. **What is a distributed ledger?** A shared record maintained across multiple participants, not necessarily using a blockchain.
3. **What is a smart contract?** Program logic executed on a blockchain according to the network's rules.
4. **What is consensus?** A protocol by which participants agree on valid ledger updates.
5. **What is a public key?** A cryptographic value that can be shared and used in operations such as verifying signatures.
6. **What is a blockchain limitation?** Throughput, fees, latency, governance, privacy, and irreversible mistakes can make it unsuitable for many workloads.
7. **Why are private keys important?** They authorize cryptographic actions; loss or theft can cause serious and potentially irreversible consequences.
8. **When might a blockchain be useful?** When multiple parties need a shared, tamper-evident record and no simpler trusted database fits the governance needs.
9. **Should personal health or payment data be placed directly on a public chain?** Generally avoid putting sensitive personal data on immutable public ledgers; carefully evaluate privacy, legal, and deletion requirements.
10. **How should smart contracts be tested?** Review threat assumptions, test edge cases, use independent audits where warranted, and plan for upgrades or failures.

### 23. Digital business and e-commerce

1. **What is e-commerce?** Buying and selling products or services through digital channels.
2. **What is a product catalog?** Structured product information used for discovery, pricing, availability, and fulfillment.
3. **What is an order lifecycle?** A sequence such as cart, payment authorization, fulfillment, shipment, delivery, and possible return.
4. **Why separate payment authorization from capture?** It can allow a business to confirm an order or fulfillment condition before final settlement.
5. **What is inventory consistency?** Keeping available quantities accurate across sales channels and fulfillment locations.
6. **What is a payment idempotency key?** A client-provided identifier that helps prevent a retry from creating a duplicate charge or transaction.
7. **How can personalization help commerce?** It can make relevant products easier to find, provided relevance, fairness, privacy, and user controls are considered.
8. **What is supply-chain visibility?** Timely information about goods, inventory, suppliers, and movement through logistics networks.
9. **How should e-commerce teams measure success?** Pair conversion and revenue with reliability, returns, customer satisfaction, fraud, and fulfillment measures.
10. **What distinguishes marketplace data needs?** The platform must coordinate products, sellers, buyers, payments, trust, and fulfillment while maintaining clear ownership and auditability.

### 24. Research and emerging technology

1. **What is edge computing?** Running computation near data sources or users rather than only in a centralized cloud.
2. **What is a digital twin?** A data-linked model of an asset or process that can support monitoring and simulation.
3. **What is spatial computing?** Interaction with digital information in relation to physical space, often using sensors and 3D interfaces.
4. **What is bioinformatics?** Applying computing and data analysis to biological information.
5. **How should a team evaluate emerging technology?** Define a real problem, compare alternatives, run a bounded experiment, and measure value, risk, and operating cost.
6. **What is a proof of concept?** A limited experiment testing whether a technical idea is feasible.
7. **What is technology readiness?** An assessment of how mature and deployable a technology is in a specific context.
8. **Why can emerging-tech demos be misleading?** They may omit production scale, reliability, security, cost, accessibility, and real-user conditions.
9. **How can edge processing benefit a wearable?** It may enable faster local feedback and reduce data transmission, subject to device limits and validation.
10. **What is a responsible pilot?** A time-bounded test with consent, a rollback plan, success criteria, risk controls, and a decision owner.

### 25. Healthcare

1. **Why is healthcare data sensitive?** It can reveal highly personal information and misuse may harm individuals or affect access to care.
2. **What is an electronic health record (EHR)?** A digital system for managing clinical information and care-related records.
3. **Why is interoperability important in healthcare?** Clinicians and patients need accurate information to move safely between systems and organizations.
4. **What is clinical data quality?** Data that is accurate, complete, timely, traceable, and meaningful in its clinical context.
5. **How should medical images be handled?** Preserve image quality and metadata, control access, support appropriate standards, and track provenance.
6. **What is a clinical decision-support system?** Software that presents relevant information or recommendations to aid, not automatically replace, clinical judgment.
7. **Why is consent important for wearable health data?** People should understand what is collected, why it is used, and how sharing and retention are controlled.
8. **What should healthcare analytics consider?** Clinical validity, representativeness, bias, privacy, explainability, and measurable effects on care.
9. **How can patient data be protected?** Use access controls, encryption, audit trails, minimum necessary access, retention policies, and applicable legal safeguards.
10. **Why should consumer wearable readings not be treated as a diagnosis by default?** Sensors and algorithms have limitations; clinical interpretation requires validated methods and appropriate professional context.

### 26. Banking and finance

1. **What is a financial transaction?** A recorded event that changes financial balances or obligations, with defined parties, amount, time, and status.
2. **Why is double-entry bookkeeping useful?** Each transaction is represented by balanced debits and credits, supporting consistency and auditability.
3. **What is a ledger?** An ordered record of financial events and resulting balances.
4. **What is reconciliation?** Comparing independent records to detect and resolve differences.
5. **What is credit scoring?** Estimating credit risk using permitted information and a defined model or policy.
6. **What is fraud detection?** Identifying suspicious patterns for review or intervention while managing false positives and customer friction.
7. **Why are audit trails important?** They provide evidence of who did what, when, and through which process.
8. **What is settlement?** The process that completes the transfer of funds between parties after a transaction.
9. **How should a banking API protect transfers?** Authenticate and authorize strongly, validate limits and account state, use idempotency, record events, and monitor for abuse.
10. **What makes financial systems reliable?** Accurate balances, controlled access, recoverable records, resilient processing, and tested operational procedures.

## Quick revision checklist

- Can you describe the data lifecycle and identify its failure points?
- Can you explain the purpose and trade-offs of the technology in each topic?
- Can you connect a concept to a product example without claiming private implementation details?
- Can you identify security, privacy, quality, availability, and cost concerns?
- Can you state how you would test and measure the proposed solution?
- Can you communicate assumptions, risks, and alternatives clearly?

## Further reading

These resources provide foundational references; always check the current version and applicable local requirements.

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [Google SRE books](https://sre.google/books/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Python documentation](https://docs.python.org/3/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
- [HL7 FHIR overview](https://www.hl7.org/fhir/summary.html)
- [NIST post-quantum cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)

---

**Core idea:** Data is created, transmitted, transformed, stored, secured, analyzed, and converted into value. Each step depends on the others.
