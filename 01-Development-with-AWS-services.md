# 1. Develop code for applications hosted on AWS

## 1.1 Architectural patterns
## 1.2 Stateful and stateless
## 1.3 Tightly coupled and loosely coupled components
## 1.4 Synchronous and asynchronous patterns
## 1.5 Creating fault-tolerant and resilient applications in a programming language
## 1.6 Create, extend, and maintain APIs
## 1.7 Unit tests in development environments
## 1.8 Code to use messaging system services
## 1.9 Code that interacts with AWS services using AWS APIs and SDKs
## 1.10 Manage streaming data using AWS services
## 1.11 Amazon Q Developer
## 1.12 Amazon EventBridge
## 1.13 Resilient application code for integrations with third-party services

# 2. Develop code for AWS Lambda

## 2.1 Accessing private resources in VPCs using Lambda code
## 2.2 Configuring Lambda functions by defining variables and environment parameters
## 2.3 Processing the lifecycle of events and errors using code
## 2.4 Write and run test code using AWS tools and services
## 2.5 Integrate Lambda functions with AWS services
## 2.6 Tuning Lambda functions for optimal performance
## 2.7 Use Lambda functions to process and transform data in near real-time

# 3. Use data stores in application development

## 3.1 High cardinality partition keys for balanced partition access
## 3.2 diferenças entre as operações de consulta e varredura
## 3.3 Database consistency models
## 3.4 Defining Amazon DynamoDB keys and indexing
## 3.5 Serializing and deserializing data to provide persistence to a data store
## 3.6 Use, manage, and maintain data stores
## 3.7 Manage data lifecycles
## 3.8 Data caching services
## 3.9 Specialized data storage based on access patterns

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Develop code for applications hosted on AWS

## 1.1 Architectural patterns

### Why This Matters
Architectural patterns are reusable solutions to common design problems when building cloud applications. The AWS Developer exam expects you to recognize which pattern fits a given scenario and know the AWS services that implement it.

---

### Monolithic Architecture

**Definition:** The entire application (UI, business logic, data access) is built and deployed as a single unit.

- **Pros:** Simple to develop, test, and deploy early on; easier debugging (single codebase).
- **Cons:** Hard to scale individual components, one bug can bring down the whole app, slow deployments as the app grows, technology lock-in.
- **AWS fit:** Often deployed on EC2 or Elastic Beanstalk as a single application.

---

### Microservices Architecture

**Definition:** The application is broken into small, independent services, each responsible for a single business capability, communicating over the network (usually via APIs or messaging).

- **Pros:** Independent deployment and scaling, teams can use different languages/tech, fault isolation (one service failing doesn't necessarily crash others).
- **Cons:** Increased operational complexity, network latency between services, distributed data consistency challenges, requires strong monitoring/tracing.
- **AWS services:** ECS, EKS, Lambda, API Gateway, App Mesh, X-Ray (tracing), ECR (container registry).

---

### Event-Driven Architecture

**Definition:** Components communicate by producing and consuming events rather than direct calls. Producers don't need to know who consumes the event.

- **Patterns:**
  - **Pub/Sub** — one event, many subscribers (SNS, EventBridge).
  - **Event streaming** — ordered, replayable event logs (Kinesis, MSK).
  - **Queue-based load leveling** — smooths bursty traffic (SQS).
- **Pros:** Loose coupling, scalability, resilience to spikes.
- **Cons:** Harder to trace a request end-to-end, eventual consistency, debugging complexity.
- **AWS services:** EventBridge, SNS, SQS, Kinesis, Lambda (as event consumer).

---

### Serverless Architecture

**Definition:** Application logic runs in managed, ephemeral compute (functions) without provisioning or managing servers; you pay per invocation/execution time.

- **Pros:** No server management, automatic scaling (including to zero), pay-per-use billing.
- **Cons:** Cold starts, execution time limits, vendor lock-in, harder local testing/debugging.
- **AWS services:** Lambda, API Gateway, DynamoDB, Step Functions, Fargate (serverless containers), S3 (event triggers).

---

### Layered (N-tier) Architecture

**Definition:** The application is divided into logical layers — typically presentation, application/business logic, and data — each layer only interacts with the layer directly below/above it.

- **Pros:** Clear separation of concerns, easier to reason about and test layers independently.
- **Cons:** Can introduce latency (calls pass through layers), risk of becoming a "layered monolith" if not deployed independently.
- **AWS fit:** Web tier (ALB + EC2/ECS), app tier, data tier (RDS/DynamoDB), often across multiple Availability Zones/subnets.

---

### Service-Oriented Architecture (SOA)

**Definition:** A predecessor to microservices — services are larger-grained, often share a common communication layer (like an Enterprise Service Bus), and may share databases.

- **Difference from microservices:** SOA services tend to be coarser-grained and more centrally governed; microservices favor decentralized data ownership and smaller service boundaries.

---

### Choreography vs. Orchestration (within Microservices/Event-Driven)

| Pattern | Description | AWS Services |
|---|---|---|
| **Orchestration** | A central controller directs the workflow, calling services in sequence and managing state. | Step Functions |
| **Choreography** | Each service reacts to events independently; no central controller. | EventBridge, SNS, SQS |

- **Orchestration** is easier to monitor/debug (single source of workflow truth) but creates a central dependency.
- **Choreography** is more decoupled and scalable but harder to trace/debug as complexity grows.


## 1.2 Stateful and stateless

### Why This Matters
Whether an application (or a component of it) is stateful or stateless drives major decisions about scaling, fault tolerance, session handling, and which AWS services to use. The exam frequently tests whether you can identify which approach fits a scenario and how to convert a stateful design into a scalable stateless one.

---

### Stateless Applications

**Definition:** The server does not retain any client/session data between requests. Each request contains all the information needed to process it, and any server instance can handle any request.

- **Characteristics:**
  - No local/in-memory session data tied to a specific server.
  - Any request can be routed to any instance behind a load balancer.
  - Easy to scale horizontally — just add more identical instances.
- **Pros:**
  - Simplifies scaling (auto scaling groups can add/remove instances freely).
  - Improves fault tolerance (any instance failing doesn't lose session state).
  - Easier to deploy behind a load balancer with no "sticky" requirements.
- **Cons:**
  - Client or an external store must carry state (extra network calls, and more design work).
- **AWS services/patterns:**
  - **Lambda** functions are inherently stateless between invocations.
  - **ECS/EKS tasks** designed to be stateless, with state pushed to DynamoDB, RDS, or ElastiCache.
  - **API Gateway + Lambda** — classic stateless serverless API pattern.
  - Session data stored externally: **DynamoDB**, **ElastiCache (Redis/Memcached)**, or client-side (JWT tokens, cookies).

---

### Stateful Applications

**Definition:** The server retains session or application state (e.g., in memory or on local disk) between requests, and typically expects the same server to service subsequent requests from the same client.

- **Characteristics:**
  - Requires "sticky sessions" (session affinity) if load balanced, so the same client keeps hitting the same instance.
  - State can include user session data, in-memory caches, uploaded files on local disk, WebSocket connections.
- **Pros:**
  - Simpler in-memory logic for legacy apps (no need to externalize state).
  - Can be lower-latency (no round trip to an external store) if state stays local.
- **Cons:**
  - Harder to scale — new instances don't have existing state.
  - A single instance failure can lose in-flight session state (unless replicated).
  - Complicates blue/green deployments and auto scaling.
- **AWS services/patterns:**
  - **EC2** instances running traditional applications with local session state.
  - **ALB with sticky sessions** (session affinity via cookies) to keep a client bound to one target.
  - **EFS** — shared, persistent file storage mountable across multiple EC2/ECS instances, useful for converting file-based state into shared state.

---

### Moving from Stateful to Stateless (Common Exam Scenario)

A very common exam pattern: "How do you make this legacy stateful app scale horizontally?"

| Stateful Element | Stateless Solution on AWS |
|---|---|
| In-memory user sessions | Store sessions in **ElastiCache (Redis)** or **DynamoDB** |
| Uploaded files on local disk | Store in **S3** (or shared **EFS** if file-system access is required) |
| Sticky load balancer sessions | Externalize session token/state so any instance can serve any request |
| In-memory cache of frequently used data | **ElastiCache** as a shared cache layer |
| Local temp/working files needed across instances | **EFS** for POSIX-compliant shared storage |

**Key exam takeaway:** Externalizing state (to DynamoDB, ElastiCache, S3, or EFS) is the standard way to transform a stateful app into a stateless, horizontally scalable one.

---

### Session Management Options Compared

| Option | Latency | Durability | Use Case |
|---|---|---|---|
| **Sticky sessions (ALB)** | Low | Tied to instance lifecycle | Quick fix, not ideal for scaling/fault tolerance |
| **ElastiCache (Redis/Memcached)** | Very low | In-memory, optionally persisted (Redis) | High-performance shared session store |
| **DynamoDB** | Low | Durable, replicated | Scalable, durable session/state storage |
| **S3** | Higher | Very durable | Large objects, files, not ideal for fast-changing session data |

---

### Stateless Doesn't Mean "No State Anywhere"

It's a common misconception that stateless architectures have no state at all. In reality, state still exists — it's just **externalized** from the compute layer into a dedicated, shared, durable service (database, cache, or storage) rather than kept in the memory/disk of the instance handling the request.


## 1.3 Tightly coupled and loosely coupled components

### Why This Matters

Coupling describes how much one component depends on the internal details, availability, or timing of another. The exam expects you to recognize tightly coupled designs, understand why they're risky at scale, and know which AWS services decouple components.

---

### Tightly Coupled Components

**Definition:** Components are directly dependent on each other — usually through direct, synchronous calls — such that a change or failure in one component directly and immediately affects the other.

- **Characteristics:**
  - Direct API calls or function calls between components.
  - Components often need to know each other's location/endpoint and be available at the same time.
  - Failure or slowness in one component cascades to others.
- **Pros:**
  - Simpler to reason about for small systems (direct call, direct response).
  - Lower latency for simple request/response.
- **Cons:**
  - **Cascading failures** — if Service B goes down, Service A fails too.
  - Harder to scale components independently.
  - Harder to deploy/update one component without affecting others.
  - Tight temporal coupling — both components must be up and healthy at the same time.
- **Example:** A web server calling another service synchronously via HTTP and blocking until it responds, with no retry/circuit breaker/queue in between.

---

### Loosely Coupled Components

**Definition:** Components interact through well-defined interfaces or intermediaries (queues, event buses, APIs) without needing direct knowledge of each other's internal implementation, location, or availability at the exact same moment.

- **Characteristics:**
  - Communication often goes through a **buffer/intermediary** (queue, topic, event bus) rather than direct calls.
  - Components can be updated, scaled, or replaced independently.
  - Failure in one component doesn't necessarily bring down others (it may only cause delayed processing).
- **Pros:**
  - Improved fault tolerance and resilience.
  - Independent scaling of producers and consumers.
  - Easier to deploy changes to one component without breaking others.
  - Enables asynchronous processing and load leveling.
- **Cons:**
  - More operational complexity (extra infrastructure: queues, event buses).
  - Eventual consistency — the receiving side may process a bit later, not instantly.
  - Harder to trace a single request across components (needs tools like X-Ray).

---

### Key AWS Services That Enable Loose Coupling

| Service | Role |
|---|---|
| **SQS** | Buffers messages between producer and consumer; consumer pulls messages at its own pace. |
| **SNS** | Pub/Sub — one message fanned out to multiple independent subscribers. |
| **EventBridge** | Central event bus for routing events between decoupled producers and consumers, including third-party SaaS. |
| **Kinesis** | Streams data to multiple independent consumers, each processing at its own pace. |
| **Step Functions** | Orchestrates independent components/services as workflow steps, tracking state centrally rather than components calling each other directly. |
| **Application Load Balancer (ALB)** | Decouples clients from specific backend instances — clients only know the load balancer's endpoint. |
| **API Gateway** | Decouples clients from backend implementation (Lambda, EC2, container) behind a stable API contract. |

---

### Patterns for Reducing Tight Coupling

- **Queue-based load leveling** — put an SQS queue between a producer and a slower consumer, so spikes in traffic don't overwhelm the consumer or cause failures. The producer doesn't need the consumer to be immediately available.
- **Publish/Subscribe (fan-out)** — use SNS (or EventBridge) so a producer publishes once and multiple independent consumers each get a copy, without the producer knowing who's listening.
- **Circuit breaker pattern** — when a dependent service starts failing, stop calling it directly for a period and fail fast/fallback, preventing cascading failures (often implemented in application code, sometimes paired with App Mesh).
- **Dead-letter queues (DLQ)** — isolate/reprocess failed messages instead of blocking the whole pipeline, preserving loose coupling even during partial failures.
- **Service discovery** — instead of hardcoding an IP/endpoint, use something like AWS Cloud Map or ALB DNS names so components can find each other dynamically without a rebuild.

---

### Comparison Table

| Aspect | Tightly Coupled | Loosely Coupled |
|---|---|---|
| Communication | Direct, synchronous calls | Via queue/event bus/API, often asynchronous |
| Failure impact | Cascading failures | Isolated, contained failures |
| Scaling | Must scale together | Can scale independently |
| Deployment | Coordinated deployments needed | Independent deployments |
| Latency | Lower (direct call) | Slightly higher (extra hop through intermediary) |
| Example AWS setup | EC2 calling another EC2 directly via HTTP with no queue | Producer → SQS → Consumer, or Producer → SNS → multiple subscribers |


## 1.4 Synchronous and asynchronous patterns

### Why This Matters
Choosing between synchronous and asynchronous communication affects latency, scalability, resilience, and user experience. The exam tests whether you can pick the right pattern for a scenario and know which AWS services support each.

---

### Synchronous Patterns

**Definition:** The caller sends a request and blocks/waits until it receives a response before continuing.

- **Characteristics:**
  - Immediate response required.
  - Caller and callee must both be available at the same time.
  - Simple request → response model.
- **Pros:**
  - Simple to implement and reason about.
  - Immediate feedback to the caller (success/failure known right away).
  - Natural fit when the caller genuinely needs the result before proceeding.
- **Cons:**
  - Caller is blocked while waiting — can hurt performance/UX under latency or failure.
  - Tightly coupled in time — both sides must be healthy and available simultaneously.
  - Failures propagate immediately to the caller; no natural buffering for spikes.
- **AWS examples:**
  - **API Gateway (REST/HTTP API) → Lambda**, returning a response directly to the client.
  - **ALB → EC2/ECS**, standard HTTP request/response.
  - **RDS queries** — the application waits for the database to return results.
  - **Direct SDK calls**, e.g., `dynamodb.getItem()` waiting for a response.

---

### Asynchronous Patterns

**Definition:** The caller sends a request/message and continues without waiting for the work to complete. Processing happens independently, often via a queue, event, or workflow, and results (if needed) are delivered later.

- **Characteristics:**
  - Caller doesn't block; it can immediately move on or acknowledge receipt.
  - Often involves an intermediary (queue, event bus, stream) between producer and consumer.
  - Consumer(s) process at their own pace.
- **Pros:**
  - Improves responsiveness for the caller (fast acknowledgment).
  - Naturally buffers load spikes (via queues).
  - Enables retries, fan-out, and independent scaling of consumers.
  - Better fault isolation — a slow/failing downstream service doesn't block the caller.
- **Cons:**
  - More complex to design and monitor (need to track eventual completion/status).
  - Eventual consistency — results aren't immediate.
  - Requires additional infrastructure (queues, event buses, state tracking).
- **AWS examples:**
  - **SQS** — producer enqueues a message and returns immediately; consumer(s) process later.
  - **SNS** — publisher sends a notification and moves on; subscribers process independently.
  - **EventBridge** — event published, multiple targets triggered without the publisher waiting on them.
  - **Lambda asynchronous invocation** (e.g., triggered by S3 events) — the invoker doesn't wait for the function to finish.
  - **Step Functions** — orchestrates long-running, multi-step workflows without the caller blocking on the entire process.
  - **Kinesis Data Streams** — producers push records; consumers process independently and can replay data.

---

### Lambda Invocation Types (Commonly Tested)

| Invocation Type | Behavior | Example Trigger |
|---|---|---|
| **Synchronous** | Caller waits for the function to complete and return a response. | API Gateway, ALB |
| **Asynchronous** | Caller gets an immediate acknowledgment; Lambda processes the event separately, with built-in retries. | S3 events, SNS, EventBridge |
| **Event source mapping (poll-based)** | Lambda service polls a source and invokes the function with batches of records. | SQS, Kinesis, DynamoDB Streams |

- **Asynchronous invocations** automatically retry (by default twice, on failure) and can be configured with a **Dead-Letter Queue (DLQ)** or **on-failure destination** (SQS, SNS, another Lambda, or EventBridge) to capture failed events.

---

### Choosing Between Sync and Async — Exam Scenarios

| Scenario Clue | Likely Pattern |
|---|---|
| "The user needs an immediate response/result" | Synchronous |
| "The operation may take a long time to complete" | Asynchronous |
| "We need to smooth out traffic spikes" | Asynchronous (queue-based load leveling) |
| "Multiple systems need to react to the same event independently" | Asynchronous (pub/sub via SNS/EventBridge) |
| "The client shouldn't be blocked waiting on a slow downstream dependency" | Asynchronous |
| "A simple lookup / CRUD operation via API" | Synchronous |

---

### Combining Both: The "Sync Front, Async Back" Pattern

A very common real-world and exam pattern: the client-facing layer is **synchronous** (returns quickly, e.g., "request accepted"), while the actual heavy work happens **asynchronously** behind the scenes.

**Example flow:**
1. Client calls **API Gateway** synchronously.
2. API Gateway/Lambda validates the request and pushes a message to **SQS**, then immediately returns a `202 Accepted` response to the client.
3. A separate **Lambda (or ECS worker)** consumes from SQS and does the actual processing asynchronously.
4. The client can poll a status endpoint or receive a notification (e.g., via WebSocket, SNS, or email) when the async work finishes.

This pattern keeps the API responsive while still handling long-running or bursty work reliably.

## 1.5 Creating fault-tolerant and resilient applications in a programming language

### Why This Matters
AWS resources fail — instances get replaced, network calls time out, throttling happens under load. The exam tests whether you know the coding techniques and AWS SDK features that make application code resilient to these failures, not just which services to use.

---

### Core Concepts

- **Fault tolerance:** the system continues operating correctly (possibly in a degraded way) even when a component fails.
- **Resilience:** the system's ability to recover quickly from failure and return to normal operation.
- **Availability vs. fault tolerance:** high availability aims to minimize downtime; fault tolerance aims for *zero* disruption despite failures — fault-tolerant systems are a stronger guarantee, usually at higher cost/complexity.

---

### Retry Logic

**Why:** Transient failures (network blips, throttling, brief service unavailability) often succeed if retried.

- **Exponential backoff:** increase the wait time between retries exponentially (e.g., 1s, 2s, 4s, 8s) to avoid overwhelming a struggling service.
- **Jitter:** add randomness to backoff intervals so many clients retrying at once don't all hit the service at the same moment ("thundering herd").
- **AWS SDKs implement this automatically** — the AWS SDK (boto3, SDK for JavaScript, Java, etc.) has built-in retry logic with exponential backoff and jitter for throttling and transient errors (e.g., boto3's `retries` config with `mode='standard'` or `'adaptive'`).

**Example (Python/boto3):**
```python
import boto3
from botocore.config import Config

config = Config(
    retries={
        "max_attempts": 5,
        "mode": "adaptive"  # adjusts retry rate based on throttling feedback
    }
)

client = boto3.client("dynamodb", config=config)
```

- **Idempotency matters for retries** — if a retried operation isn't idempotent, retries can cause duplicate side effects (e.g., double-charging a customer). Use idempotency tokens where supported (e.g., `ClientRequestToken` in Step Functions, EC2 `RunInstances` `ClientToken`).

---

### Circuit Breaker Pattern

**Why:** Prevents an application from repeatedly calling a dependency that is known to be failing, which wastes resources and can worsen the downstream failure.

- **States:** Closed (normal calls flow) → Open (calls fail fast without hitting the dependency) → Half-Open (a few test calls allowed to check if the dependency recovered).
- Not a built-in AWS service — typically implemented in application code or via a library/service mesh (e.g., resilience libraries, or **App Mesh** with Envoy).

---

### Timeouts

- Always set explicit timeouts on network calls (SDK calls, HTTP requests, database queries) — never rely on defaults that could hang indefinitely.
- Prevents one slow dependency from exhausting thread/connection pools and cascading into a full application failure.

---

### Graceful Degradation / Fallbacks

- When a dependency fails, provide a reduced but functional experience rather than a hard failure.
- Example: if a recommendation service is down, show a default/generic list instead of failing the whole page load.
- Can be paired with caching (e.g., **ElastiCache**) to serve stale-but-available data when the live source is unavailable.

---

### Dead-Letter Queues (DLQs) and Failure Destinations

- Capture messages/events that repeatedly fail processing instead of losing them or blocking the queue/stream.
- **SQS DLQ** — configure a `redrivePolicy` with `maxReceiveCount`; after that many failed processing attempts, the message moves to the DLQ for later inspection/reprocessing.
- **Lambda destinations** — configure `OnFailure` destinations (SQS, SNS, another Lambda, EventBridge) for asynchronous invocations.

---

### Bulkhead Pattern

- Isolate resources (thread pools, connections) per dependency so that if one dependency is slow/failing, it doesn't exhaust resources needed by other parts of the system.
- Conceptually similar to compartments in a ship's hull — a failure in one compartment doesn't sink the whole ship.

---

### Health Checks and Self-Healing

- **ALB / Auto Scaling Group health checks** — automatically detect and replace unhealthy instances.
- Application code should expose a **health check endpoint** that accurately reflects readiness (not just "process is running," but "dependencies are reachable").
- **ECS/EKS** — container orchestrators restart failed tasks/pods automatically based on health check results.

---

### Multi-AZ / Multi-Region Resilience (Application-Level Considerations)

- Application code should not hardcode a single AZ/endpoint — use **DNS names, load balancers, and SDK region/endpoint configuration** so failover is possible.
- For critical workloads, design application logic to handle **failover to a secondary region** (e.g., using Route 53 health checks and failover routing), including handling potential data lag/replication delay.

## 1.6 Create, extend, and maintain APIs
## 1.7 Unit tests in development environments
## 1.8 Code to use messaging system services
## 1.9 Code that interacts with AWS services using AWS APIs and SDKs
## 1.10 Manage streaming data using AWS services
## 1.11 Amazon Q Developer
## 1.12 Amazon EventBridge
## 1.13 Resilient application code for integrations with third-party services.

# 2. Develop code for AWS Lambda

## 2.1 Accessing private resources in VPCs using Lambda code
## 2.2 Configuring Lambda functions by defining variables and environment parameters
## 2.3 Processing the lifecycle of events and errors using code
## 2.4 Write and run test code using AWS tools and services
## 2.5 Integrate Lambda functions with AWS services
## 2.6 Tuning Lambda functions for optimal performance
## 2.7 Use Lambda functions to process and transform data in near real-time

# 3. Use data stores in application development

## 3.1 High cardinality partition keys for balanced partition access
## 3.2 diferenças entre as operações de consulta e varredura
## 3.3 Database consistency models
## 3.4 Defining Amazon DynamoDB keys and indexing
## 3.5 Serializing and deserializing data to provide persistence to a data store
## 3.6 Use, manage, and maintain data stores
## 3.7 Manage data lifecycles
## 3.8 Data caching services
## 3.9 Specialized data storage based on access patterns


