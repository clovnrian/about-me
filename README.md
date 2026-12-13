# Miroslav Babjak

I build backend systems, developer tools, and engineering teams.

I have 15+ years of software engineering experience, primarily in commercial SaaS. I'm Head of Development at Itrinity and CTO and Engineering Manager at UptimeRobot, where I still design systems and write production code.

A growing part of my work is improving how engineers build software. I develop tools that let teams work on multiple features in parallel, verify AI-generated changes, and focus human review on higher-risk work.

I have spent several years working remotely from Slovakia with distributed, asynchronous teams.

[GitHub](https://github.com/clovnrian) · [LinkedIn](https://www.linkedin.com/in/miroslav-babjak-90047790)

---

# Engineering impact

At UptimeRobot, I work on a SaaS platform that supports millions of monitors. Alongside building and maintaining production systems, I help the team improve how it plans, implements, reviews, and delivers changes.

Between Q1 and Q3 2026, we recorded the following changes in our team delivery metrics:

- **49% higher PR throughput per engineer per week.**
- **90% more merged pull requests.**
- **114% more completed issues.**
- **42% lower share of PRs without linked issues.**
- **25% lower team-review rate.**

These are relative changes across the team. PR and issue counts use quarterly totals; normalized throughput and rates use monthly averages. They describe delivery volume, traceability, and review participation. I track feedback time and quality separately, and I don't attribute these changes to any single tool or initiative.

---

# Engineering productivity and AI

I use AI coding agents daily, but my interest goes beyond my own productivity. I spend a significant part of my engineering time building tooling that helps other developers work independently, verify their work, and spend less time on repetitive tasks.

## TriagePilot: risk-based code review

**Creator and developer.** [View the source-available project on GitHub](https://github.com/TriagePilot/triage-pilot).

As the team began producing more code with AI assistance, human review became a potential delivery bottleneck. A small, routine change and a complex change to a critical system do not need the same review process.

I built TriagePilot, a self-hosted GitHub App that classifies pull requests using deterministic risk scoring. Its rules consider the size of changes, affected paths, dependency changes, and database migrations. Each decision is explainable, so engineers can inspect the factors that contributed to its risk classification.

The result determines the required number of human approvals. When reviewers are needed, the application considers code ownership, availability, and workload. A dedicated GitHub status check enforces the review policy, while existing CI and AI review checks remain independent.

Before enforcing a policy, teams can use shadow mode to inspect routing decisions without modifying pull requests.

We have deployed TriagePilot in our engineering team. It allows eligible lower-risk changes to proceed with AI review and the existing automated checks, while reserving human review capacity for changes that warrant more attention.

## AI Workflow 2.0: from specification to verified changes

**Primary developer.** I use the workflow in my own development, several colleagues also use it, and teammates contribute improvements.

AI coding agents are good at implementing a well-defined task. Coordinating changes across repositories, maintaining independent test evidence, and knowing when to stop for a human decision require a more structured approach.

I developed a TypeScript workflow driver around specialized Claude Code agents. It takes an approved specification through implementation, verification, review, and draft pull request creation across independently versioned repositories.

The workflow separates model-driven work from deterministic orchestration:

- Agents handle planning, technical decisions, test authoring, implementation, and review within defined responsibilities.
- The driver controls phase ordering, validates structured outputs, and executes quality gates.
- Human checkpoints and escalation rules handle decisions that need engineering judgment.

One of the important design decisions is to keep test authoring independent of implementation. Role-specific tool permissions and write guards restrict which files an agent can modify. Review runs through separate correctness, operability, and adversarial passes.

Execution is resumable. A journal records completed work, and change-scoped evidence hashes help identify which checks need to run again after a modification. Fixing an issue should not require rerunning every unrelated phase, but outdated verification should not silently remain valid.

The driver also handles dependency-ordered draft PR stacks and review-feedback fixes. It refreshes affected checks before pushing a fix and can roll back a failed verification round.

I am continuing to develop this system with an emphasis on the reliability of its decisions, especially when an agent produces incomplete evidence or a change invalidates an earlier result.

## Local development platform: working on multiple features in parallel

**My role:** I built the foundational workbench and worktree tooling and co-developed the environment with teammates.

Our application spans independently versioned services written in different languages. Switching branches across those repositories and restarting a shared application stack makes it difficult to work on multiple changes at the same time.

I built a persistent Docker Compose and Dev Container workbench with DevPod support. It provides a common toolchain for Go, Node.js, and PHP development. Application services can start, stop, and hot-reload independently of the editor environment.

I also built a Git worktree CLI that associates an individual feature workspace with the service branches it needs. It reuses canonical Git clones, assigns collision-checked host ports, and gives each workspace its own Compose project identity. Common commands handle dependency installation, configuration, and migrations.

There are two infrastructure modes:

- Shared databases and brokers for changes that can safely use existing state.
- Dedicated infrastructure for migrations and concurrent integration tests that need isolated state.

The shared mode reduces local resource consumption; the dedicated mode trades additional resources for state isolation. Both let developers keep their current workspace intact while starting work on another feature.

This is particularly useful when working with multiple AI coding sessions, each with its own checkout and development environment. The platform is designed for trusted local development; worktree separation is not a security sandbox.

## Evaluating AI development workflows

**My role:** I developed the evaluation framework.

I wanted a way to evaluate changes to the AI workflow itself using more than successful demos.

The framework runs repeatable tasks in isolated Git and development environments. Independent behavioral tests evaluate the resulting implementation, and reference and null baselines help validate the evaluation process. Task-level regression checks allow different versions of the workflow to be compared.

I evaluate correctness, autonomy, recovery, and repeatability separately. A run that produces correct code after human intervention is different from one that completes autonomously.

The framework has been exercised on benchmark tasks. These evaluations help guide development of the workflow; they are not a measure of production-wide team productivity.

## Automated quality gates and CI

I work on making engineering standards executable and consistent between local development and CI.

For a Go service, I replaced SonarCloud with full-repository linting, diff-scoped quality rules, vulnerability scanning, and mandatory coverage validation. The local Make targets and CI use consistent checks, including validation that coverage artifacts contain actual measurements.

I also built a Go AST mutation runner that tests changed lines and produces structured results. The AI workflow consumes mutation reports across Go, JavaScript, and PHP where supported. I added feature-flag verification that checks both enabled and disabled behavior, including whether the assertions can distinguish between the two states.

For pull request review, I built reusable GitHub Actions workflows that adjust AI review depth according to risk. Repository-specific guidance supplies context, and a separate posting job validates structured findings against the current PR head.

Shared tooling is another part of this work. I contribute to versioned Claude Code and Cursor plugins and team skills, including local pre-push review and integrations with project management and engineering tools.

---

# Backend and distributed systems

I have spent most of my career designing, implementing, and operating backend systems for SaaS products. The following projects illustrate how I approach architecture, particularly when the original solution stops meeting the needs of the product.

## Evolving UptimeRobot's monitoring core

### Context

UptimeRobot's monitoring infrastructure has to schedule checks, execute them from multiple locations, and process their results at scale. The original implementation was a single Node.js application, with each process responsible for a static range of monitors.

That made it difficult to distribute load dynamically and support monitoring from multiple locations.

### My role and decisions

I designed the architecture, built prototypes, and implemented the early phases. As the team grew, colleagues took over more of the implementation while I continued to guide the architecture.

The first version of the new architecture separated scheduling, checking, and result processing into components connected through queues. This improved the separation of responsibilities, but prototypes and production experience showed that a queue-first design was a poor fit for the scheduling requirements and operational model.

We changed direction instead of continuing to optimize the same abstraction. I evaluated alternative queueing, messaging, and implementation approaches, taking operational visibility and failure behavior into account alongside throughput.

Performance-sensitive checking work moved toward Go. I kept the checker focused on executing checks, with scheduling and product-specific state outside it.

### Outcome

The architecture lets scheduling, checking, and result processing scale and evolve independently. It also provides a path for supporting new locations and check types without turning the checker into another large application.

An important lesson from this work was the value of a predictable capacity model. I would rather choose an architecture the team can operate and measure confidently than one that wins a benchmark but makes failures difficult to understand.

## Designing response-time storage for long-term history

### Context

Customers need detailed response-time data for recent checks and useful historical views over a much longer period. The earlier storage design used separate paths for recent and historical data, complicating the read path and data lifecycle.

### My role and decisions

I designed and implemented a replacement around customer access patterns. Recent data needed greater detail and low-latency access; older data could be progressively summarized.

Instead of introducing a separate pipeline, I reused the existing request-event stream. ClickHouse became the shared analytical store for request logs and response-time data.

As data ages, it moves through progressively coarser aggregates. The query layer selects the representation appropriate to the requested time range.

### Outcome

The design simplifies storage and queries, keeps recent views responsive, and makes long-term retention more predictable. It also reduces the number of independent data paths the team needs to maintain.

## Building shared backend capabilities for multiple interfaces

### Context

When we migrated the product dashboard from a legacy PHP application to React, the new frontend needed an internal API. The same product capabilities would later be exposed through a public API, an MCP interface, and internal scheduled jobs.

Implementing business logic independently for each interface would have made feature development and maintenance more expensive.

### My role and decisions

I designed and implemented the first version of the internal API. I then designed the integration approach for the public API and helped establish the shared application layer used by MCP and scheduled jobs.

Using Domain-Driven Design and CQRS, I separated business capabilities from the interfaces that expose them. Commands and queries express application operations explicitly. Each interface keeps its own contract, authentication, and validation, with shared application flows handling the underlying business operations.

### Outcome

The React application, public API, MCP tools, and internal automation can evolve independently at their boundaries while reusing the underlying capabilities. New product behavior can be implemented once and exposed through the relevant interfaces.

---

# Engineering leadership

## Current responsibilities

At UptimeRobot, I lead technical direction, work with the product team on specifications and architecture, and remain involved in implementation. My role covers production systems, developer tooling, engineering standards, and the delivery process.

As Head of Development at Itrinity, I coordinate CTOs and engineering managers across the SaaS portfolio, helping align technical direction and engineering practices. Across Itrinity and UptimeRobot, I work with engineers and managers in several countries.

My responsibilities include hiring, onboarding, one-to-ones, career development, team structure, planning, and incident management.

## How I manage

I manage through context, trust, and clear ownership. My goal is to help engineers develop the judgment to make good decisions without waiting for me.

I expect engineers to understand a problem from the product and customer perspectives. They should question requirements when the proposed solution is impractical and participate in finding a better alternative.

When an engineer writes a technical specification, I review it and explain the reasoning behind my feedback. I expect the same critical review of specifications I write myself. Over time, this helps the team develop technical judgment and take ownership of decisions.

For remote teams, written communication is essential. I keep decisions and their context alongside the relevant project or task, where they can be understood by teammates working at different times. I use meetings when the conversation benefits from being synchronous.

When delivery slows down, I first look for unclear priorities, missing context, process friction, or system problems. Building a more self-sufficient team often means changing how the work is organized.

---

# Engineering philosophy

I enjoy solving difficult problems by questioning assumptions, building prototypes, and measuring the results. Some of my best engineering decisions came from abandoning my original design after evidence showed it wasn't the right one.

A few principles guide my work:

- Understand the customer's problem before choosing the technology.
- Prototype and measure when an architectural decision depends on uncertain assumptions.
- Prefer solutions that engineers can operate, debug, and evolve.
- Build observability into systems early.
- Ship incrementally and use feedback to guide subsequent work.

I apply the same approach to AI development tools. Models are useful for exploring alternatives and implementing changes; tests, executable checks, and engineering judgment remain central to how I evaluate the results.

---

# Career

## Itrinity

**Head of Development (2025–present); Engineer (2019–2025)**

Itrinity is a SaaS incubator that acquires early-stage products and helps them scale. I work across its portfolio, combining engineering leadership with hands-on development.

### UptimeRobot

**CTO / Engineering Manager (2023–present); Lead Backend Developer (2020–2023)**

I joined as a backend developer and took over technical ownership from the founder. I have led infrastructure and application improvements, designed and implemented backend services and APIs, grown the engineering team, and introduced engineering productivity tooling.

### EmailListVerify

**Software Developer (2019–2020)**

After its acquisition, I worked on the product's technical foundation, verification quality, scalability, and feature delivery.

## Sygic

**PHP Developer (2015–2019)**

I developed and maintained the e-shop, licensing and authentication services, and internal applications for a GPS navigation company.

# Technologies

I choose tools based on the problem, operational constraints, team familiarity, and the cost of maintaining the solution.

- **Backend:** Go, TypeScript, Node.js, NestJS, SQL, REST APIs, event-driven architecture.
- **Data and messaging:** PostgreSQL, MySQL, ClickHouse, ScyllaDB, NATS, RabbitMQ, Redis.
- **Infrastructure:** AWS, Hetzner, Cloudflare, Docker, Docker Compose, Dev Containers, DevPod, Terraform.
- **Developer tooling and delivery:** Git worktrees, GitHub Apps, GitHub Actions, GitHub CLI, Make, Task, Linear, CodeRabbit.
- **AI-assisted engineering:** Claude Code, Codex, MCP, custom agents, hooks, skills, and workflow evaluation.
- **Testing and quality:** Go test/race, Playwright, Stryker, golangci-lint, govulncheck, mutation testing, OpenTelemetry.

Earlier work includes PHP, React, WordPress, Jira, and Confluence. I have also explored Kafka, Elixir, Python, and Rust through prototypes.

# Education

- Slovak University of Technology in Bratislava (2012–2015)
- Brno University of Technology (2009–2012)

---

# Public projects and interests

[TriagePilot](https://github.com/TriagePilot/triage-pilot) is a source-available project where you can explore my work on risk-based review and reviewer routing.

I'm interested in distributed systems, developer experience, AI-assisted software engineering, and building teams that can operate with a high degree of autonomy. I want to share more of my experience through technical writing, public projects, and conversations with other engineers.

I'm based in Slovakia and work fully remotely. If you're interested in discussing engineering problems, developer tooling, or potential collaboration, you can reach me on [LinkedIn](https://www.linkedin.com/in/miroslav-babjak-90047790) or explore my [GitHub profile](https://github.com/clovnrian).
