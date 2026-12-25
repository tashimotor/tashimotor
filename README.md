# Software Architect / Tech Lead / Team Lead

## About

I design and deliver turnkey, large-scale distributed applications and platforms end to end, from architecture and application code to data platforms, cloud infrastructure, security, and production operations. My work started with PHP/Laravel and Node.js/TypeScript microservices and grew into enterprise system architecture, high-availability infrastructure, and AI engineering.

- **Leadership:** I have led engineering teams since 2018, managing delivery processes, hiring, onboarding, competency matrices, performance reviews, and mentoring tech leads.
- **Full-cycle SDLC:** I organize the complete Software Development Life Cycle (SDLC) and AI-augmented SDLC: discovery, architecture specs, decomposition, development, automated code review, QA, release management, and SRE operations.
- **Architecture:** I write architecture decision records (ADRs), model systems with C4, UML, BPMN, and ArchiMate, run Event Storming sessions, and enforce module and contract boundaries in CI.
- **Engineering standards:** I build shared libraries, reusable CI workflows, and automated quality gates so multi-team engineering organizations ship consistently.

## Scope of work

My work covers full-cycle delivery of distributed applications, high-availability data systems, production AI platforms, cloud infrastructure, and developer tooling.

### Distributed systems and microservice architecture

- I architect and evolve multi-domain distributed systems across PHP/Laravel, TypeScript/NestJS, Fastify, and Go.
- Services coordinate through Apache Kafka, NATS, RabbitMQ, Event-Driven Architecture (EDA), CQRS, Event Sourcing, Saga, Transactional Outbox, and CDC (Debezium).
- I lead Strangler Fig migrations from legacy applications into Turborepo and pnpm workspaces built on NestJS modular monoliths, Next.js frontends, and micro-frontends (Webpack Module Federation, Single-SPA).
- APIs span audience-separated REST (RFC 9457 errors, scoped bearer tokens, OpenAPI), GraphQL, gRPC, and AsyncAPI.
- Edge and inter-service traffic runs through BFF layers, API Gateways (Kong, Nginx, Caddy, Traefik), and Service Mesh (Istio, Envoy, Linkerd, mTLS).
- Automated CI checks enforce strict Zod contracts and module boundaries with `dependency-cruiser`.

### High availability, distributed databases, and data platforms

- I design high-availability (HA) services with Active-Active and Active-Standby failover, GSLB, Kubernetes autoscaling (HPA, VPA, Cluster Autoscaler), and Disaster Recovery Plans (DRP, RPO/RTO).
- I deploy distributed, sharded, and replicated database clusters, including PostgreSQL HA and sharding (Patroni, Citus, etcd, HAProxy, pgBackRest), multi-node ClickHouse (MPP) clusters, sharded MongoDB replica sets, and Redis Cluster.
- Resilience engineering applies Circuit Breaker, Bulkhead, Backpressure, Rate Limiting, distributed caching, CDN/WAF protection, and load testing (Locust, Apache JMeter).
- Analytical platforms use OLAP modeling (Data Vault, Star and Snowflake schemas), Data Lakehouse (S3, Parquet, Apache Iceberg, Delta Lake, Apache Hudi), and Data Mesh (Data Catalog, Data Lineage, Data Governance).
- Data processing combines stream engines (Kafka Streams, Apache Flink, Apache Spark) with Apache Airflow orchestration.

### Production AI, ML, and enterprise agent platforms

- I design multi-provider LLM orchestration that enforces strict JSON Schema structured outputs and token budgets.
- Retrieval pipelines run RAG indexing on Qdrant with self-hosted embeddings, while external LLM egress passes through fail-closed PII pseudonymization services built with RuBERT NER and Redis caching.
- Speech processing services handle GPU speech-to-text and speaker diarization with FastAPI, PyTorch, WhisperX, and pyannote.
- Centralized agent gateways handle OIDC/JWT authentication, RBAC/CEL tool policies, and multi-model failover.
- Streamable HTTP MCP servers expose observability, databases, issue trackers, and codebases in read-only or policy-guarded modes.
- Agent execution runs on A2A orchestrators and declarative PydanticAI runners with sandboxed script execution, paired with organization-wide AI coding rules, reusable skills, and multi-stage automated code review pipelines for AI-augmented SDLC.

### Cloud infrastructure, security, and observability

- I provision and operate hybrid and multi-cloud Kubernetes clusters, standalone stateful VMs, and self-hosted services with Terraform, Ansible, Helm, and Docker Compose.
- HashiCorp Vault manages runtime secrets and internal PKI through Vault Secrets Operator, cert-manager, trust-manager, and Vault Agent.
- Identity and access controls cover SSO (OIDC, OAuth 2.0 PKCE, SAML 2.0, LDAP, Kerberos, Keycloak), RBAC/ABAC/PBAC, Zero Trust, Kubernetes RBAC, PostgreSQL Row-Level Security, and custom Go/Xray egress gateways.
- Security engineering includes OWASP audits, threat modeling, SIEM/DLP integration, and Privacy by Design (GDPR, 152-FZ).
- Observability and reliability rely on Prometheus and Grafana dashboards and alerts as code (SLI/SLO, Error Budgets), distributed tracing (OpenTelemetry, Jaeger, Zipkin), log pipelines (Vector, OpenSearch, ELK, Loki, Fluentd), Sentry, and automated backup and disaster-recovery verification.

### Systems, native, and open-source engineering

- I build [TaskMesh](https://github.com/tashimotor/taskmesh), a Rust macOS daemon for bidirectional synchronization between Google Tasks and Apple Reminders using EventKit, Keychain, `CFRunLoop`, LaunchAgent, SQLite, OAuth 2.0 PKCE, and MCP.
- Python projects include a hexagonal FastAPI knowledge base (SQLite FTS5, vendor-agnostic LLM skills, Pandoc export) and a zero-dependency CLI verification gate with secret scanning for AI coding agents.
- TypeScript utilities automate YAML-driven SSH configuration generation.
- Open-source Android/Kotlin contributions add routing and OCR features to [MaterialXray](https://github.com/tashimotor/MaterialXray) and [PixelBoard](https://github.com/tashimotor/PixelBoard).

## Technology stack

- **Languages**
  - `TypeScript`, `PHP`, `Python`, `Go`, `Rust`, `Kotlin`, `SQL`
- **Backend and APIs**
  - Frameworks and runtimes: `Node.js`, `NestJS`, `Laravel`, `FastAPI`, `Fastify`, `Express`, `RoadRunner`
  - Protocols and contracts: `REST API`, `GraphQL`, `gRPC`, `Protobuf`, `WebSockets`, `Zod`, `OpenAPI`, `AsyncAPI`
- **Frontend and micro-frontends**
  - Frameworks: `Next.js`, `React`, `Vue 3`
  - Micro-frontends and build: `Webpack Module Federation`, `Single-SPA`, `Tailwind CSS`, `TanStack Query`, `Vite`
- **AI, ML, and agents**
  - Protocols and frameworks: `MCP`, `A2A`, `PydanticAI`, `LLM Gateways`
  - Models and retrieval: `PyTorch`, `Transformers`, `WhisperX`, `pyannote`, `Qdrant`, `RAG`, `Structured Outputs`
- **Databases, clustering, and streaming**
  - Relational and HA clusters: `PostgreSQL` (`Patroni`, `Citus`, `HAProxy`, `etcd`, `pgBackRest`), `MySQL`, `Supabase (RLS)`, `SQLite (FTS5)`, `Firebird`
  - Analytical and NoSQL: `ClickHouse (MPP)`, `MongoDB`, `Redis Cluster`
  - Brokers, CDC, and streaming: `Apache Kafka`, `Kafka Streams`, `NATS`, `RabbitMQ`, `BullMQ`, `Debezium (CDC)`, `Apache Flink`, `Apache Spark`
  - Data platforms: `Data Lakehouse` (`S3`, `Parquet`, `Apache Iceberg`, `Delta Lake`, `Apache Hudi`), `Data Mesh`, `Data Vault`, `Apache Airflow`
- **Infrastructure, networking, and security**
  - Orchestration and IaC: `Kubernetes` (`HPA`, `VPA`, `Cluster Autoscaler`), `Docker`, `Helm`, `Terraform`, `Ansible`, `Pulumi`, `Crossplane`
  - Gateways and service mesh: `Istio`, `Envoy`, `Linkerd`, `Kong`, `Traefik`, `Caddy`, `Nginx`, `GSLB`, `Xray`
  - Identity, secrets, and privacy: `HashiCorp Vault`, `cert-manager`, `Keycloak`, `OIDC / OAuth 2.0`, `SAML 2.0`, `LDAP`, `Kerberos`, `mTLS`, `RBAC / ABAC`, `Zero Trust`, `Privacy by Design (GDPR / 152-FZ)`
  - Backups and DR: `Restic`, `pgBackRest`, `Active-Active / Active-Standby Failover`, `DRP (RPO / RTO)`
- **Observability, CI/CD, and testing**
  - Monitoring and tracing: `Prometheus`, `Grafana`, `OpenTelemetry`, `Jaeger`, `Zipkin`, `Sentry`, `SLI / SLO`
  - Logging: `OpenSearch`, `ELK`, `Loki`, `Vector`, `Fluentd`
  - CI/CD and workspaces: `GitHub Actions`, `GitLab CI`, `Turborepo`, `pnpm`
  - Testing and static analysis: `Locust`, `Apache JMeter`, `Playwright`, `Vitest`, `Jest`, `PHPUnit`, `PHPStan`, `Psalm`
- **Architecture and SDLC**
  - Patterns and resilience: `DDD`, `EDA`, `CQRS`, `Event Sourcing`, `Saga`, `Transactional Outbox`, `Modular Monolith`, `Strangler Fig`, `Circuit Breaker`, `Bulkhead`, `Backpressure`, `Rate Limiting`
  - Modeling and governance: `SDLC / AI-Augmented SDLC`, `ADR / ADL`, `C4`, `UML`, `BPMN`, `ArchiMate`, `PlantUML`, `Event Storming`, `TOGAF`, `DORA`

[![My Skills](https://skillicons.dev/icons?i=ts,php,python,go,rust,kotlin,nodejs,nestjs,laravel,fastapi,nextjs,react,vue,graphql,postgres,mysql,mongodb,redis,sqlite,supabase,docker,kubernetes,terraform,ansible,nginx,kafka,rabbitmq,prometheus,grafana,elasticsearch,sentry,git,githubactions,gitlab,jest,vitest,pytorch,swagger&perline=13)](https://skillicons.dev)

## Education and certifications

- [Yandex Practicum: Software Architecture](certificates/yandex-practicum-software-architect-2025.pdf)
  - Program: 300-hour professional training course, Feb 2025 to Aug 2025
  - Qualification: Software Architect (reg. no. `2025-13207-047`)
  - Architecture and scale: monolith-to-microservices decomposition, micro-frontends, sharding and replication, caching, monitoring, and high-load real-time systems
  - Cloud, security, and data: hybrid and multi-cloud with AI/ML integration, security audits, SSO, data privacy, complex migrations, and data architecture
- [Otus: Team Lead](https://otus.ru/certificate/b4a71754c8904b9a887caed0dcc8ba83/)

## Talks

I presented talks at internal company meetups:

- Domain-Driven Design (DDD)
- 1-on-1 meetings and feedback
- Team development

## Recommended books

Books I read and recommend across architecture, infrastructure, management, and thinking.

### Architecture, design, and DDD

- Martin Fowler, *Patterns of Enterprise Application Architecture*
- Robert C. Martin, *Clean Architecture*
- Mark Richards and Neal Ford, *Fundamentals of Software Architecture*
- Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani, *Software Architecture: The Hard Parts*
- Vladimir Khorikov, *Unit Testing: Principles, Practices, and Patterns*
- Mehdi Medjaoui, Erik Wilde, Ronnie Mitra, and Mike Amundsen, *Continuous API Management*
- Adel Fayzrakhmanov, *Architecture of Complex Web Applications* (in Russian)

### DevOps and infrastructure

- Ian Miell and Aidan Hobson Sayers, *Docker in Practice*
- Gene Kim, Kevin Behr, and George Spafford, *The Phoenix Project*

### Management, leadership, and teams

- Ichak Adizes, *Leading the Leaders*
- Pavel Bezruchko, *Practices of Regular Management* (in Russian)
- Marina Pereskokova, *Mom, I'm a Team Lead!* (in Russian)

### Psychology and thinking

- Daniel Kahneman, *Thinking, Fast and Slow*
- Kelly McGonigal, *The Willpower Instinct*
- Robert M. Sapolsky, *Why Zebras Don't Get Ulcers*
- Gavin Kennedy, *Everything is Negotiable*
- Maxim Dorofeev, *Jedi Techniques* (in Russian)
