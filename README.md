<p><img src="assets/banner.svg" width="100%" alt="Daniil Oleinic, C# and .NET backend developer" /></p>

Third-year Software Engineering student at ITMO University. I build backend services and developer tools on .NET. I enjoy exploring how things work, finding useful problems to solve, and turning ideas into practical projects.

**Open to backend internships in Saint Petersburg or remote.** [Email me](mailto:dnloeinik@gmail.com)

<p>
  <img src="assets/stack-csharp.svg" height="32" alt="C#" />
  <img src="assets/stack-net.svg" height="32" alt=".NET" />
  <img src="assets/stack-grpc.svg" height="32" alt="gRPC" />
  <img src="assets/stack-postgresql.svg" height="32" alt="PostgreSQL" />
  <img src="assets/stack-redis.svg" height="32" alt="Redis" />
  <img src="assets/stack-apache-kafka.svg" height="32" alt="Apache Kafka" />
  <img src="assets/stack-docker.svg" height="32" alt="Docker" />
</p>

## Selected projects

<a href="https://github.com/danieloileinik/fault-sweep"><img src="assets/fault-sweep.svg" width="380" align="right" alt="Example sweep: 5 of 7 scenarios failed, 150 points instead of the expected 125" /></a>

### [FaultSweep](https://github.com/danieloileinik/fault-sweep)

A fluent API library for idempotency testing of .NET handlers. It injects crashes at every database and broker effect, redelivers and duplicates requests, and checks that the final state matches a clean single delivery.

- Adapters for PostgreSQL, Redis, Kafka, MongoDB, and HTTP; runs MediatR handlers too.
- Compact failure reports, scenario replay, and generated xUnit regression tests.

<sub>C#, .NET 11, PostgreSQL, Redis, Kafka, MongoDB, xUnit</sub>

<br clear="all" />

<a href="https://github.com/danieloileinik/workflow-scheduler"><img src="assets/workflow-scheduler.svg" width="380" align="right" alt="Shipping fails, so the scheduler refunds the payment and releases the stock" /></a>

### [Workflow Scheduler](https://github.com/danieloileinik/workflow-scheduler)

A business-process orchestrator that coordinates steps across services: sends commands, waits for external events, retries failures, and runs compensating actions.

- Client and Worker SDKs, plus a runnable order-processing demo.
- Unit, integration, and end-to-end tests; k6 workloads for load testing.

<sub>C#, .NET 10, gRPC, PostgreSQL, Kafka, Redis, Testcontainers, k6</sub>

<br clear="all" />

<a href="https://github.com/danieloileinik/grpc-safety-analyzers"><img src="assets/grpc-safety-analyzers.svg" width="380" align="right" alt="GRPC001 warns that a call has no deadline, and the fix adds one" /></a>

### [gRPC Safety Analyzers](https://github.com/danieloileinik/grpc-safety-analyzers)

A Roslyn analyzer that catches gRPC call-safety issues while you type and build, before running the application.

- 21 rules, 16 of them with an automatic IDE fix: missing deadlines, lost cancellation, leaked streams, and unsafe retry policies.
- Supports generated clients and code-first contracts; adds no runtime dependency.

<sub>C#, Roslyn, gRPC, Protocol Buffers</sub>

<br clear="all" />

<a href="https://github.com/danieloileinik/conversion-reporter"><img src="assets/conversion-reporter.svg" width="380" align="right" alt="100 views and 10 payments give a ratio of 10.0" /></a>

### [Conversion Reporter](https://github.com/danieloileinik/conversion-reporter)

An event-driven service that records views and payments, calculates report ratios in PostgreSQL, and serves reports over gRPC.

- Kafka commands, Redis caching, and idempotent command processing.
- Transactional outbox for publishing events, with delivery retries and configurable quarantine.

<sub>C#, .NET 10, gRPC, PostgreSQL, Kafka, Redis</sub>

<br clear="all" />
