# Java 21 Cafe Order: JDBC/MySQL and Virtual Threads

A cafe order management project that moves CRUD from an in-memory collection to MySQL and uses Java 21 virtual threads to trace concurrent order tasks and I/O waiting.

**[Final Presentation (English PDF)](docs/presentation/java21-cafe-order-final-report-en.pdf)** · **[Download PowerPoint](docs/presentation/java21-cafe-order-final-report-en.pptx)** · **[Virtual Threads — Learn More](docs/presentation/java21-virtual-threads-explained.pdf)**

## Virtual threads, explained with a kitchen

Think of a **virtual thread as an order ticket** and a **carrier thread as a chef**. The JVM scheduler assigns runnable tickets to carriers. For supported blocking I/O, a waiting virtual thread can unmount so its carrier can work on another task.

![Stack, heap, and virtual threads explained with a kitchen analogy](assets/virtual-threads/kitchen-analogy-en.png)

*From slide 9 of the final report, translated and rebuilt in English.*

## Platform threads vs. virtual threads

A blocked platform thread remains occupied while waiting for the database. Virtual threads let the JVM represent many waiting tasks with fewer carrier threads, storing their suspended stack state in heap memory.

![Platform threads compared with Java 21 virtual threads](assets/virtual-threads/platform-vs-virtual-en.png)

*From slide 10 of the final report, translated and rebuilt in English.*

Virtual threads help manage concurrent waiting. Database throughput and connection limits still constrain the system. In Java 21, pinning can also prevent a virtual thread from unmounting, including in some synchronized or native operations.

## What the experiment recorded

The experiment runs multiple order tasks and records thread identity, order ID, wait boundaries, and completion time. The final report shows five tasks:

| Task | Waiting (ms) | Processing (ms) | Total (ms) |
| --- | ---: | ---: | ---: |
| 1 | 2,350 | 62 | 2,412 |
| 2 | 2,428 | 62 | 2,490 |
| 3 | 2,490 | 63 | 2,553 |
| 4 | 2,569 | 62 | 2,631 |
| 5 | 2,631 | 62 | 2,693 |

Waiting accounts for **97.4–97.7% of each task's elapsed time** and **97.6% of the aggregate task time**. These observations illustrate an I/O-waiting workload. They do not measure a throughput improvement over a platform-thread baseline.

![Recorded waiting and processing times for five order tasks](assets/virtual-threads/experiment-results-en.png)

The report's 10,000-request / 200-thread / approximately 110-second example is a separate scaling assumption, not a measured comparison. The six-page [Virtual Threads — Learn More](docs/presentation/java21-virtual-threads-explained.pdf) excerpt includes the concepts, comparison, experiment setup, results, and scaling interpretation.

## Spring Boot Development Series

Related public projects, from Java/JDBC foundations to Spring Boot APIs, observability, and applied AI backends. The table also includes the Python companion and async-refactor design. Every project link opens its `main` branch.

| Focus | Project | What it covers |
| --- | --- | --- |
| **Java 21 foundation · this project** | **[Cafe Order: JDBC/MySQL and Virtual Threads](https://github.com/ai-agent-orchestrator/java21-cafe-order-virtual-thread/tree/main)** | Order persistence, foreign keys, JDBC CRUD, and virtual-thread execution traces. The concepts and measured results are the main explanation above. |
| JSON request/response | [Spring Boot JSON RequestBody Practice](https://github.com/ai-agent-orchestrator/spring-boot-json-requestbody-practice/tree/main) | JSON-to-record DTO mapping, validation, controller/service separation, and virtual-thread request handling. |
| Error contracts | [Spring Boot API Error Contract Practice](https://github.com/ai-agent-orchestrator/spring-boot-api-error-contract-practice/tree/main) | Predictable JSON errors for validation, business rules, and external API failures, with error codes and trace IDs. |
| Monitoring foundations | [Spring Boot REST API Monitoring Practice](https://github.com/ai-agent-orchestrator/spring-boot-rest-api-monitoring-practice/tree/main) | Actuator health and metrics, Micrometer counters/timers, Prometheus collection, and the Grafana/alerting workflow. |
| JPA N+1 experiment | [Spring Boot JPA N+1 Observability Practice](https://github.com/ai-agent-orchestrator/spring-boot-api-observability-practice/tree/main) | Compare lazy loading with fetch join using Postman, SQL logs, and Prometheus SQL-count metrics. |
| Integrated security observability | [AI Agent Security Observability Lab](https://github.com/ai-agent-orchestrator/ai-agent-security-observability-lab/tree/main) | Extend monitoring into agent behavior metrics, combined risk patterns, and a guardrail-ready policy checker. |
| Spring Boot + React integration | [Legal Procedure Viewer Assignment](https://github.com/ai-agent-orchestrator/legal-procedure-viewer-assignment/tree/main) | Legal reference APIs, a React viewer, loading/error states, JWT access rules, and Postman contracts. |
| Applied AI backend | [Legal AI Intake System](https://github.com/ai-agent-orchestrator/legal-ai-intake-system/tree/main) | Legal intake workflows with layered security, staged cost accounting, failure handling, and an operator dashboard. |
| Python companion | [Legal Intake FastAPI Lab](https://github.com/ai-agent-orchestrator/legal-intake-fastapi-lab/tree/main) | FastAPI intake, security actions, and legal marketing workflows alongside the Spring-based project series. |
| Async refactor · design and study notes | [Spring Boot Virtual Threads + FastAPI asyncio](https://github.com/ai-agent-orchestrator/spring-fastapi-async-refactor/tree/main) | Refactor plans and phase specifications for virtual threads, asyncio, timeouts, concurrency limits, and before/after comparisons. This repository documents the design rather than a completed implementation. |

## Project details and full report

The remaining slides cover GitHub Flow, responsibilities, implementation steps, CRUD results, JDBC setup, ERD / foreign keys, storage migration, and future development.

- [Full English presentation — 19 slides (PDF)](docs/presentation/java21-cafe-order-final-report-en.pdf)
- [Editable English PowerPoint](docs/presentation/java21-cafe-order-final-report-en.pptx)
- [Original project documentation, CRUD, and Java design (Korean)](README.ko.md)
- [Project design explanation](DESIGN_EXPLANATION.md)
- [AI development lessons (English)](AI_DEVELOPMENT_LESSONS_EN.md)
- [Database and project documents](docs/)

**Stack:** Java 21, JDBC, MySQL, Gradle. Spring Boot and connection pooling are future extensions described in the report.

The English report preserves the original execution screenshots as evidence. Their console and IDE text remains in Korean, with English explanations alongside them.
