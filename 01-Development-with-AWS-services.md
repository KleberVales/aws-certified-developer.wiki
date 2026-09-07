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

### Why This Matters

Most AWS applications expose functionality through APIs. The exam expects you to know how to build APIs with **API Gateway**, choose the right API type, version and evolve APIs without breaking clients, and secure/manage them properly.

---

### Amazon API Gateway — API Types

| Type | Description | Use Case |
|---|---|---|
| **REST API** | Full-featured API Gateway with request/response transformations, API keys, usage plans, caching. | Complex APIs needing fine-grained control, request validation, or legacy integration mapping. |
| **HTTP API** | Lighter-weight, lower-latency, lower-cost alternative to REST APIs. | Simple proxy integrations (e.g., straight to Lambda), when advanced REST features aren't needed. |
| **WebSocket API** | Enables two-way, persistent client-server communication. | Chat apps, real-time dashboards, live notifications. |

- **Exam tip:** HTTP APIs are cheaper and faster but support fewer features than REST APIs (e.g., no built-in usage plans/API keys, limited request transformation) — know when each is appropriate.

---

### Building and Extending APIs

- **Resources and methods:** APIs are structured as resources (paths) with HTTP methods (GET, POST, PUT, DELETE, etc.) mapped to backend integrations (Lambda, HTTP endpoint, AWS service, mock).
- **Integration types:**
  - **Lambda proxy integration** — API Gateway passes the entire request to Lambda and returns Lambda's response directly; simplest and most common.
  - **Lambda custom integration** — API Gateway maps/transforms the request/response using mapping templates (VTL) — more control, more complexity.
  - **HTTP integration** — proxies to an existing HTTP endpoint (e.g., an ALB-fronted service).
  - **AWS service integration** — calls an AWS service API directly (e.g., putting a message straight into SQS or Kinesis) without a Lambda in between.
  - **Mock integration** — returns a static/mock response, useful for testing/prototyping before backend is ready.
- **Extending an API:** add new resources/methods/paths for new functionality without necessarily changing existing ones — this is the safest way to extend without breaking clients.

---

### API Versioning Strategies

Extending an API safely over time requires a clear versioning approach:

| Strategy | Example | Notes |
|---|---|---|
| **URI versioning** | `/v1/orders`, `/v2/orders` | Simple, explicit, easy for clients to understand. Common with API Gateway stages. |
| **Header versioning** | `Accept: application/vnd.myapi.v2+json` | Keeps URLs clean; requires clients to set headers correctly. |
| **Query parameter versioning** | `/orders?version=2` | Simple but less RESTful/clean. |
| **Stage-based versioning (API Gateway specific)** | `dev`, `test`, `prod` stages, each potentially pointing to different Lambda aliases/versions | Useful for deployment lifecycle management, not just API version semantics. |

- **Backward-compatible changes** (adding optional fields, adding new endpoints) generally don't require a new version.
- **Breaking changes** (removing/renaming fields, changing required parameters, changing response structure) generally require a new version so existing clients aren't broken.

---

### Deployment and Stages

- **Stages** in API Gateway represent different deployment environments (e.g., `dev`, `staging`, `prod`), each with its own configuration, throttling settings, and stage variables.
- **Stage variables** act like environment variables for a stage — e.g., pointing a stage to a specific Lambda alias, allowing the same API definition to route to different backend versions per stage.
- **Canary deployments** — API Gateway supports shifting a percentage of traffic to a new deployment before fully cutting over, useful for safely rolling out API changes.
- **Lambda aliases + versions** pair naturally with API Gateway stages/canary deployments to control which backend code version handles traffic.

---

### Securing APIs

| Mechanism | Purpose |
|---|---|
| **IAM authorization** | Restrict API access to specific IAM users/roles (SigV4-signed requests). |
| **Cognito User Pools authorizer** | Authenticate end users via Cognito-issued JWT tokens. |
| **Lambda authorizer (custom)** | Custom logic to validate tokens/credentials (e.g., third-party OAuth tokens) and return an IAM policy. |
| **API keys + usage plans** | Identify and throttle/rate-limit individual clients (not for strong authentication — used more for usage tracking/throttling). |
| **Resource policies** | Control which AWS accounts/VPCs/IPs can invoke the API. |
| **WAF (AWS WAF) integration** | Protect against common web exploits (SQL injection, XSS) and enable rate-based rules. |

---

### Throttling and Quotas

- **Account-level and API/stage-level throttling** — API Gateway enforces request rate limits (requests per second) and burst limits (token bucket algorithm) to protect backend services.
- **Usage plans** — associate API keys with specific throttle and quota limits (e.g., 1,000 requests/day per client) for tiered access (free vs. paid customers).
- Returning **HTTP 429 (Too Many Requests)** when limits are exceeded — client code should implement backoff/retry logic in response.

---

### Monitoring and Maintaining APIs

- **CloudWatch metrics** — API Gateway automatically emits metrics like `Count`, `4XXError`, `5XXError`, `Latency`, `IntegrationLatency`.
- **CloudWatch Logs / access logging** — configure detailed execution logs and access logs for troubleshooting and auditing.
- **X-Ray tracing** — enable to trace a request through API Gateway into Lambda/downstream services for latency/error diagnosis.
- **API Gateway caching** — cache responses at the stage level to reduce backend load and improve latency for frequently requested, slow-changing data.

---

### Request Validation and Transformation

- **Request validation** — API Gateway can validate incoming requests (required parameters, body schema) before they even reach the backend, reducing unnecessary invocations for malformed requests.
- **Mapping templates (VTL)** — transform request/response payloads between the client format and the backend's expected format, useful when integrating with legacy backends or AWS service integrations.


## 1.7 Unit tests in development environments

### Why This Matters
The exam expects you to know how to test AWS-integrated code locally/in dev without incurring cost, hitting real production resources, or requiring full cloud deployment for every test cycle — including mocking AWS services and using local emulation tools.

---

### Why Unit Testing AWS Code Is Different

- Application code often calls AWS SDKs (boto3, AWS SDK for JS/Java/etc.) which make real network calls to AWS services.
- Running unit tests against real AWS resources is slow, costly, and can have side effects (creating/deleting real data).
- **Goal:** isolate the code under test from actual AWS infrastructure using mocking, stubbing, or local emulation.

---

### Mocking AWS SDK Calls

#### Python (boto3) — `unittest.mock` / `moto`

- **`unittest.mock` / `Mock` / `patch`** — manually mock SDK client methods.
```python
from unittest.mock import patch, MagicMock

@patch("boto3.client")
def test_get_item(mock_boto_client):
    mock_dynamodb = MagicMock()
    mock_boto_client.return_value = mock_dynamodb
    mock_dynamodb.get_item.return_value = {"Item": {"id": {"S": "123"}}}

    result = my_function()
    mock_dynamodb.get_item.assert_called_once()
```

- **`moto`** — a library that mocks AWS services at the SDK level, simulating real AWS behavior in-memory without any real calls or credentials.
```python
import boto3
from moto import mock_aws

@mock_aws
def test_create_bucket():
    s3 = boto3.client("s3", region_name="us-east-1")
    s3.create_bucket(Bucket="test-bucket")
    buckets = s3.list_buckets()["Buckets"]
    assert len(buckets) == 1
```

- **Exam relevance:** know that mocking/stubbing SDK calls (rather than hitting real AWS endpoints) is the standard practice for **unit** tests; real AWS calls belong in **integration tests**, which are a separate concern (often run in a sandbox/dev account, not part of the unit test suite).

#### Java — `AWS SDK Mock` and JUnit/Mockito
- Use **Mockito** to mock AWS SDK client interfaces (e.g., `AmazonDynamoDB`, `AmazonS3`) and stub their return values, similar to the Python pattern above.

#### JavaScript/Node.js — `aws-sdk-client-mock`
- Provides mocking utilities for AWS SDK v3 clients, allowing you to stub specific commands (e.g., `GetItemCommand`) and assert calls without hitting real AWS.

---

### Local AWS Emulation Tools

| Tool | Purpose |
|---|---|
| **AWS SAM CLI (`sam local`)** | Run and test Lambda functions and API Gateway locally, including `sam local invoke` (single invocation) and `sam local start-api` (local API Gateway emulation). |
| **LocalStack** | Emulates many AWS services locally (S3, DynamoDB, SQS, SNS, Lambda, etc.) for integration-style testing without a real AWS account. |
| **DynamoDB Local** | A downloadable version of DynamoDB that runs locally for development/testing without needing an AWS account or incurring cost. |
| **AWS CDK / CloudFormation local synth & `cdk diff`** | While not unit test tools per se, they let you validate infrastructure-as-code changes before deployment. |

- **SAM CLI** is especially exam-relevant: it lets you test Lambda functions locally in a Docker container that emulates the actual Lambda execution environment, catching runtime/environment issues before deployment.

---

### Unit Test Best Practices for AWS-Integrated Code

- **Isolate business logic from AWS SDK calls** — structure code so the core logic can be tested independently of the SDK (e.g., dependency injection of the AWS client, or separating "handler" code from "logic" code).
- **Test Lambda handlers directly** — since a Lambda handler is just a function `(event, context) -> response`, you can invoke it directly in a unit test with a sample event payload (no need to deploy).
- **Use sample/test event payloads** — AWS SAM and the AWS Toolkit provide sample event templates (e.g., S3 put event, API Gateway proxy event, SQS event) to construct realistic test inputs.
- **Test error handling paths** — simulate SDK exceptions (e.g., `ClientError`, throttling exceptions) to verify your retry/fallback logic (ties back to Topic 1.5).
- **Keep unit tests fast and side-effect free** — no real network calls, no real AWS resources created/modified.

---

### Unit Tests vs. Integration Tests vs. End-to-End Tests (Exam Distinction)

| Test Type | Scope | AWS Calls | Typical Tooling |
|---|---|---|---|
| **Unit test** | Single function/class in isolation | Mocked (moto, unittest.mock, Mockito) | Local test runner (pytest, JUnit, Jest) |
| **Integration test** | Multiple components together, often with real or emulated AWS services | Real (sandbox account) or emulated (LocalStack) | SAM CLI, LocalStack, dev/test AWS account |
| **End-to-end test** | Full deployed application, real infrastructure | Real, in a deployed environment | CI/CD pipeline running against a deployed stage |

---

### CI/CD Integration

- Unit tests are typically run automatically as part of a **CodePipeline / CodeBuild** stage before deployment, ensuring code doesn't reach production if tests fail.
- **CodeBuild `buildspec.yml`** commonly includes a phase to install dependencies and run the test suite (e.g., `pytest`, `npm test`, `mvn test`).
- Fast, mocked unit tests are ideal for this stage since they don't require real AWS credentials or resources and run quickly.



## 1.8 Code to use messaging system services

### Definition

**Messaging services** allow independent components of an application to communicate by sending and receiving discrete units of data ("messages") through an intermediary, rather than calling each other directly. The intermediary (a queue, topic, or event bus) temporarily holds messages, decoupling the producer (sender) from the consumer (receiver) in both time and location — the producer doesn't need the consumer to be available at the moment the message is sent, and the consumer processes messages at its own pace.

On AWS, the core messaging services are:
- **Amazon SQS** (Simple Queue Service) — point-to-point message queuing.
- **Amazon SNS** (Simple Notification Service) — publish/subscribe (pub/sub) notification fan-out.
- **Amazon EventBridge** — event bus for routing structured events (covered in depth in Skill 1.1.12).
- **Amazon MQ** — managed message broker for traditional protocols (JMS, AMQP, MQTT, STOMP) for apps migrating from existing message brokers like ActiveMQ or RabbitMQ.

This topic focuses on writing application code (via AWS SDKs) that produces and consumes messages using these services.

---

### 1. Amazon SQS — Writing Producer/Consumer Code

**Model:** Point-to-point queue. A message is typically processed by **one** consumer, then removed from the queue.

#### Sending a message (Python/boto3)
```python
import boto3

sqs = boto3.client("sqs")
queue_url = "https://sqs.us-east-1.amazonaws.com/123456789012/my-queue"

response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody="Order #1234 created",
    MessageAttributes={
        "OrderType": {"DataType": "String", "StringValue": "Standard"}
    }
)
```

#### Receiving and deleting a message
```python
messages = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=5,
    WaitTimeSeconds=10  # enables long polling
)

for msg in messages.get("Messages", []):
    print(msg["Body"])
    # Process message, then delete it so it isn't reprocessed
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=msg["ReceiptHandle"]
    )
```

#### Key coding considerations
- **Long polling** (`WaitTimeSeconds` > 0) reduces empty responses and cost compared to short polling.
- **Visibility timeout** — after a consumer receives a message, it becomes invisible to other consumers for a set period; the consumer must delete it before the timeout expires, or it reappears for reprocessing. Code should complete processing (or extend the timeout via `change_message_visibility`) within this window.
- **Idempotent processing** — SQS standard queues offer at-least-once delivery, so the same message may be delivered more than once; consumer code should handle duplicate messages safely.
- **FIFO queues** (`.fifo` suffix) require a `MessageGroupId` and, for exactly-once processing, a `MessageDeduplicationId` (or content-based deduplication) in the send call.
- **Batching** — use `send_message_batch` / `delete_message_batch` to reduce the number of API calls and cost.

---

### 2. Amazon SNS — Writing Publisher/Subscriber Code

**Model:** Publish/subscribe (fan-out). A single published message can be delivered to **many** independent subscribers (SQS queues, Lambda functions, HTTP(S) endpoints, email, SMS).

#### Publishing a message (Python/boto3)
```python
import boto3

sns = boto3.client("sns")
topic_arn = "arn:aws:sns:us-east-1:123456789012:order-events"

sns.publish(
    TopicArn=topic_arn,
    Message="Order #1234 has shipped",
    MessageAttributes={
        "eventType": {"DataType": "String", "StringValue": "OrderShipped"}
    }
)
```

#### Subscribing an SQS queue to an SNS topic (setup, typically via IaC, shown here via SDK for completeness)
```python
sns.subscribe(
    TopicArn=topic_arn,
    Protocol="sqs",
    Endpoint="arn:aws:sqs:us-east-1:123456789012:shipping-queue"
)
```

#### Key coding considerations
- **Fan-out pattern (SNS → multiple SQS queues)** — a common exam pattern: publish once to SNS, have multiple SQS queues subscribed, so each downstream system processes the event independently at its own pace.
- **Message filtering** — subscribers can attach a **filter policy** so they only receive messages matching specific attributes, reducing unnecessary processing without changing publisher code.
- **FIFO topics** — like SQS FIFO queues, SNS also supports FIFO topics for ordered, deduplicated delivery to FIFO SQS queues.

---

### 3. Lambda Consuming from SQS/SNS (Event Source Mapping vs. Direct Invocation)

- **SQS → Lambda:** uses an **event source mapping** — Lambda polls the queue and invokes your function with a batch of messages.
```python
def lambda_handler(event, context):
    for record in event["Records"]:
        body = record["body"]
        # process message
        print(f"Processing: {body}")
```
  - If the function throws an exception, the batch (or individual failed messages, with **partial batch response** enabled) becomes visible again for retry, up to the queue's redrive policy, after which it goes to a DLQ.

- **SNS → Lambda:** SNS directly and asynchronously invokes the Lambda function per message (push model, not polling).
```python
def lambda_handler(event, context):
    for record in event["Records"]:
        message = record["Sns"]["Message"]
        print(f"Received SNS message: {message}")
```

---

### 4. Amazon MQ (Brief Overview)

- Managed broker service supporting **JMS, AMQP 0-9-1/1.0, STOMP, MQTT, and WebSocket** — used when migrating an existing application built on ActiveMQ or RabbitMQ to AWS without rewriting messaging code.
- Application code typically uses standard broker client libraries (e.g., JMS client for Java) rather than the AWS SDK directly.
- Choose **Amazon MQ** over SQS/SNS when the requirement is compatibility with existing messaging protocols/clients rather than building new cloud-native messaging.

## 1.9 Code that interacts with AWS services using AWS APIs and SDKs

### Definition

Every AWS service can be controlled through a **REST-based control/data plane API**. The **AWS SDKs** (for Python, Java, JavaScript/TypeScript, .NET/C#, Go, etc.) are language-specific libraries that wrap these underlying APIs, handling request signing, serialization, retries, and pagination so developers can call AWS services programmatically instead of crafting raw HTTP requests. Writing application code that interacts with AWS services means using an SDK (or, less commonly, the raw API/CLI) to create, read, update, and delete AWS resources and data as part of the application's normal execution — for example, reading/writing to DynamoDB, uploading to S3, or invoking another Lambda function.

---

### 1. How AWS SDKs Work Under the Hood

- Every SDK call is ultimately an HTTP(S) request to an AWS service endpoint, signed using **AWS Signature Version 4 (SigV4)** with the caller's credentials.
- The SDK handles:
  - **Authentication/signing** — using credentials from environment variables, shared credentials file, IAM role (EC2 instance profile, ECS task role, Lambda execution role), or SSO.
  - **Serialization/deserialization** — converting native language objects to/from the service's expected request/response format (JSON, XML, etc. depending on the service).
  - **Retries** — automatic retry with exponential backoff for throttling/transient errors (see Skill 1.1.5/1.1.13).
  - **Pagination** — helper methods/paginators to iterate through large result sets across multiple pages.

---

### 2. Basic SDK Usage — Python (boto3) Examples

### Creating a client vs. a resource (boto3-specific concept)
```python
import boto3

# Low-level client - maps closely to the raw API
s3_client = boto3.client("s3", region_name="us-east-1")

# Higher-level resource - more Pythonic, object-oriented (not available for all services)
s3_resource = boto3.resource("s3")
```

#### S3 — upload/download
```python
s3_client.upload_file("local_file.txt", "my-bucket", "uploads/local_file.txt")
s3_client.download_file("my-bucket", "uploads/local_file.txt", "downloaded.txt")
```

#### DynamoDB — put/get item
```python
dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("Orders")

table.put_item(Item={"OrderId": "1001", "Status": "PENDING"})
response = table.get_item(Key={"OrderId": "1001"})
item = response.get("Item")
```

#### Lambda — invoking another function
```python
lambda_client = boto3.client("lambda")

response = lambda_client.invoke(
    FunctionName="process-order",
    InvocationType="RequestResponse",  # synchronous
    Payload=b'{"orderId": "1001"}'
)
```

---

### 3. Configuration: Credentials, Regions, and Config Objects

- **Credential resolution order (typical):** explicit code parameters → environment variables → shared credentials file (`~/.aws/credentials`) → IAM role attached to the compute resource (EC2/ECS/Lambda) → SSO.
- **Best practice:** never hardcode credentials in application code — rely on **IAM roles** attached to the compute environment (EC2 instance profile, ECS task role, Lambda execution role) wherever possible.
- **Region configuration** — specify explicitly (`region_name="us-east-1"`) or rely on environment/config defaults; some services are region-specific, others (like IAM) are global.
- **Custom configuration** — SDKs let you configure timeouts, retry behavior, and endpoints:
```python
from botocore.config import Config

config = Config(
    region_name="us-east-1",
    retries={"max_attempts": 5, "mode": "standard"},
    connect_timeout=5,
    read_timeout=10
)
client = boto3.client("dynamodb", config=config)
```

---

### 4. Pagination

- Many "list"/"describe" API calls return paginated results (a `NextToken` or similar marker) because result sets can be very large.
- SDKs provide **paginators** to simplify iterating through all pages:
```python
paginator = s3_client.get_paginator("list_objects_v2")
for page in paginator.paginate(Bucket="my-bucket"):
    for obj in page.get("Contents", []):
        print(obj["Key"])
```
- **Exam relevance:** know that manually looping and checking for a `NextToken`/`Marker` is the "raw" approach, while paginators are the SDK-provided convenience for this.

---

### 5. Waiters

- Some SDKs provide **waiters** — a helper that polls an API until a resource reaches a desired state (e.g., wait until an EC2 instance is running, or a CloudFormation stack completes).
```python
ec2_client = boto3.client("ec2")
waiter = ec2_client.get_waiter("instance_running")
waiter.wait(InstanceIds=["i-0123456789abcdef0"])
```
- Useful for scripts/automation code that needs to proceed only after an asynchronous AWS operation completes.

---

### 6. Error Handling with the SDK

- AWS SDK calls raise/return service-specific exceptions (e.g., `botocore.exceptions.ClientError` in Python) containing an **error code** and **message** that application code should inspect to decide how to handle the failure.
```python
from botocore.exceptions import ClientError

try:
    table.get_item(Key={"OrderId": "1001"})
except ClientError as e:
    error_code = e.response["Error"]["Code"]
    if error_code == "ProvisionedThroughputExceededException":
        # handle throttling - retry with backoff
        pass
    else:
        raise
```
- Ties directly into resilient coding practices (Skill 1.1.5) — distinguishing retryable errors (throttling, transient network issues) from non-retryable errors (validation errors, access denied).

---

### 7. AWS SDK vs. AWS CLI vs. Raw REST API

| Approach | When to Use |
|---|---|
| **AWS SDK** | Inside application code, for programmatic interaction as part of business logic. |
| **AWS CLI** | Scripting, automation, ad hoc administration, CI/CD pipeline steps. |
| **Raw REST API (SigV4-signed HTTP)** | Rare — used when no SDK exists for a language/platform, or for very custom low-level tooling. |

---

### 8. IAM Permissions for SDK Calls

- Every SDK call requires the caller's IAM identity to have permission for the corresponding API action (e.g., `dynamodb:GetItem`, `s3:PutObject`).
- **Principle of least privilege** — grant only the specific actions/resources the application code actually needs, not broad wildcard permissions.
- A common exam scenario: application code fails with an `AccessDenied`/`ClientError` despite correct code — the fix is usually an IAM policy adjustment, not a code change.


## 1.10 Handle Streaming Data Using AWS Services 

### Definition

**Streaming data** is a continuous, unbounded sequence of records generated in near real time (e.g., clickstream events, IoT sensor readings, application logs, financial transactions) that must be ingested, processed, and often analyzed with low latency, rather than arriving as a single, finite batch. Unlike a queue (SQS), where a message is typically removed once processed by one consumer, a **stream** retains an ordered, replayable log of records for a configurable retention period, allowing **multiple independent consumers** to read and reprocess the same data at their own pace. Handling streaming data on AWS means writing producer code to put records onto a stream and consumer code to read, process, and checkpoint progress through that stream.

---

### 1. Amazon Kinesis Data Streams — Core Concepts

- **Stream:** an ordered sequence of data records, divided into **shards**.
- **Shard:** the base throughput unit of a stream — each shard supports up to 1 MB/sec or 1,000 records/sec for writes, and up to 2 MB/sec for reads.
- **Partition key:** determines which shard a record is routed to; records with the same partition key go to the same shard, preserving order within that key.
- **Retention period:** default 24 hours, configurable up to 365 days — allows consumers to replay/reprocess historical records within that window.
- **Multiple consumers:** unlike SQS, many independent applications can read the same stream data (e.g., one consumer for real-time dashboards, another for archiving to S3).

---

### 2. Writing Producer Code (Python/boto3)

#### Put a single record
```python
import boto3

kinesis = boto3.client("kinesis")

kinesis.put_record(
    StreamName="clickstream",
    Data=b'{"userId": "123", "action": "click"}',
    PartitionKey="123"  # same userId always routes to the same shard
)
```

#### Put multiple records (batch — more efficient)
```python
records = [
    {"Data": b'{"userId": "123", "action": "click"}', "PartitionKey": "123"},
    {"Data": b'{"userId": "456", "action": "view"}', "PartitionKey": "456"},
]

kinesis.put_records(StreamName="clickstream", Records=records)
```

- **`put_records` (batch)** is preferred over repeated `put_record` calls for throughput and cost efficiency.
- **Partial failures** — `put_records` can partially succeed; check the response's `FailedRecordCount` and retry only the failed records.

#### Kinesis Producer Library (KPL)
- A higher-level Java-based library (with wrappers for other languages) that handles **batching, aggregation, and automatic retries** for high-throughput producer workloads — recommended over raw SDK calls when producing at scale.

---

### 3. Writing Consumer Code

#### Kinesis Client Library (KCL)
- The standard way to build robust stream consumers (primarily Java, with multi-language support via MultiLangDaemon). KCL handles:
  - **Shard discovery** and load balancing consumer instances across shards.
  - **Checkpointing** — tracking which records have been processed so a restarted consumer resumes where it left off instead of reprocessing everything.
  - **Automatic handling of shard splits/merges** (resharding).

#### Raw SDK consumer loop (conceptual, Python/boto3)
```python
shard_iterator = kinesis.get_shard_iterator(
    StreamName="clickstream",
    ShardId="shardId-000000000000",
    ShardIteratorType="TRIM_HORIZON"  # read from the oldest available record
)["ShardIterator"]

response = kinesis.get_records(ShardIterator=shard_iterator, Limit=100)
for record in response["Records"]:
    print(record["Data"])

next_iterator = response["NextShardIterator"]  # use for the next poll
```
- Writing this manually is complex to do robustly at scale (checkpointing, error handling, resharding) — hence **KCL is preferred for production consumers**, while raw SDK usage is more common inside a **Lambda function** processing an event source mapping.

#### Lambda as a Kinesis Consumer (very common exam pattern)
```python
def lambda_handler(event, context):
    for record in event["Records"]:
        import base64, json
        payload = base64.b64decode(record["kinesis"]["data"])
        data = json.loads(payload)
        print(f"Processing: {data}")
```
- Lambda's **event source mapping** polls the stream and invokes the function with batches of records — Lambda manages checkpointing automatically as it processes shards.
- Configure **`BatchSize`**, **`ParallelizationFactor`**, and **on-failure destinations** to tune throughput and error handling.

---

### 4. Other Kinesis Services (Know the Differences)

| Service | Purpose |
|---|---|
| **Kinesis Data Streams** | Raw, custom stream processing — you write producer/consumer code. |
| **Kinesis Data Firehose** | Fully managed delivery of streaming data directly to destinations (S3, Redshift, OpenSearch, third-party) with optional transformation (via Lambda) — minimal custom consumer code needed. |
| **Kinesis Data Analytics (Managed Service for Apache Flink)** | Run SQL or Apache Flink applications directly against streaming data for real-time analytics/aggregation. |
| **Kinesis Video Streams** | Ingest and process streaming video data. |

- **Exam distinction:** if a scenario needs **custom processing logic with full control**, use **Data Streams**. If it needs **simple delivery to a destination with minimal code**, use **Firehose**. If it needs **real-time SQL/Flink analytics**, use **Data Analytics**.

---

### 5. Amazon MSK (Managed Streaming for Apache Kafka)

- A managed Apache Kafka service — used when an application already uses (or requires) the **Kafka API/ecosystem** rather than Kinesis' native API.
- Producer/consumer code uses standard **Kafka client libraries** rather than the Kinesis-specific SDK calls shown above.
- Choose **MSK over Kinesis** when migrating an existing Kafka-based application or requiring Kafka-specific ecosystem tools.

---

### 6. DynamoDB Streams (A Different Kind of Stream)

- Captures a time-ordered sequence of **item-level changes** (insert/update/delete) in a DynamoDB table — not a general-purpose data ingestion stream, but useful for reacting to data changes.
- Commonly consumed by **Lambda** (via event source mapping) to trigger downstream processing whenever table data changes (e.g., replicate to another table, send a notification, update a search index).

---

### 7. Key Coding Considerations for Streaming

- **Partition key selection matters** — a poorly chosen partition key (e.g., a constant value) causes all records to go to one shard, creating a "hot shard" bottleneck; choose a key with high cardinality relevant to your access pattern (e.g., user ID).
- **Ordering is only guaranteed within a shard/partition key**, not across the entire stream.
- **Idempotent processing** — like SQS, consumers should handle potential duplicate delivery (e.g., after a retry or checkpoint replay) safely.
- **Scaling shards** — application code/infrastructure may need to **reshard** (split or merge shards) to handle changing throughput; consumers using KCL or Lambda handle this more gracefully than raw manual consumers.
- **Monitoring** — watch CloudWatch metrics like `IteratorAge` (how far behind a consumer is) and `WriteProvisionedThroughputExceeded`/`ReadProvisionedThroughputExceeded` to detect throttling or lagging consumers.


## 1.11 Use Amazon Q Developer to Assist with Development

### Definition

**Amazon Q Developer** is AWS's generative AI–powered coding assistant, designed to support developers throughout the software development lifecycle — from writing and completing code, to reviewing, testing, upgrading, debugging, and troubleshooting AWS resources — using natural-language prompts inside supported IDEs, the AWS CLI, the AWS Management Console, and chat tools like Slack. It is Amazon's AI-powered coding assistant and the successor to AWS CodeWhisperer, originating as a rebrand and expansion of CodeWhisperer. For the exam, think of it as the AI pair-programmer that is deeply integrated with AWS services and IAM-based access, distinguishing it from generic code-completion tools.

---

### 1. Core Capabilities

Amazon Q Developer provides agentic coding — such as automatically generating features and performing refactors — cloud-aware chat, AWS CLI command generation, built-in security scans, and license-aware code completions. Key capabilities relevant to the exam:

- **Inline code suggestions/completions** — real-time, context-aware code suggestions as you type, similar in spirit to CodeWhisperer's original function, supporting many popular languages (Python, Java, JavaScript, TypeScript, C#, Go, and more).
- **Chat-based assistance** — a conversational interface inside the IDE or CLI to ask questions, generate code from natural-language descriptions, or get explanations of existing code.
- Autonomous agents that can carry out multi-step tasks like implementing a new feature, refactoring code, or upgrading dependencies.
- **Security scanning** — reference tracking for open-source snippets and built-in security scans to flag vulnerabilities and license concerns directly in the code.
- **Code transformation** — automated upgrades of legacy codebases (notably strong for Java and .NET version upgrades), reducing manual migration effort.
- **AWS Console/troubleshooting integration** — assisting with diagnosing errors and answering questions about AWS resources directly within the Management Console.

---

### 2. How Amazon Q Developer Fits Into the Development Workflow

- **IDE integration** — available as a plugin/extension for common IDEs (VS Code, JetBrains IDEs, Visual Studio, AWS Cloud9).
- **CLI integration** — usable from the terminal for command generation and troubleshooting, useful for developers who work heavily in the AWS CLI.
- **IAM-based access control** — access to Amazon Q Developer features (and what AWS resources it can act on) is governed by IAM permissions/IAM Identity Center, consistent with least-privilege principles used elsewhere in AWS development.
- **Free vs. Pro tiers** — a free tier exists for individual use with usage limits (e.g., limited agentic requests per month); a paid Pro tier offers higher usage limits and stronger data privacy guarantees (Pro tier code is not used to train models, whereas Free tier interactions may be).

---

### 3. Typical Exam-Relevant Use Cases

| Use Case | How Amazon Q Developer Helps |
|---|---|
| Writing boilerplate/integration code | Generates SDK calls (e.g., DynamoDB, S3, Lambda) from a natural-language description. |
| Understanding unfamiliar code | Chat interface explains what a function/block of code does. |
| Upgrading a legacy application | Automated code transformation (e.g., Java version upgrades) with less manual refactoring. |
| Writing unit tests | Can generate test scaffolding/test cases for existing functions, supporting Skill 1.1.7 workflows. |
| Fixing security vulnerabilities | Flags and suggests remediations for common vulnerability classes during development. |
| Diagnosing AWS Console errors | Explains error messages (e.g., a failing EC2 launch or IAM permission issue) in plain language. |
| Generating Infrastructure as Code | Helps scaffold CDK/CloudFormation resources from natural-language prompts. |

---

### 4. Recent Development Worth Knowing

As of 2026, AWS has been **shifting focus toward its newer AI development tool, Kiro**, and has begun sunsetting parts of the standalone Q Developer product line (IDE plugins and paid subscriptions) — new signups closed in mid-2026, though existing customers continue to receive support for a transition period. This is a very recent, evolving situation, so if this topic is important for exam-day accuracy, verify AWS's current documentation for the latest state of Amazon Q Developer's availability and successor tooling.

## 1.12 Use Amazon EventBridge to Implement Event-Driven Patterns 

### Definition

**Amazon EventBridge** is a serverless **event bus** service that receives events from AWS services, custom applications, and SaaS partners, then routes those events to one or more targets based on **rules** you define — without the event producer needing to know anything about the consumers. It is the core AWS service for implementing **event-driven architecture**: producers publish events describing "something that happened" (e.g., an order was created, a file was uploaded), and EventBridge decides, based on rule-matching, which target(s) should be invoked in response — enabling loosely coupled, choreographed communication between independent components.

---

### 1. Core Concepts

| Concept | Description |
|---|---|
| **Event** | A JSON record describing a change in state (e.g., `{"source": "myapp.orders", "detail-type": "OrderCreated", "detail": {"orderId": "1001"}}`). |
| **Event bus** | The pipeline that receives events. The **default event bus** automatically receives events from AWS services. You can also create **custom event buses** for your own application events, and use **partner event buses** for SaaS integrations. |
| **Rule** | Defines a pattern to match against incoming events; when an event matches, the rule routes it to one or more targets. |
| **Event pattern** | The JSON structure used by a rule to filter events — e.g., match on `source`, `detail-type`, or specific fields inside `detail`. |
| **Target** | The destination invoked when a rule matches — e.g., Lambda, SQS, SNS, Step Functions, Kinesis, another event bus, API destinations (external HTTPS endpoints). |

---

### 2. Publishing Custom Events (Producer Code)

#### Python (boto3)
```python
import boto3
import json

eventbridge = boto3.client("events")

response = eventbridge.put_events(
    Entries=[
        {
            "Source": "myapp.orders",
            "DetailType": "OrderCreated",
            "Detail": json.dumps({"orderId": "1001", "amount": 59.99}),
            "EventBusName": "order-events-bus"  # omit to use the default bus
        }
    ]
)
```
- `put_events` can accept **up to 10 entries per call** — batch related events together for efficiency.
- Check `response["FailedEntryCount"]` and `response["Entries"]` to detect and retry any entries that failed to publish.

---

### 3. Defining Rules and Event Patterns

#### Example event pattern (matches OrderCreated events over $50)
```json
{
  "source": ["myapp.orders"],
  "detail-type": ["OrderCreated"],
  "detail": {
    "amount": [{ "numeric": [">", 50] }]
  }
}
```

- Event patterns support matching on exact values, prefixes, numeric comparisons, `exists`, and more — allowing **content-based filtering** so only relevant events reach a given target, without the producer needing to know or care who's listening.
- Rules can also be **schedule-based** (cron/rate expressions) instead of event-pattern-based, making EventBridge useful for scheduled/periodic invocations (a modern replacement for some CloudWatch Events cron use cases).

#### Creating a rule with a Lambda target (boto3)
```python
eventbridge.put_rule(
    Name="high-value-orders",
    EventPattern=json.dumps({
        "source": ["myapp.orders"],
        "detail-type": ["OrderCreated"],
        "detail": {"amount": [{"numeric": [">", 50]}]}
    }),
    EventBusName="order-events-bus",
    State="ENABLED"
)

eventbridge.put_targets(
    Rule="high-value-orders",
    EventBusName="order-events-bus",
    Targets=[{"Id": "1", "Arn": "arn:aws:lambda:us-east-1:123456789012:function:handle-high-value-order"}]
)
```

---

### 4. Consuming Events (Target Code Example — Lambda)

```python
def lambda_handler(event, context):
    order_id = event["detail"]["orderId"]
    amount = event["detail"]["amount"]
    print(f"Processing high-value order {order_id} for ${amount}")
```
- Note the event structure differs from SNS/SQS-wrapped events — EventBridge passes the event's `detail` object directly (with `source`, `detail-type`, `time`, etc. as top-level fields), which application code should account for when writing handlers.

---

### 5. Implementing Event-Driven Patterns with EventBridge

| Pattern | How EventBridge Implements It |
|---|---|
| **Fan-out** | One rule can have **multiple targets** (up to 5 per rule) — a single event can trigger a Lambda, put a message on SQS, and start a Step Functions execution simultaneously. |
| **Choreography** | Independent services publish events about what happened; other services subscribe via rules without any central coordinator dictating the flow — services react independently. |
| **Content-based routing** | Event patterns filter on payload contents (e.g., only route `OrderCreated` events over a certain amount to a fraud-check service), avoiding unnecessary invocations. |
| **Cross-account/cross-region event routing** | EventBridge can route events to event buses in other AWS accounts/regions, useful for decoupled multi-account architectures. |
| **SaaS integration** | Partner event buses let you receive events directly from third-party SaaS providers (e.g., Zendesk, Datadog) without building custom polling integrations. |
| **Scheduled processing** | Rules with cron/rate expressions replace the need for custom scheduling logic (similar to legacy CloudWatch Events rules). |

---

### 6. EventBridge Pipes (Point-to-Point Event Integration)

- **EventBridge Pipes** connect a specific source (e.g., SQS, Kinesis, DynamoDB Streams) directly to a specific target, with optional filtering, enrichment (via Lambda), and transformation in between — a more direct, point-to-point alternative to the classic rule/bus fan-out pattern.
- Useful when you have a **single, well-defined source-to-target integration** rather than a broad publish/subscribe scenario.

---

### 7. Error Handling and Reliability

- **Retries** — EventBridge automatically retries failed target invocations (with configurable retry policy: max retry attempts and max event age).
- **Dead-letter queues (DLQs)** — configure an SQS DLQ on a target so events that repeatedly fail to be delivered aren't lost, allowing later inspection/reprocessing.
- **Archive and replay** — EventBridge supports **archiving** events matching a pattern and **replaying** them later, useful for reprocessing after a bug fix or for debugging/testing.
- **Schema Registry** — EventBridge can automatically infer and store the **schema** of events flowing through a bus, and generate code bindings for strongly-typed event handling in your IDE.

---

### 8. EventBridge vs. SNS (Common Exam Comparison)

| Feature | EventBridge | SNS |
|---|---|---|
| Routing | Rule-based, content filtering on event structure | Topic-based, optional simple attribute filter policies |
| Sources | AWS services, custom apps, SaaS partners | Custom publishers only (no native SaaS integration) |
| Targets | 20+ native target types (Lambda, SQS, Step Functions, API destinations, etc.) | SQS, Lambda, HTTP(S), email, SMS, mobile push |
| Schema tools | Built-in schema registry/discovery | Not available |
| Replay | Supported via archive/replay | Not supported |
| Typical use | Complex, multi-source event routing across services/accounts | Simple pub/sub fan-out |



## 1.13 Implement Resilient Application Code for Third-Party Service Integrations 

### Definition

A **third-party service integration** is any dependency your application code calls outside of AWS-managed services — external APIs, payment processors, SaaS platforms, partner systems — that you don't control and whose availability, latency, and behavior can't be guaranteed by AWS SLAs. Implementing **resilient application code** for these integrations means designing your code so that failures, slowness, or unavailability of the third-party service degrade gracefully instead of cascading into failures of your own application. This builds directly on general fault-tolerance concepts (Skill 1.1.5) but focuses specifically on the added risk of depending on systems entirely outside AWS's and your organization's control.

---

### 1. Why Third-Party Integrations Need Special Resilience Handling

- **No control over availability** — you can't scale, patch, or fail over a third party's infrastructure; you can only control how your code reacts to it.
- **Unpredictable latency and rate limits** — third-party APIs often enforce their own throttling/rate limits independent of AWS quotas, and may not follow AWS's conventions for signaling throttling.
- **Inconsistent error handling/formats** — unlike AWS SDKs, third-party APIs may return inconsistent error codes, undocumented failure modes, or require custom parsing to determine if a failure is retryable.
- **Network dependency** — calls typically cross the public internet (or a VPC endpoint/PrivateLink to a partner), introducing additional latency and potential points of failure compared to calling another AWS service.

---

### 2. Retry Logic for Third-Party Calls

- **Exponential backoff with jitter** — same principle as AWS SDK retries (Skill 1.1.5): increase wait time between retries and add randomness to avoid synchronized retry storms across many client instances.
```python
import time
import random
import requests

def call_third_party_api(payload, max_attempts=5):
    for attempt in range(max_attempts):
        try:
            response = requests.post("https://api.partner.com/orders", json=payload, timeout=5)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            if attempt == max_attempts - 1:
                raise
            wait = (2 ** attempt) + random.uniform(0, 1)  # exponential backoff + jitter
            time.sleep(wait)
```
- **Only retry retryable errors** — retry on timeouts, connection errors, and 5xx/429 responses; do **not** retry on 4xx client errors like 400 (bad request) or 401 (unauthorized), since retrying won't fix those and wastes resources/quota.
- **Respect `Retry-After` headers** — many third-party APIs return a `Retry-After` header when throttling (HTTP 429); well-behaved client code should honor this instead of using a fixed backoff schedule.

---

### 3. Circuit Breaker Pattern

- **Purpose:** stop calling a third-party service that is currently failing, to avoid wasting resources, increasing latency for your users, and worsening the downstream outage.
- **States:**
  - **Closed** — normal operation, requests flow through.
  - **Open** — after failures exceed a threshold, the circuit "trips"; calls fail immediately (fast-fail) without hitting the third party.
  - **Half-Open** — after a cooldown period, a limited number of test requests are allowed through to check if the service has recovered.
- **Conceptual implementation:**
```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, reset_timeout=30):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.reset_timeout = reset_timeout
        self.state = "CLOSED"
        self.opened_at = None

    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.time() - self.opened_at > self.reset_timeout:
                self.state = "HALF_OPEN"
            else:
                raise Exception("Circuit is open - failing fast")
        try:
            result = func(*args, **kwargs)
            self.failure_count = 0
            self.state = "CLOSED"
            return result
        except Exception:
            self.failure_count += 1
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
                self.opened_at = time.time()
            raise
```
- AWS doesn't provide a native circuit breaker service for arbitrary third-party HTTP calls — this is typically implemented in application code or via a library, though **AWS App Mesh/Envoy** can provide circuit-breaking for service-mesh traffic.

---

### 4. Timeouts

- Always set explicit connect and read timeouts on third-party HTTP calls — a hanging third-party dependency can otherwise exhaust your application's threads/connections and cause an outage in your own service, even though the root cause is external.
- Choose timeout values based on the third party's documented SLAs where available, with some margin, rather than guessing.

---

### 5. Error Handling Patterns

- **Categorize errors** — distinguish between:
  - **Transient errors** (timeouts, 5xx, connection resets) → retryable.
  - **Client errors** (4xx, validation failures) → not retryable; requires code/data fix.
  - **Permanent/business errors** (e.g., "order already exists") → not retryable; requires application-level handling, not infrastructure resilience.
- **Fallbacks / graceful degradation** — when a non-critical third-party call fails, provide a reduced experience instead of failing the whole request (e.g., skip a third-party shipping-rate lookup and show a default estimated rate).
- **Idempotency keys** — when retrying a request that might have partially succeeded on the third-party side (e.g., a payment charge), include an idempotency key (if the third-party API supports one, as many payment APIs do) to avoid duplicate charges/side effects on retry.
- **Structured logging** — log third-party call failures with enough context (endpoint, status code, correlation/request ID) to diagnose issues without exposing sensitive data (e.g., API keys, PII) in logs.

---

### 6. Isolating Third-Party Calls from the Rest of the Application (Bulkhead Pattern)

- Use separate connection pools, thread pools, or async queues dedicated to a given third-party integration so that a slow/failing third party doesn't exhaust resources needed for unrelated parts of the application.
- On AWS, this can be architected by **decoupling the third-party call into its own Lambda function or dedicated microservice**, invoked asynchronously via SQS, so a backlog or failure in that integration doesn't block the rest of the application's request path.

---

### 7. Using AWS Services to Buffer/Decouple Third-Party Calls

| AWS Service | How It Helps Third-Party Resilience |
|---|---|
| **SQS** | Queue outbound requests to a third party; a worker (Lambda/EC2/ECS) processes them with retry/backoff, so producer code isn't blocked or exposed to third-party latency directly. |
| **SQS DLQ** | Capture requests that repeatedly fail to reach the third party, for later inspection/manual reprocessing instead of silent data loss. |
| **EventBridge API destinations** | Natively invoke external HTTPS endpoints as event targets, with built-in retry policies and DLQ support, reducing the need to hand-roll HTTP client retry logic. |
| **Step Functions** | Orchestrate multi-step workflows involving third-party calls, with built-in retry and catch/fallback state configuration declared directly in the state machine definition. |
| **Secrets Manager** | Securely store and rotate third-party API keys/credentials used by your integration code, avoiding hardcoded secrets. |

#### Step Functions retry/catch example (declarative resilience)
```json
{
  "StartAt": "CallThirdPartyAPI",
  "States": {
    "CallThirdPartyAPI": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:call-partner-api",
      "Retry": [
        {
          "ErrorEquals": ["States.TaskFailed"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2.0
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "HandleFailure"
        }
      ],
      "End": true
    },
    "HandleFailure": {
      "Type": "Fail"
    }
  }
}
```
- **Exam relevance:** Step Functions' declarative `Retry`/`Catch` fields are a common exam answer for "how do you add resilient retry/fallback logic around a third-party call without writing custom retry code."

# 2. Develop code for AWS Lambda

## 2.1 Accessing private resources in VPCs using Lambda code

### Definition

**VPC access for AWS Lambda** is the mechanism by which a Lambda function, which normally runs in an AWS-managed network outside any customer VPC, is attached to a specific Amazon VPC so that its code can reach resources that have no public endpoint — for example an RDS database in a private subnet, an ElastiCache cluster, an internal Application Load Balancer, or an on-premises system reachable only over a VPN or Direct Connect connection. AWS achieves this by provisioning one or more **Elastic Network Interfaces (ENIs)** inside the subnets you specify, giving the function private IP addresses on your network so it can communicate using standard networking (TCP/IP) rather than a public AWS API call.

By default, a Lambda function is **not** in your VPC. It can reach the public internet and any AWS service with a public endpoint, but it *cannot* reach private IPs inside your VPC (e.g., a database with no public access). Configuring VPC access solves that — at the cost of some added networking complexity.

---

### How It Works Under the Hood

1. You attach the function to a VPC by specifying **subnet IDs** and **security group IDs** in the function configuration.
2. Lambda's execution service creates ENIs in those subnets (using the Hyperplane ENI model — shared, pre-warmed network interfaces that eliminate the old "ENI cold start" penalty).
3. Each invocation of the function routes its traffic through this ENI, subject to the VPC's route tables, NACLs, and the attached security group's rules.
4. Because the function is now inside the VPC, it **loses default internet access** unless you explicitly provide a path out (see below).

---

### Required Configuration

#### 1. Subnets
- Choose **at least two subnets in different Availability Zones** for high availability. Lambda picks an AZ/subnet per ENI; if one AZ has no IP capacity, invocations can fail.
- Subnets can be private or public, but a Lambda ENI in a public subnet still does **not** get a public IP — Lambda ENIs never receive one automatically.

#### 2. Security Groups
- Control **outbound** traffic from the function (and inbound, if something needs to call back to the ENI, which is rare).
- Must allow egress to whatever you're connecting to (e.g., port 5432 to an RDS Postgres instance) and to any NAT gateway/VPC endpoint used for AWS API calls.

#### 3. IAM Permissions
The execution role needs permission to manage ENIs on your behalf:
```json
{
  "Effect": "Allow",
  "Action": [
    "ec2:CreateNetworkInterface",
    "ec2:DescribeNetworkInterfaces",
    "ec2:DeleteNetworkInterface",
    "ec2:AssignPrivateIpAddresses",
    "ec2:UnassignPrivateIpAddresses"
  ],
  "Resource": "*"
}
```
AWS provides the managed policy **`AWSLambdaVPCAccessExecutionRole`** that covers this.

---

### Internet and AWS Service Access from Inside a VPC

Once attached to a VPC, the function only has the network access the VPC gives it:

| Need | Solution |
|---|---|
| Public internet access (e.g., calling a third-party API) | Route the subnet's traffic through a **NAT Gateway** (in a public subnet) |
| Access to AWS services (S3, DynamoDB, Secrets Manager, etc.) without traversing the internet | Use **VPC Endpoints** (Gateway endpoints for S3/DynamoDB, Interface endpoints for most other services) |
| Access to a private database/cache in the same VPC | No extra routing needed — just correct security group rules |
| Access to on-premises resources | VPN or Direct Connect attached to the VPC |

A common mistake is attaching a Lambda function to a VPC and then having it fail to call S3 or an external API — this happens because the subnets have no NAT gateway or endpoint, so the function has no outbound path at all.

---

### Example: Connecting to a Private RDS Database

```python
import os
import pymysql

def handler(event, context):
    conn = pymysql.connect(
        host=os.environ["DB_HOST"],       # private RDS endpoint
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
        database=os.environ["DB_NAME"],
        connect_timeout=5
    )
    try:
        with conn.cursor() as cur:
            cur.execute("SELECT NOW()")
            result = cur.fetchone()
        return {"statusCode": 200, "body": str(result)}
    finally:
        conn.close()
```

For this to work:
- The Lambda function's security group must be allowed as an inbound source on the RDS instance's security group (port 3306 for MySQL, 5432 for Postgres, etc.).
- The function and the RDS instance should ideally sit in subnets that can route to each other (often the same VPC, same or peered subnets).
- Credentials are best pulled from **Secrets Manager** or **Parameter Store** rather than hardcoded environment variables, but that call itself requires a route out (NAT or interface VPC endpoint for Secrets Manager).

---

### Performance and Reliability Considerations

- **ENI cold starts are effectively resolved** since AWS moved to the Hyperplane networking model (2019+) — you no longer need to worry about multi-second ENI provisioning delays on cold start.
- Still reserve **enough free IP addresses** in your subnets; Lambda can scale up ENI usage significantly under concurrent load, and subnet IP exhaustion causes `EFAAvailableAddresses` type invocation failures.
- Use **at least two subnets in two AZs** to avoid a single AZ capacity issue taking down the function.
- Avoid oversized security group rule sets or overly restrictive NACLs that silently block traffic — these are the most common source of "Lambda times out talking to my database" issues.

## 2.2 Configuring Lambda functions by defining variables and environment parameters

### Definition

**Lambda environment variables** are key-value pairs stored in a function's configuration (separate from its code) that are made available to the function's runtime process at invocation time. They let you change a function's behavior — connection strings, feature flags, log levels, resource ARNs, third-party API endpoints, etc. — without editing or redeploying code. In most runtimes they are exposed as standard OS environment variables (e.g., `os.environ` in Python, `process.env` in Node.js).

They are one of several ways to configure a function; the others (memory, timeout, concurrency, VPC settings, layers) are covered elsewhere, but environment variables are specifically the mechanism for passing **application-level configuration and secrets references** into your code.

---

### Setting Environment Variables

#### Console / CLI / IaC
```bash
aws lambda update-function-configuration \
  --function-name myFunction \
  --environment "Variables={STAGE=prod,LOG_LEVEL=INFO,TABLE_NAME=Orders}"
```

In SAM/CloudFormation:
```yaml
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Environment:
      Variables:
        STAGE: prod
        LOG_LEVEL: INFO
        TABLE_NAME: Orders
```

#### Reading them in code
```python
import os

STAGE = os.environ["STAGE"]
LOG_LEVEL = os.environ.get("LOG_LEVEL", "WARN")   # default if not set

def handler(event, context):
    table_name = os.environ["TABLE_NAME"]
    ...
```

```javascript
exports.handler = async (event) => {
  const stage = process.env.STAGE;
  const tableName = process.env.TABLE_NAME;
};
```

---

### Reserved / Predefined Environment Variables

AWS automatically injects a set of variables you should never overwrite (names like `AWS_REGION`, `AWS_LAMBDA_FUNCTION_NAME`, `AWS_LAMBDA_FUNCTION_MEMORY_SIZE`, `AWS_EXECUTION_ENV`, `_HANDLER`, `AWS_LAMBDA_LOG_GROUP_NAME`). Attempting to set a variable with one of these reserved names in your own configuration will cause an error — this is a common exam trap.

---

### Encryption

- By default, environment variables are encrypted **at rest** using an **AWS-managed KMS key** unique to Lambda.
- You can instead specify a **customer-managed KMS key (CMK)** for encryption at rest — required when you need audit control, key rotation policy, or cross-account key sharing.
- Environment variables are **also encrypted in transit** and decrypted automatically by the service when the function is invoked, so your code sees plaintext via `os.environ`/`process.env` without extra decrypt calls.
- Optionally, you can enable **"helper functions to encrypt environment variables client-side"** — encrypting a specific value in code and decrypting it manually using the Lambda console-generated snippet. This is for extra defense-in-depth when even other principals with `lambda:GetFunctionConfiguration` access shouldn't see plaintext.

---

### Environment Variables vs. Secrets Manager / Parameter Store

| | Environment Variables | Secrets Manager / SSM Parameter Store |
|---|---|---|
| Best for | Non-sensitive config (table names, flags, stage names) | Secrets (DB passwords, API keys) |
| Rotation | Manual — requires redeploy/update | Automatic rotation supported (Secrets Manager) |
| Visible via `GetFunctionConfiguration` | Yes, to anyone with that IAM permission | No — only a reference/ARN is stored; value fetched at runtime |
| Extra cost/latency | None | Small latency + possible cost per API call, mitigated with caching or the **Parameters and Secrets Lambda Extension** |

**Best practice:** store the *ARN or parameter name* as an environment variable, and fetch the actual secret value at runtime (ideally cached across invocations in the execution environment, e.g., at module/global scope) rather than embedding secrets directly as plaintext environment variables.

```python
import os
import boto3

ssm = boto3.client("ssm")
_cached_secret = None

def get_db_password():
    global _cached_secret
    if _cached_secret is None:
        param = ssm.get_parameter(Name=os.environ["DB_PASSWORD_PARAM"], WithDecryption=True)
        _cached_secret = param["Parameter"]["Value"]
    return _cached_secret
```

---

### Limits

- Total size of all environment variables for a function: **4 KB** (combined key+value size).
- Values are stored as strings; your code is responsible for parsing numbers, booleans, or JSON blobs.

---

### Using Environment Variables Across Stages/Environments

A common pattern for CI/CD pipelines and Infrastructure as Code:
- Maintain the same function code across `dev`, `staging`, `prod`.
- Vary only the environment variables (and possibly the execution role, VPC config) per deployment/stage — e.g., different `TABLE_NAME`, different `STAGE`, different downstream endpoint URLs.
- This avoids stage-specific logic being hardcoded into the function and keeps a single code artifact promotable across environments.

## 2.3 Processing the lifecycle of events and errors using code

### Definition

The **Lambda execution lifecycle** is the sequence of phases a function goes through for each invocation — **Init** (cold start: download code, start runtime, run code outside the handler), **Invoke** (the handler runs against a specific event), and **Shutdown** (the execution environment is eventually frozen or terminated). **Error handling** in this context refers to how your code, and the Lambda service itself, detect, report, and react to failures at each of these phases — including retries, dead-letter routing, and partial-failure handling for stream and batch sources.

Understanding this lifecycle is essential because Lambda's behavior on error (retry vs. not, how many times, what happens to the payload) differs significantly depending on **how the function was invoked**.

---

### The Three Phases

#### 1. Init Phase (cold start only)
- Runs once per new execution environment.
- Code **outside** the handler function (imports, global variable initialization, SDK client creation, DB connection setup) runs here.
- Has a combined timeout of 10 seconds (for the Init phase itself, separate from your configured function timeout).
- Failures here (e.g., an exception importing a module, or a bad global-scope DB call) result in an **`Init` error**, and the invocation fails immediately without your handler ever running.

```python
import boto3

# Runs once during Init — reused across warm invocations
dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("Orders")

def handler(event, context):
    # Runs every Invoke phase
    return table.get_item(Key={"id": event["id"]})
```

#### 2. Invoke Phase
- Runs your handler function against a specific event payload.
- Bounded by your **configured function timeout** (max 15 minutes).
- Errors here are **handler errors** — unhandled exceptions, explicit `raise`/`throw`, or a timeout.

#### 3. Shutdown Phase
- Happens when Lambda decides to reclaim the execution environment (idle expiration, deployment, scaling down).
- You get a `SHUTDOWN` event if using **Lambda Extensions**; ordinary function code has no reliable hook here, so don't rely on shutdown-phase logic for critical cleanup (e.g., flushing buffered data) — do that synchronously within the handler instead, or use an extension.

---

### Invocation Types and Their Error/Retry Behavior

This is the most exam-critical part of the topic:

| Invocation Type | Examples | On Unhandled Error |
|---|---|---|
| **Synchronous** | API Gateway, ALB, direct `Invoke` call | Error is returned immediately to the caller; **no automatic retry** by Lambda — the caller must implement its own retry logic |
| **Asynchronous** | S3, SNS, EventBridge, SES | Lambda automatically **retries twice** (3 total attempts) with a delay; after that, the event goes to a configured **Dead Letter Queue (DLQ)** or **on-failure destination**, if set |
| **Poll-based / stream** | Kinesis, DynamoDB Streams, SQS | Lambda's internal poller retries the **batch** according to your configured retry settings; can be configured with **bisect on error**, **max retry attempts**, and **maximum record age**; unresolved batches can go to an **on-failure destination** (SQS queue configured on the Event Source Mapping) |

#### Asynchronous invocation — destinations vs. DLQ
- **On-failure/on-success Destinations** (SNS, SQS, Lambda, EventBridge) are the modern, preferred mechanism — they capture richer metadata (full invocation record, not just the raw payload) than a legacy DLQ.
- **DLQ** (SQS or SNS attached directly to the function) is the older mechanism, still supported, capturing just the failed event payload.
- You can configure both, but destinations are generally recommended going forward.

#### Stream-based sources — partial batch failure handling
For Kinesis, DynamoDB Streams, and SQS event source mappings, you can enable **`ReportBatchItemFailures`** so your function can tell Lambda exactly *which records in a batch* failed, letting Lambda retry only those instead of the whole batch:

```python
def handler(event, context):
    failed_ids = []
    for record in event["Records"]:
        try:
            process(record)
        except Exception:
            failed_ids.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failed_ids}
```

---

### Handling Errors in Code

#### Explicit error signaling
```python
def handler(event, context):
    if "id" not in event:
        # Unhandled exception = Lambda treats as invocation error
        raise ValueError("Missing required field: id")
    ...
```

```javascript
exports.handler = async (event) => {
  if (!event.id) {
    throw new Error("Missing required field: id");
  }
};
```

#### Structured/custom errors
Custom exception classes let downstream consumers (e.g., Step Functions `Catch` blocks) distinguish error types:
```python
class ValidationError(Exception):
    pass

class DownstreamServiceError(Exception):
    pass

def handler(event, context):
    try:
        validate(event)
    except ValidationError as e:
        # handled distinctly from unexpected failures
        return {"statusCode": 400, "body": str(e)}
```

#### Retry logic for transient errors (within your code)
For calls to flaky downstream services, implement your own retry/backoff (rather than relying solely on Lambda's outer retry, which re-runs the *entire* invocation):
```python
import time
import botocore

def call_with_retry(fn, max_attempts=3):
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except botocore.exceptions.ClientError:
            if attempt == max_attempts:
                raise
            time.sleep(2 ** attempt)  # exponential backoff
```

#### Idempotency
Because Lambda can retry (and, for asynchronous/stream invocations, may occasionally deliver a payload **more than once** even without an error, under "at-least-once" delivery), handler code that has side effects (writing to a DB, sending an email) should be **idempotent** — e.g., use a unique event/request ID as a conditional write key so re-processing the same event doesn't duplicate the effect.

## 2.4 Write and run test code using AWS tools and services

### Definition

**Testing Lambda functions** means validating that handler code behaves correctly — for unit-level logic, integration with AWS services, and full end-to-end invocation behavior — before and after deployment. Because Lambda code runs in a managed, event-driven environment rather than a long-lived server, AWS provides specific tools (SAM CLI, the Lambda console test feature, AWS Toolkit for IDEs, X-Ray) and patterns (dependency injection, event mocking, local emulation) to make this practical without needing to deploy every change to test it.

Testing generally happens at three levels: **unit tests** (pure code logic, no AWS calls), **local integration tests** (emulate the Lambda runtime and event sources locally), and **deployed/live tests** (invoke the real function in AWS and inspect real logs/traces).

---

### 1. Unit Testing (no AWS dependency)

Standard language test frameworks are used, with AWS SDK calls **mocked** so tests run fast and don't touch real infrastructure.

#### Python — `pytest` + `moto` (mocks AWS services) or `unittest.mock`
```python
import boto3
from moto import mock_aws
import pytest
from my_function import handler

@mock_aws
def test_handler_creates_item():
    dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
    dynamodb.create_table(
        TableName="Orders",
        KeySchema=[{"AttributeName": "id", "KeyType": "HASH"}],
        AttributeDefinitions=[{"AttributeName": "id", "AttributeType": "S"}],
        BillingMode="PAY_PER_REQUEST",
    )
    event = {"id": "123", "amount": 50}
    result = handler(event, None)
    assert result["statusCode"] == 200
```

#### Node.js — Jest with `aws-sdk-client-mock`
```javascript
const { mockClient } = require("aws-sdk-client-mock");
const { DynamoDBClient, PutItemCommand } = require("@aws-sdk/client-dynamodb");
const { handler } = require("../index");

const ddbMock = mockClient(DynamoDBClient);

test("handler puts item successfully", async () => {
  ddbMock.on(PutItemCommand).resolves({});
  const result = await handler({ id: "123" });
  expect(result.statusCode).toBe(200);
});
```

Good handler design for testability: keep the **handler thin**, push logic into separate, pure functions that don't directly call `boto3`/AWS SDK clients created inline, and inject clients so they can be swapped for mocks/stubs.

---

### 2. Local Invocation and Emulation — AWS SAM CLI

The **AWS SAM CLI** is the primary AWS-provided tool for running and testing Lambda functions locally using Docker, without deploying.

```bash
# Invoke a function locally with a sample event file
sam local invoke MyFunction --event events/order_created.json

# Start a local API Gateway emulator (for HTTP-triggered functions)
sam local start-api

# Start a local Lambda service that responds like the real Invoke API
sam local start-lambda
```

- Uses Docker images that replicate the actual Lambda execution environment (matching runtime version).
- `sam local generate-event` can scaffold realistic sample event payloads for many event sources (S3, SNS, API Gateway, SQS, etc.):
```bash
sam local generate-event s3 put --bucket my-bucket --key my-file.txt > event.json
```
- Supports setting environment variables and debugging (`--debug-port`) for step-through debugging locally.

---

### 3. Testing in the Lambda Console

The Lambda console's built-in **"Test"** feature lets you:
- Create and save named test events (JSON payloads), including built-in templates for common event sources (S3 PUT, SNS, API Gateway proxy, DynamoDB Streams, etc.).
- Invoke the deployed function synchronously and view the **response**, **duration**, **billed duration**, **memory used/configured**, and the **execution log** inline.
- Useful for quick manual verification after a deploy, though it's a manual/live test against the real deployed function — not a substitute for automated tests in CI.

---

### 4. AWS Toolkit for IDEs

The **AWS Toolkit** (VS Code, JetBrains, Visual Studio) integrates SAM CLI capabilities directly into the IDE:
- Local invoke and step-through debugging directly from the editor.
- CodeLens-style "Invoke locally" actions attached to your handler function.
- Deploy directly from the IDE, then invoke/view logs against the deployed version.

---

### 5. Integration Testing Against Real AWS Resources

For higher-fidelity tests, deploy to a **dedicated test/dev AWS account or stack** (via SAM/CDK/CloudFormation) and run automated tests that invoke the real function:

```bash
aws lambda invoke \
  --function-name myFunction-test \
  --payload file://event.json \
  --cli-binary-format raw-in-base64-out \
  response.json

cat response.json
```

This validates real IAM permissions, real VPC routing, real downstream service behavior — things a local mock can't fully replicate.

---

### 6. Tracing and Diagnostics — AWS X-Ray

- Enabling **Active Tracing** on a function captures a trace of the invocation, including time spent in Init, time spent in the handler, and time spent in downstream AWS SDK calls.
- Useful during testing to spot bottlenecks (e.g., a slow DynamoDB call) or unexpected retry storms.
- Enabled via console/CLI/IaC:
```yaml
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Tracing: Active
```
- Can be combined with the **X-Ray SDK** to add custom subsegments around specific pieces of logic for finer-grained timing during test runs.

---

### 7. Logs — Amazon CloudWatch Logs / Logs Insights

- Every invocation's `print`/`console.log`/logger output, plus the automatic `START`/`END`/`REPORT` lines (with duration, memory used, init duration), goes to a CloudWatch Logs group per function.
- **CloudWatch Logs Insights** lets you query across many invocations, useful in test/staging to check for error rates or performance regressions across a batch of test runs:
```
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

## 2.5 Integrate Lambda functions with AWS services

### Definition

**Integrating Lambda with AWS services** means configuring a function to be **triggered by** an AWS service (an event source), to **call out to** other AWS services from within its code, or both. Lambda's core value as a "glue" compute layer comes from these integrations — it lets you connect storage, messaging, database, API, and streaming services without managing servers, by reacting to events and orchestrating calls to the AWS SDK.

Integrations fall into three broad categories: **event source integrations** (something invokes Lambda), **outbound SDK integrations** (Lambda code calls another service), and **destination/orchestration integrations** (Lambda's result routes to something else, e.g., Step Functions, EventBridge, or async destinations).


### 1. Event Source Integrations (What Triggers Lambda)

#### Push model (service invokes Lambda directly)

The service calls the Lambda `Invoke` API itself. Examples:
- **API Gateway / Application Load Balancer** — synchronous, HTTP request/response
- **S3** — asynchronous, object created/removed events
- **SNS** — asynchronous, pub/sub fan-out
- **EventBridge** — asynchronous, rule-matched events (scheduled or event-pattern based)
- **CloudWatch Alarms/Logs subscription filters** — asynchronous

```yaml
# SAM example: S3 trigger
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Events:
      S3Upload:
        Type: S3
        Properties:
          Bucket: !Ref MyBucket
          Events: s3:ObjectCreated:*
```

#### Poll model (Lambda's internal poller reads from the source)

Lambda maintains an **Event Source Mapping (ESM)** that polls the source and invokes your function with a batch of records:
- **Amazon SQS** (standard and FIFO queues)
- **Amazon Kinesis Data Streams**
- **Amazon DynamoDB Streams**
- **Amazon MSK / self-managed Kafka**
- **Amazon MQ**

```bash
aws lambda create-event-source-mapping \
  --function-name myFunction \
  --event-source-arn arn:aws:sqs:us-east-1:123456789012:myQueue \
  --batch-size 10
```

Key ESM tuning knobs: **batch size**, **batch window (maximum batching window in seconds)**, **parallelization factor** (Kinesis/DynamoDB Streams — process multiple batches per shard concurrently), and **starting position** (Kinesis/DynamoDB Streams).

### 2. Outbound Integrations (Lambda Calling Other Services)

Lambda code uses the **AWS SDK** (boto3, AWS SDK for JavaScript, etc.) to call other services directly. Common examples:

```python
import boto3

s3 = boto3.client("s3")
dynamodb = boto3.resource("dynamodb")
sns = boto3.client("sns")
sqs = boto3.client("sqs")

def handler(event, context):
    # Read from S3
    obj = s3.get_object(Bucket="my-bucket", Key=event["key"])

    # Write to DynamoDB
    dynamodb.Table("Orders").put_item(Item={"id": event["id"]})

    # Publish a notification
    sns.publish(TopicArn="arn:aws:sns:...:orders-topic", Message="Order processed")

    return {"statusCode": 200}
```

This requires the function's **execution role** to have IAM permissions for each target service/action (least privilege — grant only the specific actions/resources needed).

### 3. Destinations and Orchestration

#### Asynchronous invocation destinations

Route the **result** (success or failure) of an async invocation to another service without extra code:
```bash
aws lambda put-function-event-invoke-config \
  --function-name myFunction \
  --destination-config '{
    "OnSuccess": {"Destination": "arn:aws:sns:...:success-topic"},
    "OnFailure": {"Destination": "arn:aws:sqs:...:failure-queue"}
  }'
```
Supported destinations: **SNS, SQS, Lambda, EventBridge**.

#### AWS Step Functions

Lambda functions are commonly used as individual **states/tasks** inside a Step Functions state machine, letting you compose multi-step workflows (sequential, parallel, branching, retry/catch) out of smaller functions rather than one large monolithic function.

#### Amazon EventBridge

Lambda can both be **triggered by** EventBridge rules (scheduled cron jobs, or event-pattern matches from other AWS services/custom apps) and **publish custom events to** an EventBridge bus for other consumers to react to — a common decoupling pattern.

#### Lambda Function URLs

A simpler alternative to API Gateway for direct HTTPS invocation of a single function, useful for lightweight webhooks without needing a full API Gateway integration.


### 4. Common Integration Patterns

| Pattern | Services Involved |
|---|---|
| REST/HTTP API backend | API Gateway → Lambda → DynamoDB/RDS |
| File processing pipeline | S3 (upload) → Lambda → Rekognition/Textract → DynamoDB/S3 (output) |
| Stream processing | Kinesis/DynamoDB Streams → Lambda → OpenSearch/S3/Redshift |
| Pub/sub fan-out | SNS → multiple Lambda subscribers |
| Decoupled async processing | SQS → Lambda (with visibility timeout ≥ function timeout) |
| Scheduled jobs | EventBridge Scheduler/rule (cron) → Lambda |
| Workflow orchestration | Step Functions → multiple Lambda tasks |
| Real-time notifications | Lambda → SNS/SES → end users |

## 2.6 Tuning Lambda functions for optimal performance

### Definition

**Performance tuning for Lambda** is the practice of adjusting a function's configuration and code to minimize latency (especially cold-start latency), maximize throughput, and control cost — since Lambda billing and performance are directly tied to **memory allocation, concurrency settings, package size, and runtime initialization behavior**. Because Lambda abstracts away the underlying server, tuning happens through a smaller, well-defined set of levers rather than traditional OS/hardware tuning.


### 1. Memory and CPU

- Memory is the **primary performance lever** in Lambda: CPU, network bandwidth, and disk I/O are allocated **proportionally to the memory setting** — you cannot configure CPU independently.
- Increasing memory can **reduce duration** enough that total cost stays flat or even drops, despite the higher per-ms price, because billed cost = memory × duration.
- **AWS Lambda Power Tuning** (an open-source, AWS-provided Step Functions-based tool) runs a function at multiple memory settings and graphs the cost/duration trade-off to find the optimal setting empirically.
- At **1,769 MB**, a function gets the equivalent of **one full vCPU**; above that, it can get more than one vCPU (multi-threading/multi-process code can benefit further).


### 2. Cold Starts and Init Duration

A **cold start** happens when Lambda must create a new execution environment: download code, start the runtime, and run Init-phase code (imports, global setup) before the handler runs.

#### Reducing cold start impact:

- **Minimize package size** — smaller deployment packages (.zip) or container images download and initialize faster. Remove unused dependencies; use targeted imports rather than importing entire large SDKs when only one client is needed.
- **Lazy-load rarely used dependencies** inside the handler (not at module/global scope) if they're only needed on some code paths, so Init stays fast for the common path.
- **Use Provisioned Concurrency** to pre-initialize execution environments ahead of demand, eliminating cold starts entirely for that reserved capacity — commonly used for latency-sensitive, user-facing APIs with predictable/spiky traffic.
- **Use SnapStart** (Java, and now available for other runtimes in some regions) — takes a snapshot of an initialized execution environment (after Init phase) and restores from it on cold start instead of running Init from scratch, dramatically cutting cold-start time for JVM-based functions in particular.
- Choose **lighter-weight runtimes** where cold start is critical — e.g., Python/Node.js/Go generally cold-start faster than Java/.NET, all else equal.
- Keep the **execution role's policy small and simple** and avoid unnecessary work at Init (e.g., don't make blocking network calls in global scope unless truly needed for every invocation).

#### Provisioned Concurrency vs. Reserved Concurrency (don't confuse these — common exam trap):

| | Provisioned Concurrency | Reserved Concurrency |
|---|---|---|
| Purpose | Pre-warms execution environments to avoid cold starts | Caps (and guarantees) the max concurrent executions for a function |
| Effect on cold starts | Eliminates them for the provisioned amount | No effect on cold start; only limits/reserves scaling capacity |
| Cost | Billed even when idle | No extra cost beyond normal invocation cost |
| Typical use | Latency-sensitive synchronous APIs | Protecting downstream systems from too much concurrent load, or guaranteeing capacity away from other functions' shared pool |


### 3. Concurrency and Scaling

- Lambda scales by running **more concurrent execution environments**, not by making a single environment handle more requests (except where you explicitly enable multi-threading inside one invocation, which is uncommon).
- **Reserved concurrency** sets both a **ceiling** (protects downstream systems, e.g., a database that can't handle unlimited connections) and, implicitly, a **guaranteed minimum** available to that function from the account's shared pool.
- **Account/region-level concurrency limits** apply across all functions unless increased via a support request; a poorly tuned high-traffic function can "starve" other functions of concurrency if none of them have reserved concurrency set.
- For **poll-based sources** (Kinesis, DynamoDB Streams), increasing the **parallelization factor** lets multiple batches per shard process concurrently, improving throughput without needing more shards.


### 4. Code-Level Optimizations

- **Reuse connections and clients across invocations** by initializing them at global/module scope (Init phase) rather than inside the handler — this avoids re-establishing a DB connection or SDK client on every warm invocation.

```python
import boto3

# Created once per execution environment (Init), reused across warm invocations
dynamodb = boto3.resource("dynamodb")

def handler(event, context):
    return dynamodb.Table("Orders").get_item(Key={"id": event["id"]})
```
- **Avoid unnecessary synchronous waits** — use async/parallel calls where the SDK/language supports it (e.g., `asyncio` in Python, `Promise.all` in Node.js) when making multiple independent downstream calls.
- **Right-size timeouts** — a timeout set far higher than needed doesn't slow execution, but it can mask failures (functions hanging) and increase cost on error paths; set it close to the realistic worst-case duration.
- **Minimize dependencies and use Lambda Layers** for shared/large libraries used by multiple functions, keeping each function's own deployment package small.
- **Use compiled/ahead-of-time languages (Go, Rust) or SnapStart-eligible runtimes** where cold-start-sensitive workloads justify the added development complexity.


### 5. Monitoring for Tuning Decisions

- **CloudWatch metrics**: `Duration`, `Init Duration` (visible in the `REPORT` log line and as a separate metric), `ConcurrentExecutions`, `Throttles`, `IteratorAge` (for stream sources — indicates the consumer is falling behind).
- **AWS X-Ray**: breaks down time spent in Init vs. handler vs. downstream calls, pinpointing exactly where latency is going.
- **CloudWatch Lambda Insights**: an enhanced monitoring extension providing detailed system-level metrics (CPU, memory, network, file descriptors) per invocation.

## 2.7 Use Lambda functions to process and transform data in near real-time

### Definition

**Near real-time data processing with Lambda** refers to using Lambda as the compute layer that consumes continuously arriving data — from streaming or messaging services — and transforms, enriches, filters, or routes it with low latency (typically seconds, not batch-job hours). Unlike a traditional batch ETL job that runs on a schedule against data at rest, Lambda here is invoked automatically as new records arrive, processing them in small batches shortly after they're produced.

This differs from the "invoke Lambda directly with a single event" model (2.5) in that the focus is on **continuous, high-volume, ordered or semi-ordered data streams**, and the patterns for scaling, ordering, and failure handling specific to that context.


### Core Streaming/Messaging Sources

| Source | Ordering | Typical Use |
|---|---|---|
| **Amazon Kinesis Data Streams** | Ordered per shard (per partition key) | Clickstream analytics, IoT telemetry, log aggregation |
| **Amazon DynamoDB Streams** | Ordered per partition key | Reacting to table changes (CDC-style processing) |
| **Amazon MSK / self-managed Kafka** | Ordered per partition | High-throughput event pipelines, integrating with existing Kafka ecosystems |
| **Amazon SQS** | FIFO queues ordered per message group; standard queues unordered | Decoupled task processing, near-real-time but not strictly stream-shaped |
| **Amazon Kinesis Data Firehose** | N/A — delivery service | Buffering + Lambda-based transformation before landing data in S3/OpenSearch/Redshift |


### Pattern 1: Kinesis Data Streams → Lambda

Lambda's **Event Source Mapping (ESM)** polls each shard and invokes your function with a batch of records.

```python
import base64
import json

def handler(event, context):
    for record in event["Records"]:
        payload = base64.b64decode(record["kinesis"]["data"])
        data = json.loads(payload)
        transform_and_forward(data)
```

Key tuning knobs:
- **Batch size** — max records per invocation.
- **Batch window** — max time to wait to fill a batch before invoking anyway (trade-off between latency and efficiency).
- **Parallelization factor** — process up to 10 batches per shard concurrently (still preserves per-partition-key order within each parallel "lane").
- **Starting position** — `TRIM_HORIZON` (from the oldest available record), `LATEST` (only new records), or a specific timestamp/sequence number.
- **`ReportBatchItemFailures`** — allows partial-batch retry instead of retrying an entire batch when only some records fail (see 2.3), critical for avoiding "poison pill" records stalling a shard.


### Pattern 2: Kinesis Data Firehose → Lambda (Transformation)

Firehose can invoke Lambda **inline** to transform records before delivering them to a destination (S3, OpenSearch, Redshift, HTTP endpoint) — useful for format conversion (e.g., raw logs → structured JSON), enrichment, or filtering out unwanted records, without managing your own streaming consumer.

```python
import base64
import json

def handler(event, context):
    output = []
    for record in event["records"]:
        payload = json.loads(base64.b64decode(record["data"]))
        payload["processed"] = True
        output.append({
            "recordId": record["recordId"],
            "result": "Ok",  # or "Dropped" / "ProcessingFailed"
            "data": base64.b64encode(json.dumps(payload).encode()).decode()
        })
    return {"records": output}
```
Each record must be marked `Ok`, `Dropped`, or `ProcessingFailed` — Firehose handles buffering, retries, and final delivery.


### Pattern 3: DynamoDB Streams → Lambda

Reacts to item-level changes (INSERT/MODIFY/REMOVE) in near real-time — a common way to implement **change data capture (CDC)**, materialized views, search index syncing, or cross-region replication logic.

```python
def handler(event, context):
    for record in event["Records"]:
        if record["eventName"] == "INSERT":
            new_item = record["dynamodb"]["NewImage"]
            index_in_opensearch(new_item)
        elif record["eventName"] == "REMOVE":
            old_item = record["dynamodb"]["OldImage"]
            remove_from_opensearch(old_item)
```

### Pattern 4: SQS → Lambda

Not strictly "streaming" (no ordering guarantee unless FIFO), but a very common near-real-time processing pattern for decoupled workloads: producer pushes to a queue, Lambda consumes shortly after.
- **Visibility timeout** should be ≥ 6x the function timeout (AWS recommendation) to avoid duplicate processing before the first invocation completes.
- **FIFO queues** preserve order per message group and support exactly-once processing (within the queue's guarantees) — useful when ordering/deduplication matters.
- Batch size and **maximum batching window** (added to reduce invocation count for lower-throughput queues) are tunable.


### Common Data Transformation Tasks in These Pipelines

- **Format conversion**: raw text/CSV logs → structured JSON or Parquet.
- **Enrichment**: joining a stream record with reference data (e.g., a DynamoDB lookup table) before forwarding.
- **Filtering**: dropping irrelevant records early (e.g., in Firehose transformation, returning `Dropped`) to reduce downstream storage/processing cost.
- **Fan-out/routing**: publishing transformed records to multiple destinations (e.g., S3 for archival + OpenSearch for search + SNS for alerting) based on record content.
- **Aggregation windows**: while Lambda itself is stateless per invocation, near-real-time aggregation (e.g., rolling counts) is typically done by writing incremental state to DynamoDB or by using **Kinesis Data Analytics / Managed Service for Apache Flink** alongside Lambda for true windowed stream processing.

# 3. Use data stores in application development

## 3.1 High cardinality partition keys for balanced partition access

### Definition

A **high cardinality partition key** is a key attribute (in Amazon DynamoDB, the **partition key**, sometimes still called the "hash key") whose values have a **large number of distinct possibilities relative to the volume of data**, so that items are spread evenly across many different key values rather than clustering onto just a few. Cardinality here means "how many unique values exist for this attribute." Choosing a high-cardinality partition key is the primary technique for achieving **balanced partition access** — ensuring read/write traffic is distributed evenly across DynamoDB's underlying physical partitions instead of concentrating on one or a handful of "hot" partitions.

This matters because DynamoDB physically divides a table's data and throughput capacity across multiple partitions, and it routes each request based on the **hash of the partition key value**. If most of your traffic targets a small number of key values, those requests all land on the same physical partition(s), which have finite throughput — causing **throttling** even if the table's overall provisioned/on-demand capacity is far from exhausted.

### Why Cardinality Drives Partition Balance

- DynamoDB uses **consistent hashing** on the partition key value to decide which physical partition stores/serves an item.
- Each partition has its own throughput ceiling (historically ~3,000 RCU / 1,000 WCU per partition, though this is an internal implementation detail rather than a hard customer-facing number to design against blindly).
- **Low cardinality** (few distinct values, e.g., a `status` field with only `PENDING`/`COMPLETE`) means many items share the same key — all their traffic is forced onto very few partitions → a **"hot partition"**.
- **High cardinality** (e.g., a `userId`, `deviceId`, `orderId`, or UUID) spreads items — and their access traffic — across many distinct key values, which DynamoDB can then distribute across many physical partitions.

---

### Example: Low vs. High Cardinality

#### Poor choice (low cardinality) — hot partition risk
```
Partition Key: status   →  values: "PENDING", "SHIPPED", "DELIVERED"
```
If most current traffic queries/writes items with `status = "PENDING"`, all of that load hits one partition key value, regardless of how many total items exist in the table.

#### Better choice (high cardinality)
```
Partition Key: orderId   →  values: unique per order (millions of distinct values)
```
Each order's reads/writes are spread across a different key value, so traffic naturally fans out across partitions.

---

### Composite Strategies When the Natural Key Has Low Cardinality

Sometimes the most business-meaningful key (e.g., `status`, `date`, `tenantId` for a small number of tenants) is inherently low-cardinality, but you still need it for query patterns. Common mitigation techniques:

#### 1. Composite partition key with a high-cardinality suffix
Combine the low-cardinality attribute with something more unique:
```
PK = "STATUS#PENDING#<orderId>"
```
This distributes items instead of collapsing them all under `"PENDING"` — though it changes how you'd query "all pending orders" (would need a GSI or Query with a key-condition prefix strategy instead of an exact-match partition key).

#### 2. Write sharding (adding a random or calculated suffix)
For a genuinely low-cardinality but high-throughput key (e.g., a single popular `productId` receiving huge write volume), append a random shard number:
```
PK = "PRODUCT#1234#<shard 0-9>"
```
Reads then need to **fan out across all shard values** and merge results client-side — a common trade-off: better write distribution at the cost of more complex reads.

#### 3. Use a Global Secondary Index (GSI) with a different, higher-cardinality key
If your primary access pattern needs a low-cardinality field, keep the base table's partition key high-cardinality (e.g., `orderId`) and create a **GSI** with the lower-cardinality attribute as its partition key — accepting that the GSI itself may need its own sharding strategy if it becomes hot.

### Symptoms of Poor Cardinality / Hot Partitions

- **`ProvisionedThroughputExceededException`** or throttling even though the table's aggregate consumed capacity is well under its provisioned/on-demand limits.
- Uneven **`ConsumedReadCapacityUnits`/`ConsumedWriteCapacityUnits`** when examined per access pattern (visible via CloudWatch Contributor Insights for DynamoDB, which identifies the most-accessed keys).
- Latency spikes concentrated around specific key values or time windows (e.g., a `date`-based key hot on "today's" value).

## 3.2 diferenças entre as operações de consulta e varredura

### Definição

No Amazon DynamoDB, **Query (consulta)** e **Scan (varredura)** são as duas operações principais para ler múltiplos itens de uma tabela ou índice, mas funcionam de formas fundamentalmente diferentes. **Query** busca itens usando o valor exato da **chave de partição** (e, opcionalmente, condições sobre a **chave de classificação**), lendo apenas os itens que pertencem àquela partição específica. **Scan** lê **todos os itens da tabela (ou índice) inteira**, item por item, aplicando filtros somente depois de já ter lido os dados — o que a torna muito mais cara e lenta em tabelas grandes.

Entender essa diferença é essencial para desenhar tabelas e padrões de acesso eficientes no DynamoDB, já que o custo em capacidade de leitura (RCU) e a latência dependem diretamente de qual operação é usada.


### Comparação Direta

| Aspecto | Query | Scan |
|---|---|---|
| Como localiza os dados | Usa o valor da chave de partição (hash) diretamente | Percorre a tabela inteira, item a item |
| Eficiência | Alta — lê apenas os itens da partição relevante | Baixa — lê todos os itens, mesmo que a maioria seja descartada pelo filtro |
| Uso de RCU (capacidade de leitura) | Proporcional apenas aos itens retornados/lidos daquela partição | Proporcional ao **tamanho total da tabela/índice**, independentemente do filtro |
| Suporte a condições na chave de classificação | Sim (`=`, `<`, `>`, `BETWEEN`, `begins_with`, etc.) | Não — filtros em Scan são aplicados **após** a leitura, não reduzem o custo |
| Ordem dos resultados | Ordenados pela chave de classificação (crescente por padrão, pode inverter) | Sem ordem garantida |
| Paralelização | Não aplicável da mesma forma | Suporta **Parallel Scan** (dividir em segmentos e ler simultaneamente) |
| Caso de uso típico | "Buscar todos os pedidos do cliente X" | "Buscar todos os itens da tabela que atendem a uma condição arbitrária" (uso raro e geralmente desaconselhado em produção) |


### Exemplo: Query

```python
import boto3

table = boto3.resource("dynamodb").Table("Orders")

response = table.query(
    KeyConditionExpression="customerId = :cid AND orderDate > :since",
    ExpressionAttributeValues={
        ":cid": "CUST#123",
        ":since": "2026-01-01"
    }
)
items = response["Items"]
```
- `KeyConditionExpression` **precisa** incluir a chave de partição com igualdade (`=`).
- Pode opcionalmente restringir a chave de classificação com operadores de comparação.
- Um `FilterExpression` adicional pode ser aplicado, mas **atua sobre os itens já lidos pela Query** (ainda consome RCU dos itens filtrados, só não os retorna).

### Exemplo: Scan

```python
response = table.scan(
    FilterExpression="attribute_exists(overdue) AND overdue = :val",
    ExpressionAttributeValues={":val": True}
)
items = response["Items"]
```
- Não há chave de partição envolvida — a operação lê a tabela inteira.
- O `FilterExpression` só reduz o que é **retornado**, não o que é **lido/cobrado**.


### Quando Usar Cada Uma

#### Use Query quando:
- Você conhece o valor da chave de partição do item ou grupo de itens desejado.
- O padrão de acesso foi modelado (design orientado a acesso) para que a maioria das operações de leitura seja uma Query — esse é o padrão recomendado no DynamoDB.
- Você precisa de resultados ordenados pela chave de classificação.

#### Use Scan quando:
- É necessário examinar a tabela inteira (ex.: exportação de dados, tarefas administrativas, migração, análise ad-hoc).
- Não é uma operação de leitura frequente ou sensível à performance/custo.
- Idealmente combinada com **Parallel Scan** para reduzir o tempo total, embora isso aumente o consumo de capacidade em paralelo.


### Técnicas Para Evitar Scans Desnecessários

- **Modelagem orientada a acesso (single-table design ou não)**: desenhar chaves de partição/classificação e Índices Secundários Globais (**GSI**) e Locais (**LSI**) de forma que os padrões de acesso mais comuns sempre possam ser resolvidos via Query.
- **GSI (Global Secondary Index)**: permite consultar por um atributo diferente da chave primária da tabela, mantendo a operação como Query em vez de Scan.
- **Sparse indexes**: criar um GSI que só inclui itens com um determinado atributo presente, útil para consultas de "itens que atendem a uma condição rara" sem recorrer a Scan.

## 3.3 Database consistency models

### Definition

A **consistency model** defines the guarantees a database makes about **when and whether a read will reflect the most recently completed write**, particularly in distributed systems where data is replicated across multiple nodes/locations for availability and durability. Because replication takes some (even if tiny) amount of time, a distributed database has to make an explicit trade-off between **consistency** (always reading the latest data), **availability** (always being able to serve a read/write), and **latency/performance** — this trade-off is formalized by the **CAP theorem**. AWS data stores expose different consistency models, and several (notably DynamoDB) let you choose per-request.


### Core Models

#### Strong Consistency

- A read is guaranteed to return the result of the **most recently completed write**, regardless of which replica serves it.
- Requires coordination between replicas (or reading from a single authoritative source) before returning a result — typically **higher latency** and, under network partitions, may sacrifice availability to preserve correctness.
- Example: DynamoDB's **strongly consistent reads** (`ConsistentRead=True`), RDS reads against the **primary/writer instance**.

#### Eventual Consistency

- A read **might** return stale (not-yet-replicated) data immediately after a write, but if no further writes occur, all replicas will **eventually converge** to the same value.
- Lower latency, higher availability, and better scalability, since reads can be served by any replica without waiting for full replication.
- Example: DynamoDB's **default read behavior** (eventually consistent reads), reading from an **RDS read replica**, S3's (now largely resolved, see below) historical read-after-write behavior for overwrite/delete operations.

#### Read-Your-Writes Consistency

- A specific guarantee (sometimes considered a middle ground) that **the same client/session** that performed a write will see that write on its own subsequent reads, even if other clients might briefly see stale data.
- Common in session-based application designs — e.g., routing a user's reads to the primary right after they perform a write, then falling back to replicas afterward.

#### Causal Consistency

- Guarantees that operations which are **causally related** (e.g., a reply that depends on reading an earlier post) are seen by all nodes in the correct order, while unrelated (concurrent) operations may be seen in different orders by different nodes.
- Less commonly surfaced directly as a selectable option in AWS managed services, but relevant conceptually when reasoning about ordering guarantees in distributed systems (e.g., DynamoDB Streams preserving per-partition-key order).


### AWS Service Examples

#### Amazon DynamoDB
- **Eventually consistent reads** (default): may not reflect the very latest write, consumes **half the read capacity** of a strongly consistent read of the same item, and typically converges within a second.
- **Strongly consistent reads** (`ConsistentRead=True`): always reflects the latest successful write, consumes full RCU, and **is not supported on Global Secondary Indexes** (GSIs are inherently eventually consistent because they're a separate, asynchronously updated data structure).
- **Global Tables** (multi-region replication): eventually consistent across regions, using **last-writer-wins** conflict resolution based on timestamps for concurrent writes to the same item in different regions.
- **Transactions** (`TransactWriteItems`/`TransactGetItems`): provide **ACID guarantees** (including strong consistency) across multiple items/tables within a single region, at higher cost (double the WCU/RCU) and latency.

#### Amazon S3
- S3 provides **strong read-after-write consistency** for all operations (PUTs of new objects, overwrites, and deletes) — this has been the case since December 2020, replacing the older eventual-consistency-for-overwrites model. A common outdated exam misconception is that S3 is "eventually consistent" — it no longer is, for standard operations.

#### Amazon RDS
- The **primary/writer instance** is always strongly consistent (single source of truth for a given DB engine's transaction model — subject to the engine's own isolation level, e.g., PostgreSQL/MySQL's transaction isolation levels).
- **Read replicas** are **eventually consistent** — asynchronous replication means a replica can lag behind the primary by some replication delay, which can spike under heavy write load.
- **Aurora** offers similar eventual consistency on read replicas, but with typically much lower replication lag (often single-digit milliseconds) due to its storage-layer replication architecture, and supports up to 15 read replicas.

#### Amazon ElastiCache
- Acts as a cache **in front of** a primary data store — consistency between the cache and the underlying database is an **application-level responsibility** (e.g., cache invalidation/TTL strategy), not something the cache itself guarantees relative to the source of truth.

### Choosing a Consistency Model — Trade-offs

| Priority | Choose |
|---|---|
| Absolute correctness (e.g., financial balance, inventory count before checkout) | Strong consistency |
| Maximum read throughput/lowest latency, and staleness of a fraction of a second is acceptable | Eventual consistency |
| A user must immediately see their own change (e.g., "I just updated my profile") | Read-your-writes pattern (route to primary or use strong reads briefly after write) |
| Global low-latency reads across regions, and last-writer-wins conflict resolution is acceptable | Eventually consistent multi-region replication (e.g., DynamoDB Global Tables) |


## 3.4 Defining Amazon DynamoDB keys and indexing

### Definition

**DynamoDB keys and indexes** are the mechanisms that determine how items are physically organized, uniquely identified, and made queryable in a table. Every DynamoDB table requires a **primary key** — either a **simple primary key** (partition key alone) or a **composite primary key** (partition key + sort key) — which uniquely identifies each item and drives how data is distributed across partitions. Beyond the primary key, DynamoDB supports **secondary indexes** (Local and Global) that let you query the same data through alternate access patterns without a full table scan.

Because DynamoDB is a NoSQL, schema-flexible database with no server-side joins, **key and index design is done up front, driven by the application's known access patterns** — this is fundamentally different from relational database design, where indexes are often added incrementally as query needs emerge.


### Primary Key Types

#### Simple Primary Key (Partition Key only)
- A single attribute uniquely identifies each item.
- Example: `userId` as the sole key — each `userId` maps to exactly one item.
- Best when each entity has no natural "sub-items" to group under it.

#### Composite Primary Key (Partition Key + Sort Key)
- Two attributes together uniquely identify each item: items sharing the same partition key are grouped together and **ordered by the sort key**.
- Example: `PK = customerId`, `SK = orderDate` — all orders for a customer are stored together, sortable/queryable by date.
- Enables rich Query operations: exact match on partition key + range/comparison conditions on sort key (`BETWEEN`, `>`, `<`, `begins_with`).

```python
table.query(
    KeyConditionExpression="customerId = :cid AND begins_with(orderId, :prefix)",
    ExpressionAttributeValues={":cid": "CUST#1", ":prefix": "ORD#2026"}
)
```

### Secondary Indexes

#### Local Secondary Index (LSI)
- Uses the **same partition key** as the base table but a **different sort key**.
- Must be created **at table creation time** — cannot be added later.
- Shares the base table's read/write capacity (in provisioned mode) and storage; **limited to 5 LSIs per table**.
- Supports both eventually consistent **and strongly consistent** reads (unlike GSIs).
- Use case: you need to query the same partition-key group of items but sorted/filtered by a different attribute — e.g., base table sorted by `orderDate`, LSI sorted by `orderTotal`, both scoped to the same `customerId`.

#### Global Secondary Index (GSI)
- Can use a **completely different partition key (and optionally sort key)** than the base table — effectively a separate, independently queryable "view" of the table.
- Can be **added or removed at any time** after table creation.
- Has its **own provisioned throughput** (in provisioned capacity mode) and **its own storage**.
- **Always eventually consistent** — updated asynchronously after the base table write, so a GSI read can briefly lag behind the base table.
- **Limited to 20 GSIs per table** (soft limit, can be raised).
- Use case: the base table is keyed by `orderId`, but you also need to frequently query "all orders for a given customer" or "all orders with a given status" — create a GSI with `customerId` (or `status`) as its partition key.

```python
table.query(
    IndexName="StatusIndex",
    KeyConditionExpression="orderStatus = :s",
    ExpressionAttributeValues={":s": "PENDING"}
)
```

### Choosing Between LSI and GSI

| | LSI | GSI |
|---|---|---|
| Partition key | Same as base table | Can be different |
| Sort key | Different from base table | Can be different or omitted |
| Created | Only at table creation | Anytime |
| Consistency | Eventually or strongly consistent | Eventually consistent only |
| Capacity | Shares base table's capacity | Has its own capacity |
| Max per table | 5 | 20 (default soft limit) |

**Rule of thumb**: if you know all your access patterns up front and they all stay within the same partition-key grouping, LSIs can work; but GSIs are more flexible and far more commonly used in real designs since they can be added later and support entirely different query dimensions.


### Projection Types (What Attributes an Index Stores)

When creating an index, you choose which attributes get copied into it:

- **`KEYS_ONLY`** — only the index's own key attributes plus the base table's primary key. Smallest, cheapest storage.
- **`INCLUDE`** — key attributes plus a specified subset of other non-key attributes.
- **`ALL`** — every attribute from the base table is projected. Most flexible for querying directly from the index, but highest storage cost (duplicates the full item).

Choosing `KEYS_ONLY`/`INCLUDE` over `ALL` reduces storage and write costs but may force an extra `GetItem` back to the base table if the query needs attributes not projected into the index.


### Sparse Indexes

A **sparse index** is a GSI where only items that actually contain the index's key attribute(s) get included — items missing that attribute are simply omitted from the index. This is useful for modeling "find only the items matching a rare condition" (e.g., a GSI on an `overdue` attribute that's only set on overdue orders) without needing a Scan or filter over the whole table.


### Key Design Best Practices

- Design keys around **known, concrete access patterns**, not around the entity's natural attributes alone — a common technique is starting from a list of required queries and working backward to the key schema.
- Use **composite/compound key values** (e.g., `"CUSTOMER#123"`, `"ORDER#456"`) to support **single-table design**, where multiple entity types share one table and are distinguished by key prefixes — reducing the number of tables and enabling certain items to be queried together efficiently.
- Ensure the partition key has **high cardinality** to avoid hot partitions (see 3.1).
- Use a sort key to enable **range queries and hierarchical/relationship modeling** (e.g., all order items under one order, all comments under one post) within a single partition.

## 3.5 Serializing and deserializing data to provide persistence to a data store

### Definition

**Serialization** is the process of converting an in-memory data structure (an object, dictionary, struct, etc., used by your application code) into a format — text or binary — that can be stored persistently or transmitted over a network. **Deserialization** is the reverse: reconstructing that in-memory data structure from the stored/transmitted format. In application development against AWS data stores, serialization/deserialization is the bridge between your programming language's native objects and whatever wire/storage format a given service actually persists (JSON documents, DynamoDB's typed attribute format, binary blobs, Avro/Parquet for analytics, etc.).

This matters because different AWS data stores expect (or produce) different formats, and choosing the wrong format or doing conversion inefficiently can cause bugs (type mismatches, precision loss), bloated storage, or unnecessary compute/latency overhead.


### DynamoDB's Attribute Value Format

DynamoDB does not store plain JSON — it stores each attribute wrapped in a **typed attribute value** structure. The low-level API represents this explicitly:

```json
{
  "id": {"S": "123"},
  "amount": {"N": "49.99"},
  "inStock": {"BOOL": true},
  "tags": {"SS": ["sale", "featured"]},
  "metadata": {"M": {"color": {"S": "blue"}}}
}
```

Common type descriptors: `S` (string), `N` (number, stored as a string to preserve precision), `B` (binary), `BOOL`, `NULL`, `M` (map), `L` (list), `SS`/`NS`/`BS` (string/number/binary sets).

#### High-level SDK serializers/deserializers
Because hand-writing this typed format is tedious and error-prone, AWS SDKs provide helpers:

**Python (boto3) — `TypeSerializer` / `TypeDeserializer`:**
```python
from boto3.dynamodb.types import TypeSerializer, TypeDeserializer

serializer = TypeSerializer()
deserializer = TypeDeserializer()

item = {"id": "123", "amount": Decimal("49.99"), "inStock": True}
dynamo_item = {k: serializer.serialize(v) for k, v in item.items()}

python_item = {k: deserializer.deserialize(v) for k, v in dynamo_item.items()}
```

**Or, more commonly, use the resource-level API** (`boto3.resource("dynamodb")`), which serializes/deserializes automatically:
```python
table.put_item(Item={"id": "123", "amount": Decimal("49.99")})  # auto-serialized
response = table.get_item(Key={"id": "123"})  # auto-deserialized back to a dict
```

**Node.js — `@aws-sdk/util-dynamodb`:**
```javascript
const { marshall, unmarshall } = require("@aws-sdk/util-dynamodb");

const dynamoItem = marshall({ id: "123", amount: 49.99, inStock: true });
const jsObject = unmarshall(dynamoItem);
```

#### Important type-handling details
- **Numbers must use `Decimal`** in Python (not native `float`) when working with boto3's resource API, to avoid floating-point precision issues — a very common runtime error (`TypeError: Float types are not supported`).
- **Empty strings/sets** have historically had restrictions (empty string values are now allowed for non-key attributes, but empty sets are still not allowed) — worth validating before writes.
- **Binary attributes (`B`)** require base64 encoding/decoding when working with the low-level API or transmitting over JSON-based transports (e.g., API Gateway payloads).


### JSON — The Common Interchange Format

Most application-facing data (API requests/responses, S3-stored documents, SQS/SNS message bodies, EventBridge events) uses **JSON** as the serialization format because it's human-readable, language-agnostic, and natively supported by nearly every SDK.

```python
import json

data = {"orderId": "123", "total": 49.99}
serialized = json.dumps(data)        # → '{"orderId": "123", "total": 49.99}'
deserialized = json.loads(serialized)  # → back to a dict
```

Caveats:
- JSON has **no native `Decimal`/`Date` type** — timestamps are usually serialized as ISO 8601 strings or epoch numbers by convention, not automatically.
- Custom objects (e.g., a domain model class) typically need a custom encoder/decoder (`json.JSONEncoder` subclass in Python, or a `replacer`/`reviver` function in JavaScript's `JSON.stringify`/`JSON.parse`) to serialize cleanly.


### Binary/Columnar Formats for Analytics and Large-Scale Storage

For data lakes and analytics workloads (commonly landing in **S3**, queried via **Athena**, **Redshift Spectrum**, or **Glue** jobs), more efficient binary/columnar serialization formats are preferred over JSON/CSV:

- **Apache Parquet** — columnar storage, excellent compression, efficient for analytical (column-scan) queries; widely recommended for S3-based data lakes.
- **Apache Avro** — row-based binary format with embedded schema, good for write-heavy streaming pipelines and schema evolution.
- **ORC** — another columnar format, often used with Hive/Presto-family query engines.

AWS **Glue** jobs and **Kinesis Data Firehose** (via its format-conversion feature) can convert incoming JSON/CSV records into Parquet/ORC automatically as part of an ingestion pipeline, reducing storage cost and improving query performance downstream.


### Object/Blob Storage (S3) Serialization Choices

Since S3 just stores bytes with a key and doesn't enforce structure, the application decides the serialization format entirely:
- Plain **JSON files** for configuration, small documents, logs.
- **Compressed formats** (gzip, Snappy) to reduce storage/transfer cost for large text-based payloads.
- **Parquet/Avro** for structured, queryable datasets.
- **Native binary formats** (images, video, model checkpoints, pickled/serialized ML models) stored as opaque blobs, with the application responsible for correct encode/decode logic on both write and read paths.


### Practical Lambda Example: Round-Trip Serialization

```python
import json
import boto3
from decimal import Decimal
from boto3.dynamodb.conditions import Key

table = boto3.resource("dynamodb").Table("Orders")

def handler(event, context):
    body = json.loads(event["body"])              # deserialize incoming JSON (API Gateway)
    item = {
        "orderId": body["orderId"],
        "total": Decimal(str(body["total"]))       # convert float → Decimal for DynamoDB
    }
    table.put_item(Item=item)                      # boto3 serializes to DynamoDB format

    response = table.get_item(Key={"orderId": body["orderId"]})
    stored_item = response["Item"]                 # boto3 deserializes back to a dict
    stored_item["total"] = float(stored_item["total"])  # convert Decimal → float for JSON

    return {"statusCode": 200, "body": json.dumps(stored_item)}  # serialize outgoing JSON
```

### Common Exam-Relevant Gotchas

- **DynamoDB's resource-level SDK API (Python `boto3.resource`, high-level clients in other SDKs) handles serialization/deserialization automatically**, while the **low-level client API requires manually wrapping values in typed attribute descriptors (`S`, `N`, `M`, etc.)** — recognize which API a code sample is using.
- **Python `float` values are rejected by boto3's DynamoDB resource API** — must convert to `Decimal` before writes, and back to `float`/`int` for JSON responses (since `Decimal` isn't natively JSON-serializable either).
- **Binary data must be base64-encoded** when passed through JSON-based transports (API Gateway, SNS, SQS message bodies).
- For **large-scale analytics pipelines**, converting JSON/CSV to **Parquet/ORC** (often via Glue or Firehose format conversion) is a standard, frequently tested optimization for both storage cost and query performance in S3-based data lakes.
- **Schema evolution** matters for long-lived serialized data — formats like Avro carry an embedded schema and support evolving fields more gracefully than raw JSON or fixed binary structs, relevant when data stored today must remain readable by future code versions.

## 3.6 Use, manage, and maintain data stores

### Definition

**Using, managing, and maintaining data stores** covers the operational lifecycle of an AWS-hosted database or storage service beyond initial data modeling — provisioning capacity, applying updates and patches, monitoring health, backing up and restoring data, controlling access, and scaling the store as demand changes. For application developers, this means understanding which of these responsibilities AWS handles automatically (as part of a managed service) versus which configuration choices and operational tasks remain the developer/operator's responsibility.


### Provisioning and Capacity Management

#### DynamoDB
- **On-Demand capacity mode**: no capacity planning required — DynamoDB scales automatically to match traffic; billed per request. Best for unpredictable or spiky workloads.
- **Provisioned capacity mode**: you specify Read/Write Capacity Units (RCU/WCU); can be paired with **Auto Scaling** (adjusts provisioned capacity within min/max bounds based on a target utilization percentage) to balance cost and performance.
- Switching between modes is supported (with some cooldown/limits) as workload patterns change.

#### RDS / Aurora
- Choose **instance class** (compute/memory) and **storage type** (General Purpose SSD, Provisioned IOPS, magnetic — legacy) based on workload.
- **Aurora Serverless v2** scales compute capacity automatically within configured ACU (Aurora Capacity Unit) bounds, removing manual instance-sizing decisions for variable workloads.
- **Read replicas** can be added/removed to scale read throughput horizontally.

#### ElastiCache
- Choose node type/size and cluster topology (cluster mode enabled/disabled for Redis) up front; scaling requires resizing nodes or adding shards, which can involve some downtime or careful online resizing depending on engine/mode.


### Patching and Version Management

- **RDS** (non-Aurora engines): AWS manages OS-level patching; you control the **database engine minor/major version** and **maintenance window** during which patches are applied. Minor version upgrades can often be automatic; major version upgrades require an explicit action and testing due to potential breaking changes.
- **Aurora**: similar model, with in-place minor version upgrades and blue/green deployment support for safer major version upgrades.
- **DynamoDB**: fully managed — no OS/engine patching is exposed to the customer at all; it's entirely AWS's operational responsibility.
- **Self-managed databases on EC2**: full patching responsibility falls on the customer (OS and database engine) — a common point of contrast in shared-responsibility-model questions.


### Backup and Restore

| Service | Backup Mechanism |
|---|---|
| **DynamoDB** | **On-demand backups** (full table snapshot, retained until deleted) and **Point-in-Time Recovery (PITR)** (continuous backups enabling restore to any second in the last 35 days) |
| **RDS/Aurora** | **Automated backups** (daily snapshot + transaction logs, enabling point-in-time restore within the retention window, up to 35 days) and **manual DB snapshots** (retained until explicitly deleted) |
| **S3** | **Versioning** (retains prior object versions) combined with **lifecycle rules**; **Cross-Region Replication** for additional durability/DR |
| **ElastiCache (Redis)** | Automatic and manual **snapshots** (Redis only — Memcached has no native persistence/backup) |

A restore from an RDS/Aurora automated backup or snapshot creates a **new DB instance** — it does not restore in place, which affects endpoint/connection-string management in application design.


### Monitoring and Health

- **CloudWatch metrics** per service: DynamoDB (`ConsumedReadCapacityUnits`, `ThrottledRequests`, `SystemErrors`), RDS (`CPUUtilization`, `FreeStorageSpace`, `DatabaseConnections`, `ReplicaLag`), ElastiCache (`CacheHitRate`, `Evictions`, `CurrConnections`).
- **CloudWatch Alarms** trigger notifications (SNS) or automated actions (e.g., Auto Scaling policy changes) based on threshold breaches.
- **RDS Performance Insights** / **DynamoDB Contributor Insights**: deeper, query/key-level performance visibility beyond aggregate metrics — useful for diagnosing slow queries or hot partitions in production.
- **Enhanced Monitoring (RDS)**: OS-level metrics (CPU, memory, disk, process list) at higher granularity than standard CloudWatch metrics.


### Access Control and Security Maintenance

- **IAM policies** control who/what can call the data store's API (DynamoDB API actions, RDS API for administrative actions).
- **Database-native authentication** (username/password, or **IAM database authentication** for RDS/Aurora MySQL and PostgreSQL, which issues short-lived auth tokens instead of static passwords) controls actual data-plane access.
- **Encryption at rest**: enabled via AWS-managed or customer-managed KMS keys; for RDS, encryption **must be set at creation time** and cannot be enabled retroactively on an existing unencrypted instance (requires snapshot → encrypted copy → restore).
- **Encryption in transit**: enforced via SSL/TLS connection requirements (e.g., RDS's `rds.force_ssl` parameter, DynamoDB's HTTPS-only endpoints).
- **Secrets rotation**: **AWS Secrets Manager** can automatically rotate RDS/Aurora database credentials on a schedule, reducing long-lived static credential risk — commonly paired with Lambda-based rotation functions (many AWS-provided out of the box for RDS engines).
- **VPC security groups and subnet placement** control network-level access to RDS/ElastiCache instances (see also 2.1 for Lambda-side VPC access considerations).


### Maintenance Windows and Multi-AZ

- **Maintenance windows** (RDS/Aurora, ElastiCache) let you control **when** AWS applies patches/updates, minimizing impact on peak traffic.
- **Multi-AZ deployments** (RDS) maintain a synchronously replicated standby in a different AZ, providing automatic failover during instance failure or maintenance — distinct from read replicas (asynchronous, for read scaling, not automatic failover targets by default, though a replica can be manually promoted).
- **DynamoDB Global Tables** and **Aurora Global Database** extend this concept across **regions** rather than just AZs, for disaster recovery and low-latency global reads.


## 3.7 Manage data lifecycles

### Definition

**Managing data lifecycles** means applying policies that automatically move, transform, expire, or delete data as it ages or as its usage pattern changes — without requiring manual, ongoing intervention. Data typically becomes less frequently accessed over time ("hot" → "warm" → "cold" → "archive"), and different AWS storage/data services provide built-in lifecycle mechanisms so an application can optimize for cost, compliance, and performance automatically rather than through custom cron jobs or manual cleanup scripts.


### Amazon S3 — Lifecycle Rules and Storage Classes

S3 **Lifecycle configuration** lets you define rules, per prefix or tag, that automatically:
- **Transition** objects to a cheaper storage class after a set number of days.
- **Expire** (delete) objects after a set number of days.
- Clean up **incomplete multipart uploads** and **noncurrent versions** (when versioning is enabled).

#### Storage class progression (typical lifecycle path)

```
S3 Standard → S3 Standard-IA → S3 Glacier Instant Retrieval
           → S3 Glacier Flexible Retrieval → S3 Glacier Deep Archive → (expire/delete)
```

```json
{
  "Rules": [
    {
      "ID": "ArchiveOldLogs",
      "Filter": {"Prefix": "logs/"},
      "Status": "Enabled",
      "Transitions": [
        {"Days": 30, "StorageClass": "STANDARD_IA"},
        {"Days": 90, "StorageClass": "GLACIER"}
      ],
      "Expiration": {"Days": 365}
    }
  ]
}
```

#### S3 Intelligent-Tiering
- Automatically moves objects between access tiers (Frequent, Infrequent, Archive Instant Access, and optionally Archive/Deep Archive tiers) based on **observed access patterns**, without needing explicit day-based rules — useful when access patterns are unpredictable.


### Amazon DynamoDB — Time to Live (TTL)

- **TTL** lets you designate a Number attribute (storing a Unix epoch timestamp) on each item; DynamoDB automatically **deletes the item** shortly after that timestamp passes, at no additional write-capacity cost.
- Deletion isn't instantaneous — items are typically removed within **48 hours** of their TTL timestamp (background process), so applications needing exact-time deletion should filter expired-but-not-yet-purged items in their own read logic if precision matters.
- **DynamoDB Streams can capture TTL deletions** — useful for archiving expired items to S3 before they're purged, or triggering downstream cleanup logic via Lambda.
- Common use cases: session data, temporary tokens, event/log data with a defined retention period, shopping cart expiration.

```python
import time

table.put_item(Item={
    "sessionId": "abc123",
    "data": "...",
    "expiresAt": int(time.time()) + 3600  # TTL: 1 hour from now
})
```


### Amazon RDS / Aurora — Backup Retention and Snapshot Lifecycle

- **Automated backup retention period** (1–35 days) controls how long point-in-time recovery is available; older automated backups age out automatically.
- **Manual snapshots** persist indefinitely until explicitly deleted — no automatic lifecycle unless managed externally (e.g., via a Lambda function on a schedule, or **AWS Backup**).
- **AWS Backup** provides a centralized way to define backup **lifecycle policies** (transition to cold storage, retention period, cross-region copy) across RDS, DynamoDB, EFS, and other supported services from one place, rather than configuring each service's native backup settings separately.


### CloudWatch Logs — Retention Policies

- Each **Log Group** has a configurable **retention setting** (from 1 day up to 10 years, or "Never Expire").
- Without an explicit setting, logs are **retained indefinitely by default**, silently accumulating storage cost — a common real-world (and exam) gotcha.
- Logs can be exported to S3 (and then transitioned/archived via S3 lifecycle rules) for cheaper long-term retention than CloudWatch Logs' native storage pricing.


### Event/Message-Based Expiration

- **SQS message retention**: configurable from 60 seconds to 14 days; messages not consumed within that window are automatically deleted.
- **SNS**: no message retention/replay by default (fire-and-forget); undelivered messages to failed endpoints may be retried per a delivery policy but are not indefinitely stored.
- **Kinesis Data Streams retention**: default 24 hours, extendable up to 365 days (long-term/extended retention), controlling how long a consumer can "rewind" and reprocess data.


### Choosing the Right Mechanism

| Requirement | Mechanism |
|---|---|
| Automatically expire individual database records | DynamoDB TTL |
| Move infrequently accessed files to cheaper storage over time | S3 Lifecycle rules (or Intelligent-Tiering for unpredictable access) |
| Control how long point-in-time restore is available for a relational DB | RDS/Aurora automated backup retention period |
| Centralized, cross-service backup lifecycle and retention/compliance policy | AWS Backup |
| Prevent unbounded log storage growth | CloudWatch Logs retention setting |
| Control replay/reprocessing window for a stream | Kinesis retention period configuration |


## 3.8 Data caching services

### Definition

**Data caching services** store frequently accessed data in a fast, typically in-memory layer positioned between an application and its primary (slower, more expensive-per-request) data store, so that repeated reads can be served with lower latency and reduced load on the backing database. In AWS, caching is primarily provided by **Amazon ElastiCache** (Redis and Memcached), **Amazon DynamoDB Accelerator (DAX)** (a cache purpose-built for DynamoDB), and **API Gateway caching** (caching HTTP responses at the API layer) — each suited to different architectural positions in an application.


### Amazon ElastiCache

A managed, in-memory data store/cache supporting two engines with different capability sets.

#### Redis (OSS) / Valkey / ElastiCache for Redis
- Supports rich data structures: strings, hashes, lists, sets, sorted sets, streams, geospatial data.
- Supports **persistence** (RDB snapshots, AOF), **replication** (primary/replica), and **automatic failover** (Multi-AZ with cluster mode).
- Supports **cluster mode** (data sharded across multiple node groups) for horizontal scaling beyond a single node's memory limit.
- Supports **pub/sub messaging**, **transactions**, and **Lua scripting**.
- Because of persistence and replication, Redis is suitable as more than "just a cache" — e.g., session stores, leaderboards, real-time counters, rate limiting.

#### Memcached
- Simpler: only supports strings/basic key-value; no persistence, no replication, no built-in high availability.
- **Multi-threaded**, which can make better use of larger compute instances for pure caching workloads without needing replication.
- Best for simple, ephemeral caching where losing all cached data on a node failure is acceptable (data can be resiliently re-fetched from the primary source).

#### When to Choose Which
| Requirement | Choice |
|---|---|
| Need persistence, replication, complex data structures | Redis |
| Need multi-threaded, simple key-value cache, easy horizontal scaling of nodes | Memcached |
| Need pub/sub, sorted sets (e.g., leaderboards), geospatial queries | Redis |
| Session store surviving node failure | Redis (with replication) |


### Common Caching Patterns (Application-Level Cache Logic)

#### Lazy Loading (Cache-Aside)
The application checks the cache first; on a miss, it reads from the database and writes the result into the cache for next time.
```python
def get_user(user_id):
    cached = redis_client.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)

    user = db.get_item(Key={"userId": user_id})   # cache miss → read from DB
    redis_client.setex(f"user:{user_id}", 300, json.dumps(user))  # cache with TTL
    return user
```
- **Pros**: only requested data is cached (efficient memory use); resilient to cache node failures (falls back to DB).
- **Cons**: first request for any given key is always a "cache miss" (higher latency); cached data can become stale until TTL expiry or explicit invalidation.

#### Write-Through
The application writes to the cache **and** the database at the same time (or the cache writes through to the DB automatically, depending on architecture).
- **Pros**: cache is always up to date immediately after a write.
- **Cons**: added write latency (two writes per operation); cache may hold data that's never read (wasted memory) if written but not subsequently accessed.

#### TTL-Based Expiration
Setting a **time-to-live** on cached entries balances staleness against cache hit rate — shorter TTL means fresher data but lower hit rate and higher DB load; longer TTL means better performance but more staleness risk.


### Amazon DynamoDB Accelerator (DAX)

- A **DynamoDB-specific, purpose-built, write-through caching layer** that sits in front of a DynamoDB table, API-compatible with the DynamoDB SDK (minimal code changes required to adopt).
- Provides **microsecond** read latency for cached items, versus the typical single-digit-millisecond latency of DynamoDB itself.
- Two internal caches: an **item cache** (for `GetItem`/`BatchGetItem` results) and a **query cache** (for `Query`/`Scan` results).
- Handles **write-through** automatically — writes go through DAX to DynamoDB, keeping the item cache consistent, though the query cache uses its own separate TTL and isn't automatically invalidated by writes.
- Deployed as a **cluster** within a VPC, requiring a DAX-specific client (drop-in compatible with the DynamoDB SDK in supported languages).
- Best for **read-heavy or read-bursty workloads** on DynamoDB (e.g., a sudden traffic spike on a popular item) where adding read capacity or on-demand mode alone isn't enough to avoid latency spikes/hot-key throttling.

**DAX vs. ElastiCache in front of DynamoDB**: DAX is simpler to adopt (near drop-in) and handles write-through automatically for the item cache; a general-purpose ElastiCache cache requires the application to implement caching logic (cache-aside/write-through) itself, but is more flexible (can cache non-DynamoDB data too, more data structure options).


### API Gateway Caching

- API Gateway (REST APIs) can cache **responses** for a configured TTL (up to 1 hour), keyed by request parameters, reducing calls to the backend integration (e.g., a Lambda function) for identical repeated requests.
- Configured per stage, with an adjustable cache size (in GB) and per-method cache key/TTL overrides.
- Useful for public, relatively static API responses (e.g., a product catalog endpoint) where backend compute cost or latency reduction matters more than perfectly fresh data on every call.


### CloudFront (Content Delivery, Related Concept)

- Not a "database cache" in the traditional sense, but functions as a **caching layer for HTTP responses** at edge locations globally — relevant when an application serves cacheable content (static assets, or even API responses with appropriate cache headers) and needs geographically distributed low-latency delivery, reducing load on the origin (S3, ALB, API Gateway, custom origin).


## 3.9 Specialized data storage based on access patterns

### Definition

**Specialized data storage based on access patterns** is the principle of selecting a data store whose underlying architecture is optimized for *how* the data will actually be read and written — query shape, consistency needs, volume, relationship complexity, and latency requirements — rather than defaulting to one general-purpose database for every workload. AWS offers "purpose-built" databases precisely because a single database engine can't be simultaneously optimal for, say, millisecond key-value lookups, complex multi-table joins, graph traversals, and full-text search. Matching the access pattern to the right store is a core architectural decision in modern application design (sometimes summarized as "the right tool for the job," or "polyglot persistence").


### Access-Pattern-to-Service Mapping

| Access Pattern | AWS Service | Why |
|---|---|---|
| Key-value lookups at massive scale, single-digit-ms latency, simple item access | **DynamoDB** | Purpose-built key-value/wide-column store; horizontally scalable, predictable low latency |
| Complex relational queries, joins, multi-table transactions, strong schema | **Amazon RDS / Aurora** | Full SQL engine (PostgreSQL, MySQL, etc.), ACID transactions across tables |
| In-memory, sub-millisecond caching or ephemeral fast data structures | **ElastiCache (Redis/Memcached)** | In-memory engine, purpose-built for caching and fast data structures (see 3.8) |
| Highly connected data, relationship traversal (e.g., social graphs, fraud detection, recommendation engines) | **Amazon Neptune** | Native graph database (property graph via Gremlin/openCypher, RDF via SPARQL); efficient multi-hop traversal queries that are expensive in relational joins |
| Full-text search, log analytics, fuzzy/relevance-ranked search | **Amazon OpenSearch Service** | Inverted-index search engine; built for text search, log aggregation, and near-real-time analytics dashboards |
| Time-series data (IoT telemetry, metrics, sensor data) at high ingest rate | **Amazon Timestream** | Purpose-built time-series database; automatic tiering of recent (hot) vs. historical (cold) data, time-series-optimized queries (interpolation, smoothing) |
| Ledger/immutable, cryptographically verifiable transaction history | **Amazon QLDB** | Immutable, cryptographically verifiable transaction log — append-only ledger semantics |
| In-memory database requiring microsecond latency **and** durability/ACID for relational workloads | **Amazon MemoryDB for Redis** | Durable, Multi-AZ in-memory database (not just a cache) — for primary data stores needing Redis-level speed with durability |
| Massive-scale unstructured/semi-structured object storage (files, media, backups, data lake) | **Amazon S3** | Object storage; not a "database" per se, but the foundation for data lakes, often paired with Athena/Glue for query |
| Large-scale analytical (OLAP) queries across huge structured datasets | **Amazon Redshift** | Columnar, MPP (massively parallel processing) data warehouse, optimized for aggregate queries over large datasets rather than transactional single-row access |
| Shared file storage accessed concurrently by many compute instances (POSIX filesystem semantics) | **Amazon EFS** (or **FSx** for Windows/Lustre workloads) | Network file system, not a database, but relevant for access-pattern-driven storage choice when many compute nodes need shared, mutable file access |


### Deeper Look at Purpose-Built Options

#### Amazon Neptune (Graph)
- Best when the query itself is fundamentally about **relationships** — "friends of friends," "shortest path," "which accounts share a device with this fraudulent account" — queries that require many joins in a relational model but are natural, efficient traversals in a graph model.
- Supports **Gremlin** (property graph, imperative traversal) and **openCypher**, plus **SPARQL** for RDF-based graphs.

#### Amazon OpenSearch Service (Search/Log Analytics)
- Best when queries need **relevance ranking, fuzzy matching, faceted search, or free-text search** — e.g., an e-commerce product search box, or searching/aggregating application logs.
- Frequently paired with other stores in a **CQRS-like pattern**: the primary write path goes to DynamoDB/RDS, and a stream (DynamoDB Streams, Kinesis) feeds a Lambda function that indexes a searchable copy of the data into OpenSearch — because OpenSearch isn't typically used as the sole system of record.

#### Amazon Timestream (Time-Series)
- Best when data is naturally structured as **(timestamp, measurement, dimensions)** with high-volume, append-mostly writes and queries like "average CPU utilization per minute over the last 24 hours."
- Automatically manages hot/cold data tiering — recent data kept in memory for fast recent-data queries, older data moved to cheaper magnetic storage, with a unified query interface across both.

#### Amazon QLDB (Ledger)
- Best when an application needs a **complete, immutable, cryptographically verifiable history** of every change to data — e.g., financial transaction records, supply chain provenance — where "who changed what and when, provably" is a core requirement, not just an audit-log nice-to-have.

#### Amazon MemoryDB for Redis
- Distinguish from ElastiCache: MemoryDB is designed to be a **primary database**, not just a cache — it's durable (multi-AZ transactional log) while still offering Redis-level in-memory read/write performance, useful when an application's primary data store itself needs microsecond latency (e.g., real-time bidding, gaming leaderboards as the system of record rather than a cache of another DB).

#### Amazon Redshift (Analytical/OLAP)
- Best for **aggregate, scan-heavy analytical queries** across large historical datasets (BI dashboards, reporting) — the opposite access pattern from DynamoDB/RDS's typical transactional (OLTP), single-row-at-a-time access.
- Columnar storage and MPP architecture make it efficient at scanning/aggregating over billions of rows, at the cost of being poorly suited to high-frequency single-row transactional writes.


### Polyglot Persistence — Using Multiple Stores Together

Real applications commonly combine several of these, each handling the access pattern it's best at:
- **DynamoDB** as the system of record for transactional application data.
- **DynamoDB Streams → Lambda → OpenSearch** to keep a searchable copy in sync for full-text search features.
- **S3 + Athena/Redshift** for downstream analytics on the same data, decoupled from the transactional path.
- **ElastiCache/DAX** layered in front of the hot path for latency-sensitive reads.

This is a deliberate architectural trade-off: added complexity (multiple stores to keep in sync, eventual consistency between them) in exchange for each access pattern being served by a store genuinely well-suited to it, rather than forcing one general-purpose database to do everything adequately but nothing optimally.



