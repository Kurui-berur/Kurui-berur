# GEOFREY KIPKOGEI KURUI

I design and buld enteprise level software solutions that uses data and computation to solve complex problems and also customer experience and developer friendly products i design around  around observability,scallability,explicit boundaries and well defined contracts

## ENGINEERING FOCUS

- Software Architecture
        
- Data & Computation
        
- Customer & Developer Experience

## SELECTED ENGINEERING WORK

### [PREMIUMVENTURES1](https://github.com/Kurui-berur/premiumventures1)

- A domain-agnostic, event-driven flow architecture for executing and managing flows, coordinating decision-making, and projecting flow state. The architecture also explores domain fixture and initialization capabilities, where an entire domain can be assembled and initialized as a controlled test world, analogos to setting up a complete test fixture for a test scenario.



### [TALAI](https://github.com/Kurui-berur/Talai)

- A framework-agnostic presentation system focused on projections, scenes, automatic theming, and interactions, with a clear separation between presentation concerns and application/runtime logic. Framework-specific adapters can map Talai presentation contracts to existing UI technologies, such as rendering a checkbox through Angular Material.

## Technical Skills

* **Languages:** Python, TypeScript, JavaScript, Java, C++, PHP, SQL
* **Backend:** NestJS, Django REST
* **Frontend:** Angular, JavaFX
* **Messaging & Background Processing:** BullMQ, Redis
* **Databases:** PostgreSQL, MySQL, MariaDB, SQLite
* **Infrastructure & Cloud:** Docker, AWS, GCP, Linux, Windows Server
* **Engineering Tools:** Git, Postman

## Engineering Approach

* Start with the problem, constraints, and required guarantees
* Define clear contracts and boundaries before implementation
* Prefer simple designs over unnecessary complexity
* Reuse and integrate proven technologies where appropriate
* Separate core domain logic from infrastructure and presentation concerns
* Design for observability, testability, and independent evolution
* Evaluate architectural decisions through trade-offs and system invariants

## Selected Architecture Work

* **Observability Architecture** — Designing an independent observation and delivery capability that can be used within PremiumVentures without coupling observation delivery to critical execution.

  ### Observability Architecture Map

  Observations are created at execution boundaries and handed off to a coordinator that routes them to either live delivery or durable processing. The live path supports immediate diagnostics and other subscribers; the durable path buffers work, applies retry or quarantine handling, stores accepted observations, and exposes them to testing and inspection consumers.

  ```mermaid
  flowchart TD
      EXEC["Execution component"]
      EO["ExecutionObservation"]
      FACTORY["ObservationFactory"]
      CTX["ObservationContext / sequence / causality"]
      SINK["ObservationSink / handoff"]
      COORD["ObservationDeliveryCoordinator"]

      EXEC --> EO
      EO --> FACTORY
      FACTORY --> CTX
      FACTORY --> SINK
      SINK --> COORD

      COORD --> LIVE["LiveObservationDeliveryPath"]
      COORD --> INGRESS["Durable ingress adapter"]

      subgraph LIVEPATH["LIVE DELIVERY PATH"]
          LIVE --> BROADCAST["Live distribution mechanism"]
          BROADCAST --> LIVE_CONSUMER["Live consumers"]
          LIVE_CONSUMER --> CONSOLE["Console / live diagnostic view"]
          BROADCAST -.-> OTHER_LIVE["Other live subscribers"]
      end

      subgraph DURABLEPATH["DURABLE DELIVERY PIPELINE"]
          INGRESS --> ING["ObservationIngress"]
          ING --> BUFFER["ObservationBuffer"]
          ING --> NOTIFIER["ObservationWorkNotifier"]
          NOTIFIER --> WORKER["ObservationDeliveryWorker"]
          BUFFER -->|"takeBatch(limit)"| WORKER

          WORKER --> VALIDATE["Validate batch"]
          VALIDATE --> DPATH["Durable observation delivery path"]
          DPATH --> STORE["ObservationStore"]
          STORE --> DB[("PostgreSQL observations table")]

          WORKER --> POLICY["ObservationDeliveryRetryPolicy"]
          POLICY --> DECISION{"Retry or quarantine?"}
          DECISION -->|"RETRY after delay"| RETRY["Release / schedule retry safely"]
          RETRY --> BUFFER
          DECISION -->|"QUARANTINE"| QUARANTINE["ObservationQuarantine"]
          QUARANTINE --> QSTORE[("QuarantineStore / PostgreSQL")]
          STORE -->|"Confirmed acceptance"| ACK["Acknowledge buffer batch"]
          ACK --> DONE["Batch removed from active buffer"]
      end

      DB --> READ["Durable read / query interface"]
      READ --> TESTS["Testing and verification consumers"]
      READ --> INSPECT["Inspection / reporting consumers"]

      classDef live fill:#e8f3ff,stroke:#3975a8,color:#172b3a
      classDef durable fill:#e9f6ec,stroke:#438451,color:#17351f
      classDef store fill:#fff2d8,stroke:#b48224,color:#49350e

      class LIVE,BROADCAST,LIVE_CONSUMER,CONSOLE,OTHER_LIVE live
      class ING,BUFFER,NOTIFIER,WORKER,VALIDATE,DPATH,POLICY,DECISION,RETRY,QUARANTINE,ACK durable
      class DB,QSTORE,STORE store
  ```

* **Framework-Agnostic Presentation Architecture** — Designing Talai around semantic projections, scenes, primitives, themes, and renderer boundaries so presentation contracts remain independent of Angular or a specific UI library while existing technologies can provide concrete implementations.

* **Domain-Agnostic Flow Architecture** — Designing reusable flow execution and management capabilities with explicit boundaries between domain concerns, execution, decision-making, and projection.
* **Testing Architecture** — Designing a reusable testing system that leverages the observability architecture to execute and evaluate case-based scenarios, with controlled domain initialization for testing complete system behavior within PremiumVentures.

## Education

* **BSc Biochemistry & Molecular Biology** — Jomo Kenyatta University of Agriculture and Technology
* **MITx MicroMasters in Statistics and Data Science** — edX

## Connect

* [GitHub](https://github.com/Kurui-berur/)
* [LinkedIn](https://www.linkedin.com/in/christopher-ivey2023/)
