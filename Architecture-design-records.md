# ADR 21: (Enforce Async HTTP Calls Using httpx)

** Context **
The system relies on making HTTP requests to external services and internal APIs. Historically, these calls have been implemented using synchronous libraries (e.g., `requests`), which block execution while waiting for responses. As the system scales and concurrency demands increase, blocking I/O leads to reduced throughput, inefficient resource usage, and degraded performance under load.

To improve responsiveness and scalability, especially in I/O-bound operations, adopting asynchronous programming patterns is necessary. Python’s async/await syntax enables non-blocking execution, allowing the system to handle multiple requests concurrently.

A suitable HTTP client library is required that supports both synchronous and asynchronous usage, integrates well with modern Python async frameworks, and provides a familiar API.

** Decision **
We will enforce the use of asynchronous HTTP calls across the codebase and standardize on the `httpx` library for all HTTP interactions.

Key points:
- All new HTTP integrations must use `httpx.AsyncClient`.
- Existing synchronous HTTP calls (e.g., using `requests`) should be gradually migrated to async implementations.
- Code interacting with HTTP services must be written using `async`/`await` patterns.
- Shared utilities and wrappers will be created to centralize HTTP configuration (timeouts, retries, headers, logging).
- Exceptions to async usage must be explicitly justified and documented.

** Status **
Suggested

** Consequences **

Positive
- Improved performance and scalability through non-blocking I/O.
- Better resource utilization under high concurrency.
- Consistency in HTTP client usage across the codebase.
- Easier integration with async frameworks (e.g., FastAPI, asyncio-based services).
- `httpx` provides both sync and async APIs, easing migration.

Negative
- Increased complexity in code due to async/await patterns.
- Requires developers to understand asynchronous programming concepts.
- Potential need to refactor large portions of existing synchronous code.
- Debugging async code can be more challenging.

Neutral / Trade-offs
- Some libraries and legacy components may not support async, requiring adapters or isolation.
- Testing async code requires additional tooling and patterns (e.g., async test frameworks).
- Strict enforcement may slow down short-term development during the transition period.

# ADR 20 (markdown-pdf (python package version 1.13))

**Context**

A python library for converting Markdown strings to a PDF file. Repository seems relatively active with the last commits pushed in 15.02.26, [markdown-pdf](https://github.com/vb64/markdown-pdf).

**Decision**

Use markdown-pdf for the md-to-pdf endpoint in the query service. 

**Status**

Accepted

**Consequences**

Positive: One simple library to do the convertion with.

Negative: It uses to libraries, [markdown-it-py](https://github.com/executablebooks/markdown-it-py) to convert the markdown to HTML and [PyMuPDF](https://github.com/pymupdf/PyMuPDF) to convert the HTML to PDF. We could simply skip the middle hand and use them directly.

# ADR 19 (boto3 (python package version 1.42))

**Context**

A reliable library to interface with MinIO is required. Boto3 is maintained and published by [Amazon Web Services](https://aws.amazon.com/what-is-aws/), and receives regular updates.

**Decision**

To use boto3.

**Status**

Accepted

**Consequences**

Further reliability on third party packages.


# ADR 18 (MinIO)
**Context**

A light weight system with high availability and reliability is needed to pass large amounts of documents from the connector level to higher indexing layers (typically referencing indexing for the search engine). Minio is a common opens source project used in large scale product (often integrated with Amazon S3).

**Decision**

To use MinIO.

**Status**

Accepted

**Consequences**

Implementation might become more difficult, while reliability and file concurrency in production system should be high. 


# ADR 17 (python lib 'tantivy-py' version 0.25)
**Context**

[Tantivy](https://github.com/quickwit-oss/tantivy) is a full text search engine inspired by [Apache Lucene](https://lucene.apache.org).
[Tantivy-py](https://github.com/quickwit-oss/tantivy-py) is a wrapper library for Tantivy. Both receive weekly commits and are well established.

**Decision**

To use tantivy-py 0.25 in the Search Engine.

**Status**

Accepted

**Consequences**

The Search engine will utilize tantivy-py to index and query documents.


# ADR 16 (Selection of Vite as Build Tool and Development Environment)

**Context**

The frontend needs a way to manage modern JavaScript, handle security libraries, and optimize code for production. We need a build tool that works with our microservice setup.

**Decision**

To use Vite as build tool and development server for the Vue.js 3 frontend.

**Status**

Accepted

**Consequences**

Security (ASVS V15.1.2): Allows us to use npm to manage and scan security-critical libraries.

Optimization: Vite minifies the code, which improves performance and reduces information leakage (ASVS V13.4.7).

Using Vite also follows modern best practices, making the frontend maintainable, scalable, and aligned with current security standards.


# ADR 15 (Frontend framework Vue.js version 3)
**Context**

The project needs a frontend framework to communicate with backend microservices developed using FastAPI. This means the frontend should to be modular, maintainable, and capable of consuming REST APIs. It should also be easy to develop and integrate with the rest of the system.
Vue.js is a modern JavaScript framework, well-documented and active community support. Version 3 is the current major release, and there is no info of EOL.

Structre:

Javascript

    Logic first → how it behaves

HTML

    Template second → easiest to see what the component renders

CSS

    Style last → how it looks

**Decision**

To use Vue.js version 3 as the frontend framework for the project.

**Status**

Accepted

**Consequences**

The frontend will be developed as a separate JavaScript-based application.
The project will dependent on the Vue.js ecosystem and related tooling.


# ADR 14 (python lib 'mysql-connector-python' version 9.5)
**Context**

Library to communicate with a MySQL database through python. It is currently receiving a steady flow of commits, [repository](https://github.com/mysql/mysql-connector-python).  

**Decision**

To use mysql-connector-python 9.5

**Status**

Accepted

**Consequences**

All python written services will use said library to communicate with their MySQL instances.


# ADR 13 (python lib 'requests' version 2)
**Context**

The requests library in Python3 is a simple HTTP library for python, which greatly simplifies the process of working with HTTP requests. It is also currently well maintained and used in a lot or large software projects.

**Decision**

To use requests library version 2

**Status**

Accepted

**Consequences**

The project will be reliant on this third party library, which introduces the risk of unexpected behavior (software bugs) from reliance of code defined outside of this project.


# ADR 12 (MYSQL 8.4)

**Context**

There were two primary arguments as to why MYSQL was decided as the primary database service. Firstly, fast recovery of records is crucial for application speed, while the speed of updating records is less crucial (e.g. SQL was deemed superior over alternatives such as MongoDB). Secondly, the group members have significantly more experience with MYSQL in comparison to other suitable systems, such as PostgreSQL.

Looking at the currently available versions, MYSQL version 8.4 is the latest LTS.

**Decision**

It was decided that MYSQL will be used in all databases.

**Status**

Accepted

**Consequences**

The decision has not changed the circumstances for the system components. However, the system might be slightly less scalable compared to alternatives such as PostgreSQL.

# ADR 11 (Python 3.13)
**Context**

Looking at the Python version pipeline, it was determined that the 3.13 is a good compromise between maturity and long term support.

**Decision**

Determination to build all system components optimized for Python 3.13.

**Status**

Accepted

**Consequences**


# ADR 10 (FastAPI)
**Context**

The security requirements specify that HTTP 2.0 shall be used. Furthermore, it was decided that Python would be used. At this intersection, the choice was to use FastAPI, which was deemed to be well established, as opposed to custom web socket integration, which greatly increases the complexity of the project.

**Decision**

It was decided that FastAPI shall be used for all microservices built to act as an API.

**Status**

Accepted

**Consequences**

This decision does imply that parts of the system security is dependent on the third party library. It does also entail that group members do need to learn about the framework.

Gemini said
Based on the whiteboard sketch you provided, I can certainly draft Architecture Decision Records (ADRs) for the services outlined.

Since whiteboard diagrams capture high-level structural intent rather than deep technical details, I will infer the Context and Consequences based on standard software engineering patterns associated with these types of components (like reverse proxies, connector managers, and search engines).

Here are the drafted ADRs based on your architecture overview.

# ADR 10 (Identity and Access Management)

**Context**

The system requires robust user authentication and authorization, particularly for the Web/Admin interface. There is a need to support enterprise environments while keeping development environments accessible.

**Decision**

Integrate with Entra ID as the primary identity provider for production environments. Use Keycloak in the development environment to simulate enterprise auth or act as an identity broker.

**Status**

Accepted

**Consequences**

Positive: Centralized identity management that aligns with enterprise IT standards (A.D.).

Negative/Risk: Requires managing two distinct authentication strategies/configurations between dev (Keycloak) and production (A.D.), which could lead to environment-specific bugs.

# ADR 9 (Client Application)

**Context**

End-users and system administrators require a graphical interface to interact with the system's core capabilities, configure connectors, and view data.

**Decision**

Implement a dedicated Web/Admin frontend application, decoupled from the backend services.

**Status**

Accepted

**Consequences**

Positive: Allows independent scaling and deployment of the frontend. Enables the use of modern SPA (Single Page Application) frameworks.

Negative/Risk: Requires a mechanism to route API requests securely and avoid Cross-Origin Resource Sharing (CORS) complexities, necessitating a Reverse Proxy.

# ADR 8 (API Gateway / Routing)

**Context**

The Web/Admin client needs to communicate securely with the backend APIs without hardcoding multiple service endpoints.

**Decision**

Introduce a Reverse Proxy (Rev Proxy) as the single point of entry between the Web/Admin client and the Main API.

**Status**

Accepted

**Consequences**

Positive: Simplifies client configuration. Provides a centralized location for TLS termination, routing, rate limiting, and potentially static asset serving.

Negative/Risk: Adds an extra network hop and a potential single point of failure if not deployed with high availability.

# ADR 7 (Core Orchestration)

**Context**

The system needs a central orchestrator to handle business logic, manage client requests, and coordinate complex operations across specialized subsystems (Query, Search, Connectors).

**Decision**

Develop a "Main API" service to serve as the core backend monolith or macro-service. It will interface with the Reverse Proxy, Query service, Search Engine, and Connector Manager.

**Status**

Accepted

**Consequences**

Positive: Centralizes core business rules and keeps the overall architecture conceptually simple by having a clear "brain" of the operation.

Negative/Risk: Can become a development bottleneck if too much domain logic is packed into it. Requires careful API design to manage the "write metadata" flows with the Connector Manager.

# ADR 6 (Search Infrastructure)

**Context**

The system requires fast, scalable full-text or specialized search capabilities that standard relational databases struggle to provide efficiently at scale.

**Decision**

Implement a dedicated Search Engine service (Search.E), coordinated by the Main API and populated by the Connector Manager.

**Status**

Accepted

**Consequences**

Positive: Highly performant search and indexing capabilities, offloading heavy read queries from primary databases.

Negative/Risk: Introduces the challenge of maintaining "eventual consistency" between the source data (Connectors) and the Search index.

# ADR 5 (Complex Data Retrieval)

**Context**

The system requires complex data retrieval, aggregations, or analytics that go beyond basic CRUD operations or simple full-text searches.

**Decision**

Isolate this specific logic into a dedicated "Query" service, accessible via the Main API.

**Status**

Accepted

**Consequences**

Positive: Prevents complex read operations from tying up the Main API's resources. Allows for independent optimization of query execution.

Negative/Risk: Adds network latency between the Main API and the Query service.

# ADR 4 (Data Ingestion Orchestration)

**Context**

The system must integrate with various external, third-party, and legacy systems to ingest data and metadata.

**Decision**

Create a centralized Connector Manager (ConnectorM) to orchestrate all data source integrations. It will coordinate writing metadata to the Main API and feeding the Search Engine.

**Status**

Accepted

**Consequences**

Positive: Abstracts the complexity of external system integration away from the Main API. Standardizes the ingestion pipeline.

Negative/Risk: Becomes a highly critical path for data freshness. If ConnectorM fails, the system's data becomes stale.

# ADR 3 (Source-Specific Integrations)

**Context**

External data sources (like GitLab repositories or SMB file shares) have distinct APIs, authentication mechanisms, and rate limits.

**Decision**

Implement modular, source-specific worker services (Gitlab-Con, SMB-Con, etc.) managed by ConnectorM. As drawn, each will manage its own localized database/cache state.

**Status**

Accepted

**Consequences**

Positive: Highly extensible. New data sources can be added by writing a new connector without modifying the core system. Local databases allow connectors to maintain sync states (e.g., watermarks) independently.

Negative/Risk: Proliferation of microservices and small databases, which increases operational overhead, monitoring requirements, and deployment complexity.

# ADR 2 (Legacy Integration)

**Context**

The system needs to pull data from existing organizational databases that cannot be modified.

**Decision**

The Connector Manager will integrate directly with "Legacy DB's" as a distinct data source type.

**Status**

Accepted

**Consequences**

Positive: Unlocks valuable existing data silos.

Negative/Risk: Tightly couples the modern architecture to legacy schemas. Heavy queries from ConnectorM could negatively impact the performance of production legacy systems.

# ADR 1 (Centralized Observability)

**Context**

With a distributed architecture containing multiple APIs, an API gateway, a search engine, and numerous connector microservices, debugging issues locally on individual servers is unscalable.

**Decision**

Implement a centralized logging architecture. All components (Main API, ConnectorM, etc.) will asynchronously stream their logs (denoted by the dotted lines) to a central "Logs" repository/database.

**Status**

Accepted

**Consequences**

Positive: Drastically reduces mean time to resolution (MTTR) for debugging. Enables system-wide auditing and performance monitoring.

Negative/Risk: Requires a robust logging stack (e.g., ELK stack, Datadog, Splunk) capable of handling high-volume ingestion without dropping data.