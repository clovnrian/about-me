# Miroslav Babjak

Backend engineer, systems thinker, and hands-on CTO with 15+ years of experience building SaaS products—from early MVPs to platforms serving more than **1.5 million customers**.

> I enjoy solving difficult engineering problems by questioning assumptions, validating ideas through prototypes and measurements, and designing systems that stay simple to operate as they scale.

---

# What I Optimize For

My engineering philosophy is simple:

- Remove complexity instead of adding abstractions.
- Measure before optimizing.
- Prototype before committing to architecture.
- Build observability into systems from the beginning.
- Prefer pragmatic solutions over theoretically perfect ones.
- Optimize for long-term operability as much as runtime performance.
- Ship incrementally and iterate using customer feedback.

Technology changes. Sound engineering judgement doesn't.

---

# How I Work

I've been working fully remotely for the last several years and thrive in asynchronous teams.

I don't require close supervision or detailed task lists. I naturally identify the highest-impact problem, align with product goals, and drive it from design through production.

Although my current title is CTO, I spend most of my time as an engineer—designing systems, reviewing architecture, writing production code, investigating bottlenecks, and improving developer productivity.

AI has fundamentally changed how I build software. I use it daily to:

- challenge architectural assumptions
- prototype alternative implementations
- review designs and code
- automate repetitive engineering work
- accelerate learning and exploration

I see AI as a force multiplier for engineering judgement, not a replacement for it.

---

# Engineering Approach

A recurring pattern across my projects is:

1. Understand the real problem.
2. Challenge the obvious solution.
3. Prototype multiple approaches.
4. Measure instead of guessing.
5. Choose the simplest solution that satisfies today's constraints.
6. Leave a clear path for future evolution.

Many of my best engineering decisions came from abandoning my original design after evidence showed it wasn't the right one.

---

# Selected Engineering Decisions

## Building a Distributed Monitoring Platform

### The problem

We needed to monitor more than **8 million endpoints** while supporting future multi-location monitoring and reducing infrastructure costs.

### What turned out to be wrong

My first assumption was that a Node.js scheduler backed by BullMQ and Redis would scale well enough.

It didn't.

BullMQ performance degraded dramatically once the queue exceeded roughly one million scheduled jobs due to Lua-script bottlenecks.

Our original queue-based architecture also made the system difficult to operate because we lost visibility into where checks were delayed.

### What I explored

- Node.js + BullMQ
- Go
- Rust prototypes
- RabbitMQ
- Kafka
- NATS JetStream

Each option solved some problems while introducing others.

### The decision

I chose Go because it provided the best balance between performance, operational simplicity and team adoption.

I redesigned the architecture around request/reply instead of a fully queue-driven model. Throughput became slightly lower, but observability and operational control improved dramatically.

### Lesson learned

At scale, observability is often more valuable than theoretical throughput.

---

## Designing Response Time Storage

### The problem

Store two years of response time history while keeping dashboards responsive and infrastructure costs predictable.

### Observation

Most customers query recent data. Historical data is accessed much less frequently but still needs to be fast.

That meant storage architecture should reflect product behaviour rather than treating every data point equally.

### The decision

Instead of introducing another storage pipeline, I reused the existing request logging event stream.

Response times were already part of every event.

ClickHouse became the single storage engine for both logs and response times.

Data is progressively aggregated as it ages using aggregation tables, materialized views and periodic ClickHouse queries.

Aggregate states guarantee mathematically correct aggregation without duplicates.

### Lesson learned

Understanding customer access patterns was more valuable than optimizing storage in isolation.

---

## Building Shared Backend APIs

Instead of creating independent implementations for every API, I built a shared domain layer following Domain-Driven Design and CQRS.

This reduced duplicated business logic while allowing internal APIs, public APIs and future interfaces to evolve independently.

---

# Technologies

I treat technologies as tools rather than goals.

Languages:
- Go
- TypeScript / Node.js
- Python
- PHP

Infrastructure:
- AWS
- Docker
- ClickHouse
- PostgreSQL
- MySQL
- Redis
- Dragonfly
- NATS
- Kafka
- Terraform

Areas of interest:
- Distributed systems
- Event-driven architecture
- Observability
- Performance engineering
- AI-native software development

---

# Looking Forward

Most of my career has been spent building commercial SaaS products.

I'm now entering a stage where I'd like to share more of my experience through technical writing, open-source projects and conversations with other engineers.

I enjoy learning from people with strong engineering opinions and working on products where engineering decisions have a direct impact on customers.
