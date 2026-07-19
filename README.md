# Miroslav Babjak

I'm a hands-on technical leader with 15+ years of experience building SaaS products and leading engineering teams. I'm Head of Development at Itrinity, a SaaS incubator, and CTO and Engineering Manager at UptimeRobot, where I grew from backend developer into technical and people leadership.

Across my work, I have helped grow acquired products, strengthen their technical foundations, design backend systems and APIs, and lead distributed teams. UptimeRobot serves more than **1.5 million customers** and monitors **8 million URLs and IPs**.

> I enjoy solving difficult engineering problems by questioning assumptions, validating ideas through prototypes and measurements, and designing systems that remain simple to operate at scale.

---

# Current Scope

## Technical Leadership

At UptimeRobot, I lead the product's technical direction while staying hands-on. I work with the product team to turn business requirements into high-level architecture, validate unknowns, identify edge cases, and plan technical-debt reduction projects.

I design and implement backend applications, systems, and APIs; review architecture; improve infrastructure and application quality; and help the team make pragmatic decisions. My current work is roughly 30% hands-on coding, 30% architecture and design, 20% people management, and 20% planning, product work, and coordination.

I have also led the team's transition toward AI-assisted development, introducing tools and workflows that improve developer productivity while keeping engineering quality and ownership high.

## Engineering Management

In 2025, I became Head of Development at Itrinity. I coordinate the five CTOs and engineering managers across the company's portfolio and help align technical direction, engineering practices, and team development.

Across Itrinity and UptimeRobot, I manage **14 direct reports** working across Slovakia, Czechia, Turkey, Cyprus, Serbia, and Spain. My responsibilities include hiring, onboarding, one-to-ones, performance and career development, team structure, planning, delivery processes, engineering standards, and incident management.

I value management work that builds strong teams, increases autonomy and ownership, reduces delivery friction, helps engineers grow, and creates better planning and review processes.

### Measured Improvements

The team's quarterly engineering metrics show how its delivery and review practices evolved from 2023 Q3 through 2026 Q2:

- Delivery throughput increased from **8.83 to 126.31 merged pull requests per week**, while active contributors grew from 6 to 15.
- Output per active developer increased from **1.47 to 8.42 pull requests per week**—a 5.7× increase during the same period.
- Median time to first review fell from **19.62 hours to 2.12 hours**, an 89% reduction.
- Change failure rate stayed below **2.67%** throughout the period and was **0.18%** in the latest quarter, even as delivery volume increased substantially.

---

# Career Context

## Itrinity — Head of Development (2025–present); Engineer (2019–2025)

Itrinity is a SaaS incubator that acquires early-stage products with strong potential and helps scale them. I work across the company's product portfolio, combining technical leadership with engineering management.

### UptimeRobot — CTO / Engineering Manager (2023–present); Lead Backend Developer (2020–2023)

I joined UptimeRobot as a backend developer and took over technical ownership from its founder. I have led infrastructure and application improvements, designed and implemented new applications, systems, and APIs, and grown the engineering team from one developer to **eight engineers**, supported by testing and DevOps.

### EmailListVerify — Developer (2019–2020)

After its acquisition, I helped grow the product by improving its technical foundation, verification quality, scalability, and feature delivery.

## Sygic — PHP Developer (2015–2019)

I developed and maintained the e-shop, licensing and authentication services, as well as internal websites and other services for a GPS navigation company.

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

Technology changes. Sound engineering judgment doesn't.

---

# How I Work

I've worked fully remotely for the last several years and thrive in asynchronous teams.

I work well with a high degree of autonomy. I identify high-impact problems, align with product goals, and drive work from design through production.

I combine technical depth with engineering leadership: designing systems, reviewing architecture, writing production code, investigating bottlenecks, improving developer productivity, and helping teams work with more ownership.

AI has fundamentally changed how I build software. I use it daily to:

- challenge architectural assumptions
- prototype alternative implementations
- review designs and code
- automate repetitive engineering work
- accelerate learning and exploration

I see AI as a force multiplier for engineering judgment, not a replacement for it.

---

# Engineering Approach

I use a recurring pattern across my projects:

1. Understand the real problem.
2. Challenge the obvious solution.
3. Prototype multiple approaches.
4. Measure instead of guessing.
5. Choose the simplest solution that satisfies today's constraints.
6. Leave a clear path for future evolution.

Some of my best engineering decisions came from abandoning my original design after evidence showed it wasn't the right one.

---

# Selected Engineering Decisions

## Building a Distributed Monitoring Platform

### The problem

We needed to monitor more than **8 million endpoints** while supporting monitoring from multiple locations and reducing infrastructure costs.

### What turned out to be wrong

My first assumption was that a Node.js scheduler backed by BullMQ and Redis would scale well enough.

It didn't.

BullMQ performance degraded dramatically once the queue exceeded roughly one million scheduled jobs because of Lua-script bottlenecks.

Our original queue-based architecture also made the system difficult to operate because we could not see why checks were delayed.

### What I explored

- Node.js + BullMQ
- Go
- Rust prototypes
- RabbitMQ
- Kafka
- NATS JetStream

Each option solved some problems while introducing others.

### The decision

I chose Go because it provided the best balance of performance, operational simplicity, and fit for the team.

I redesigned the architecture around request/reply instead of a fully queue-driven model. Throughput decreased slightly, but observability and operational control improved dramatically.

### Lesson learned

At scale, observability is often more valuable than theoretical throughput.

---

## Designing Response Time Storage

### The problem

We needed to store two years of response-time history while keeping dashboards responsive and infrastructure costs predictable.

### Observation

Most customers query recent data. They access historical data much less frequently, but it still needs to be fast.

That meant the storage architecture should reflect how customers use the product rather than treating every data point equally.

### The decision

Instead of introducing another storage pipeline, I reused the existing request logging event stream.

Response times were already part of every event.

ClickHouse became the single storage engine for both logs and response times.

As data ages, aggregation tables, materialized views, and periodic ClickHouse queries progressively aggregate it.

Aggregate states guarantee mathematically correct aggregation without duplicates.

### Lesson learned

Understanding customer access patterns was more valuable than optimizing storage in isolation.

---

## Building Shared Backend APIs

Instead of creating independent implementations for every API, I built a shared domain layer following Domain-Driven Design and CQRS.

This reduced duplicated business logic while allowing internal APIs, public APIs, and future interfaces to evolve independently.

---

# Technologies

I treat technologies as tools rather than goals.

I believe choosing the right tool and language for a problem is one of the most important engineering decisions. The right choice depends on the constraints: team familiarity, operational complexity, performance, ecosystem, and the product's future needs. AI has made it much easier to prototype and compare different approaches before committing, but it has not removed the need for engineering judgment.

Current production work:

- Languages and frameworks: Go, TypeScript / Node.js, NestJS
- Infrastructure and networking: AWS, Hetzner, Cloudflare, NATS
- Data systems: MySQL, ClickHouse, ScyllaDB
- Engineering tools: Claude Code, Devin, Codex, Linear, GitHub

Regularly used:

- PostgreSQL
- RabbitMQ
- Terraform
- GitHub Actions

Historical:

- PHP
- React
- WordPress
- Jira
- Confluence

Prototype and exploration:

- Kafka
- Elixir
- Python
- Rust

Areas of interest:

- Distributed systems
- Event-driven architecture
- Observability
- Performance engineering
- AI-assisted software development
- Engineering management

---

# Education

- Slovak University of Technology in Bratislava — 2012–2015
- Brno University of Technology — 2009–2012

---

# Looking Forward

Most of my career has been spent building commercial SaaS products.

I'm at a point in my career where I want to share more of my experience through technical writing, open-source projects, and conversations with other engineers.

I enjoy learning from people with strong engineering opinions and working on products where engineering decisions directly affect customers.
