# Miroslav Babjak

I'm a hands-on technical leader with 15+ years of experience building SaaS products and leading engineering teams. I'm Head of Development at Itrinity, the SaaS incubator that owns UptimeRobot, and serve as UptimeRobot's CTO and Engineering Manager. I grew there from a backend developer into a technical and people leader.

Across my work, I have helped grow acquired products, strengthen their technical foundations, design backend systems and APIs, and lead distributed teams. UptimeRobot serves more than **1.5 million customers** and monitors **8 million URLs and IPs**.

> I enjoy solving difficult engineering problems by questioning assumptions, validating ideas through prototypes and measurements, and designing systems that remain simple to operate at scale.

---

# Current Responsibilities

## Technical Leadership

At UptimeRobot, I lead the product's technical direction while staying hands-on. I work with the product team to translate business requirements into high-level designs, test assumptions, identify edge cases, and plan technical-debt reduction projects.

I design and implement backend applications, systems, and APIs. I review architecture, improve infrastructure and application quality, and help the team make pragmatic decisions. My current work is roughly 30% hands-on coding, 30% architecture and design, 20% people management, and 20% planning, product work, and coordination.

I have also led the team's transition toward AI-assisted development, introducing tools and workflows that improve developer productivity while keeping engineering quality and ownership high.

## Engineering Management

In 2025, I became Head of Development at Itrinity. I coordinate the five CTOs and engineering managers across the company's portfolio and help align technical direction, engineering practices, and team development.

Across Itrinity and UptimeRobot, I manage **14 direct reports** working across Slovakia, Czechia, Turkey, Cyprus, Serbia, and Spain. My responsibilities include hiring, onboarding, one-to-ones, performance and career development, team structure, planning, delivery processes, engineering standards, and incident management.

I value management work that builds strong teams, increases autonomy and ownership, reduces delivery friction, helps engineers grow, and creates better planning and review processes.

### Management Style

I manage through context, trust, and clear ownership. My goal is not to become the team's decision bottleneck, but to help engineers develop the judgment to make good decisions and take responsibility for the results.

I expect developers to understand the problem they are solving from both product and customer perspectives. They need clear functional and non-functional requirements, but they also need to question whether those requirements are technically and practically achievable. When the original scope is not viable, they should help find the next best solution and balance implementation effort against customer value.

Once the problem and constraints are clear, the engineer prepares a technical specification that describes the chosen solution, architecture, and integration with other services. I review the specification as part of the development process. My feedback is intended to help the author learn: I explain why I prefer a different approach, and we discuss the alternatives until we are aligned on the solution.

I don't manage by saying, “Do it this way because I said so.” Even when I create the initial specification myself, I expect the engineer implementing it to review it critically, challenge the decisions, and suggest a better solution. This helps engineers learn how to translate business rules into technical designs, stand behind their opinions, and make decisions that balance technical quality with business value.

Remote and distributed teams require especially intentional communication. I keep communication asynchronous wherever possible. Comments, decisions, and other important context should live alongside the relevant project or task in the project management system. They should not be lost in private conversations. Team members should not need a teammate to be online at the same time: work should have clear ownership, written context, and handoff-ready decisions. Synchronous meetings remain useful when they genuinely add value, but they should not be the default coordination mechanism.

When delivery slows down, I look first for unclear priorities, missing context, process friction, or system problems before assuming that individuals are the problem. As engineers grow their judgment and ownership, I build a team I can rely on to make strong decisions without waiting for my approval.

My management goals are to:

- build teams that are strong, calm, and increasingly self-sufficient;
- grow ownership and decision-making at every level;
- reduce friction in planning, reviews, and delivery;
- help engineers develop both technically and professionally;
- create an environment where feedback is direct, useful, and safe;
- use AI to increase team capability while preserving quality, understanding, and accountability.

### Management Outcomes

Quarterly engineering metrics show that the team's delivery and review practices improved substantially over the past three years:

- Team delivery throughput increased by more than **14×**, while output per active engineer increased by **5.7×**.
- Median time to first review decreased by **89%**, shortening the feedback cycle and reducing delivery friction.
- Change failure rates remained below **2.67%** throughout the period and reached **0.18%** in the latest quarter.

These results show that the team increased delivery capacity and speed while maintaining a strong quality baseline rather than trading reliability for throughput.

---

# Career Context

## Itrinity — Head of Development (2025–present); Engineer (2019–2025)

Itrinity is a SaaS incubator that acquires early-stage products with strong potential and helps scale them. I work across the company's product portfolio, combining technical leadership with engineering management.

### UptimeRobot — CTO / Engineering Manager (2023–present); Lead Backend Developer (2020–2023)

I joined UptimeRobot as a backend developer and took over technical ownership from its founder. I have led infrastructure and application improvements, designed and implemented new applications, systems, and APIs, and grown the engineering team from one developer to **eight engineers**, with support from testing and DevOps.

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

I've worked fully remotely for several years and thrive in asynchronous teams.

I work well with a high degree of autonomy. I identify high-impact problems, align with product goals, and drive work from design through production.

My work combines technical depth with engineering leadership. I design systems, review architecture, write production code, investigate bottlenecks, improve developer productivity, and help teams work with more ownership.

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

## Evolving UptimeRobot's Monitoring Core

### The context

In the capacity snapshot for this work, UptimeRobot had around **8 million configured monitors**, of which approximately **5.7 million were active**. The infrastructure had to support the full configured population, maintain at least **20% additional headroom**, and support monitoring from multiple locations.

This is a different engineering problem from simply making one checker faster. Scheduling, checking, result processing, capacity planning, and operational visibility all need to work together.

### The challenge

The first version of the monitoring core was a single Node.js application responsible for scheduling monitors, sending checks, and processing results. It scaled poorly because each process handled a static range of monitors, making it difficult to distribute load effectively. It also could not support monitoring from multiple locations.

The first version of Monitoring Core 2.0 introduced separate scheduler, checker, and processor components connected through queues. That improved the separation of responsibilities, but we found that a queue-first design was a dead end for the scale and operational model we needed. We therefore refactored it toward clearer operational behavior while retaining support for multiple monitoring locations.

### How I approached it

I treated the monitoring core as a system rather than optimizing one component in isolation. I led the evaluation of several queueing, messaging, and implementation approaches, using prototypes and production feedback to test their operational characteristics as well as their performance.

When the queue-based direction proved unsuitable, we used what we learned to refactor toward the current architecture instead of continuing to optimize the wrong abstraction.

That work showed that the best theoretical throughput is not automatically the best production choice. Visibility into scheduling and processing, predictable failure behavior, and a clear capacity model were just as important.

### My role

I designed the architecture, built the prototypes, and implemented the early phases myself. Once the direction was validated, teammates took over more of the implementation while I continued to guide the architecture and review how it evolved.

### The architectural direction

The current architecture evolved from that refactor. It preserves clear boundaries between the scheduler, checker, and processor while changing how they coordinate. The performance-sensitive checking work moved toward Go, where a focused runtime and a simpler deployment model were a better fit for the workload and the team.

I kept the checker focused on performing checks, while scheduling and product-specific state remained outside it. This created room to support multiple monitoring locations and new check types without turning the checker into another large, tightly coupled application.

### Outcome

The resulting architecture improved the team's ability to reason about the monitoring pipeline and make capacity decisions based on the full configured population rather than only the current active load. It allowed scheduling, checking, and result processing to scale and evolve independently, while establishing a simpler path for running performance-sensitive checks.

### Lesson learned

At scale, observability and operational control can be more valuable than maximum theoretical throughput. A system that the team can understand, measure, and safely evolve is often the stronger engineering decision.

---

## Designing Response-Time Storage for Long-Term History

### The context

Response-time history is an important part of the monitoring experience. Customers need detailed, responsive views of recent checks, while older data is queried less often but still needs to remain useful.

We wanted to retain up to two years of history without making the system unnecessarily expensive or difficult to operate.

### The challenge

The earlier design used different storage paths for recent and historical data. That made the read path and data lifecycle more complex while treating all response-time data as if it had the same access pattern.

The real problem was therefore not just choosing a faster database. We needed a storage model that reflected how the data was queried as it aged.

### How I approached it

I started with customer access patterns rather than database technology. Recent data needed detail and low-latency access; older data could be progressively summarized as long as the historical view remained useful.

Instead of creating another independent data pipeline, I reused the existing request-event stream. Response-time information was already part of those events, so the same source could support both request history and response-time analysis.

### My role

I designed and implemented the storage architecture end to end, working through the trade-offs between detail, query performance, retention, and operational complexity.

### The architectural direction

ClickHouse became the shared analytical store for request logs and response-time data. Recent information remains more detailed, while older information is progressively represented through coarser-grained aggregates.

The query layer selects the appropriate representation based on the age of the data. This keeps recent dashboards responsive without requiring the system to retain every historical data point at the same level of detail.

### Outcome

The resulting design replaced a more complicated split between recent and historical response-time data with a clearer storage and query model. It made long-term retention more predictable, kept recent views responsive, and reduced the number of independent data paths the team had to maintain.

### Lesson learned

Storage architecture should follow customer access patterns and data lifecycle. Treating every data point identically would have been simpler at first, but less effective over the life of the product.

---

## Building Shared Backend Capabilities for Multiple Interfaces

### The context

We were migrating the product dashboard from a legacy PHP monolith to a modern React application. The new frontend needed an internal API that could expose the product's capabilities without carrying the assumptions of the old dashboard into the new system.

That API later became the foundation for a new public API, an MCP interface, and internal scheduled jobs.

### The challenge

These interfaces needed different contracts, authentication models, and ways of presenting data, but they still operated on the same business concepts. Implementing the logic independently for each interface would have created duplicated validation and behavior, increased the chance of inconsistencies, and made every future feature more expensive to deliver.

The goal was to separate the way a capability was accessed from the capability itself.

### How I approached it

I designed the internal API around shared application and domain capabilities rather than putting product logic directly into HTTP controllers. Domain-Driven Design and CQRS made this practical. DDD kept the code organized around business domains and made the intent easier to understand. CQRS separated commands from queries and made the real business operations explicit and easier to compose across interfaces.

The React application became the first consumer, while the underlying operations remained reusable by other interfaces.

When we started building the new public API, I designed it to reuse the same business logic while keeping its own external contracts, authentication, validation, and read models. We applied the same principle when adding MCP and internal cron jobs: each interface could have its own adapter, but the core operation was implemented once.

### My role

I designed and implemented the first version of the internal API for the React application. I then designed the integration approach for the public API and helped establish the shared application layer used by MCP and scheduled jobs.

### The architectural direction

The resulting design separates interface concerns from business capabilities. Controllers, MCP tools, and scheduled jobs handle their own input, permissions, and output formats, while shared application flows handle the underlying operations and side effects.

This allowed us to keep internal and public APIs intentionally different where they needed to be, without maintaining separate implementations of the same product behavior.

### Outcome

New product capabilities could be implemented once and exposed through several interfaces. The React application, public API, MCP, and internal automation could evolve independently at their boundaries while sharing the business logic underneath.

### Lesson learned

The most valuable abstraction was not a common API contract. It was a shared business capability with clear boundaries around it. That gave each interface freedom to evolve without multiplying the cost of every future feature.

---

# Technologies

I treat technologies as tools rather than goals.

I believe choosing the right tool and language for a problem is one of the most important engineering decisions. The right choice depends on the constraints: team familiarity, operational complexity, performance, ecosystem, and the product's future needs. AI has made it much easier to prototype and compare different approaches before committing, but it has not removed the need for engineering judgment.

Current production stack:

- Languages and frameworks: Go, TypeScript / Node.js, NestJS
- Infrastructure and networking: AWS, Hetzner, Cloudflare, NATS
- Data systems: MySQL, ClickHouse, ScyllaDB
- Engineering tools: Claude Code, Devin, Codex, Linear, GitHub

Other tools I use regularly:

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
