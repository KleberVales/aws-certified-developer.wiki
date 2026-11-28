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
## 3.2 Database consistency models
## 3.3 differences between query and scan operations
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

<P align="justify">Architectural patterns are reusable solutions to common design problems when building cloud applications. The AWS Developer exam expects you to recognize which pattern fits a given scenario and know the AWS services that implement it.</p>

---

### Monolithic Architecture

**Definition:** The entire application (UI, business logic, data access) is built and deployed as a single unit.

- **Pros:** Simple to develop, test, and deploy early on; easier debugging (single codebase).
- **Cons:** Hard to scale individual components, one bug can bring down the whole app, slow deployments as the app grows, technology lock-in.
- **AWS fit:** Often deployed on EC2 or Elastic Beanstalk as a single application.

---

### Microservices Architecture

<P align="justify">**Definition:** The application is broken into small, independent services, each responsible for a single business capability, communicating over the network (usually via APIs or messaging).

- **Pros:** Independent deployment and scaling, teams can use different languages/tech, fault isolation (one service failing doesn't necessarily crash others).
- **Cons:** Increased operational complexity, network latency between services, distributed data consistency challenges, requires strong monitoring/tracing.
- **AWS services:** ECS, EKS, Lambda, API Gateway, App Mesh, X-Ray (tracing), ECR (container registry).

---

### Event-Driven Architecture

<P align="justify">**Definition:** Components communicate by producing and consuming events rather than direct calls. Producers don't need to know who consumes the event.

- **Patterns:**
  - **Pub/Sub** — one event, many subscribers (SNS, EventBridge).
  - **Event streaming** — ordered, replayable event logs (Kinesis, MSK).
  - **Queue-based load leveling** — smooths bursty traffic (SQS).
- **Pros:** Loose coupling, scalability, resilience to spikes.
- **Cons:** Harder to trace a request end-to-end, eventual consistency, debugging complexity.
- **AWS services:** EventBridge, SNS, SQS, Kinesis, Lambda (as event consumer).

---

### Serverless Architecture

<P align="justify">**Definition:** Application logic runs in managed, ephemeral compute (functions) without provisioning or managing servers; you pay per invocation/execution time.

- **Pros:** No server management, automatic scaling (including to zero), pay-per-use billing.
- **Cons:** Cold starts, execution time limits, vendor lock-in, harder local testing/debugging.
- **AWS services:** Lambda, API Gateway, DynamoDB, Step Functions, Fargate (serverless containers), S3 (event triggers).

---

### Layered (N-tier) Architecture

<P align="justify">**Definition:** The application is divided into logical layers — typically presentation, application/business logic, and data — each layer only interacts with the layer directly below/above it.

- **Pros:** Clear separation of concerns, easier to reason about and test layers independently.
- **Cons:** Can introduce latency (calls pass through layers), risk of becoming a "layered monolith" if not deployed independently.
- **AWS fit:** Web tier (ALB + EC2/ECS), app tier, data tier (RDS/DynamoDB), often across multiple Availability Zones/subnets.

---

### Service-Oriented Architecture (SOA)

<P align="justify">**Definition:** A predecessor to microservices — services are larger-grained, often share a common communication layer (like an Enterprise Service Bus), and may share databases.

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

<P align="justify">Whether an application (or a component of it) is stateful or stateless drives major decisions about scaling, fault tolerance, session handling, and which AWS services to use. The exam frequently tests whether you can identify which approach fits a scenario and how to convert a stateful design into a scalable stateless one.

---

### Stateless Applications

<P align="justify">**Definition:** The server does not retain any client/session data between requests. Each request contains all the information needed to process it, and any server instance can handle any request.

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

<P align="justify">**Definition:** The server retains session or application state (e.g., in memory or on local disk) between requests, and typically expects the same server to service subsequent requests from the same client.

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

<P align="justify">**Key exam takeaway:** Externalizing state (to DynamoDB, ElastiCache, S3, or EFS) is the standard way to transform a stateful app into a stateless, horizontally scalable one.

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

<P align="justify">It's a common misconception that stateless architectures have no state at all. In reality, state still exists — it's just **externalized** from the compute layer into a dedicated, shared, durable service (database, cache, or storage) rather than kept in the memory/disk of the instance handling the request.


## 1.3 Tightly coupled and loosely coupled components

### Why This Matters

<P align="justify">Coupling describes how much one component depends on the internal details, availability, or timing of another. The exam expects you to recognize tightly coupled designs, understand why they're risky at scale, and know which AWS services decouple components.

---

### Tightly Coupled Components

<P align="justify">**Definition:** Components are directly dependent on each other — usually through direct, synchronous calls — such that a change or failure in one component directly and immediately affects the other.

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

<P align="justify">**Definition:** Components interact through well-defined interfaces or intermediaries (queues, event buses, APIs) without needing direct knowledge of each other's internal implementation, location, or availability at the exact same moment.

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

<P align="justify">Choosing between synchronous and asynchronous communication affects latency, scalability, resilience, and user experience. The exam tests whether you can pick the right pattern for a scenario and know which AWS services support each.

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

<P align="justify">**Definition:** The caller sends a request/message and continues without waiting for the work to complete. Processing happens independently, often via a queue, event, or workflow, and results (if needed) are delivered later.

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

<P align="justify">A very common real-world and exam pattern: the client-facing layer is **synchronous** (returns quickly, e.g., "request accepted"), while the actual heavy work happens **asynchronously** behind the scenes.

**Example flow:**
1. Client calls **API Gateway** synchronously.
2. API Gateway/Lambda validates the request and pushes a message to **SQS**, then immediately returns a `202 Accepted` response to the client.
3. A separate **Lambda (or ECS worker)** consumes from SQS and does the actual processing asynchronously.
4. The client can poll a status endpoint or receive a notification (e.g., via WebSocket, SNS, or email) when the async work finishes.

This pattern keeps the API responsive while still handling long-running or bursty work reliably.

## 1.5 Creating fault-tolerant and resilient applications in a programming language

### Why This Matters

<P align="justify">AWS resources fail — instances get replaced, network calls time out, throttling happens under load. The exam tests whether you know the coding techniques and AWS SDK features that make application code resilient to these failures, not just which services to use.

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

<P align="justify">- **Idempotency matters for retries** — if a retried operation isn't idempotent, retries can cause duplicate side effects (e.g., double-charging a customer). Use idempotency tokens where supported (e.g., `ClientRequestToken` in Step Functions, EC2 `RunInstances` `ClientToken`).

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

### Definition

<P align="justify">An **API (Application Programming Interface)** is a set of rules and protocols that allows software components to communicate with each other. In the context of AWS-hosted applications, APIs are often built to expose functionality, integrate services, and enable external or internal clients to interact with cloud-based systems.

### Core Concepts

- **API creation**  
  Designing endpoints, request/response formats, and authentication mechanisms. On AWS, this is commonly done using **Amazon API Gateway** or **AWS Lambda** with REST or GraphQL APIs.

- **API extension**  
  Adding new endpoints, enhancing existing functionality, or integrating with additional AWS services (like DynamoDB, S3, or SNS) without breaking backward compatibility.

- **API maintenance**  
  Ensuring APIs remain reliable, secure, and scalable. This includes versioning, monitoring with **Amazon CloudWatch**, and applying updates with minimal downtime.

---

### Best Practices

- **Versioning**  
  Maintain multiple versions of an API to avoid breaking existing clients. Example: `/v1/users` vs `/v2/users`.

- **Authentication & Authorization**  
  Use **AWS IAM**, **Cognito**, or OAuth 2.0 for secure access control.

- **Documentation**  
  Provide clear API docs using tools like **Swagger/OpenAPI** to help developers consume your API effectively.

- **Monitoring & Logging**  
  Track usage, latency, and errors with **CloudWatch** and **X-Ray**.

- **Scalability**  
  Use **serverless architectures** (Lambda + API Gateway) or **containerized services** (ECS/EKS) to handle variable workloads.

---

### Example: Creating a REST API with AWS Lambda & API Gateway

```python
import json

def lambda_handler(event, context):
    # Example endpoint: GET /hello
    return {
        "statusCode": 200,
        "body": json.dumps({"message": "Hello from AWS Lambda!"})
    }
```

This function can be deployed behind **Amazon API Gateway**, exposing it as an HTTPS endpoint.

---

### Why It Matters

<P align="justify">Creating, extending, and maintaining APIs is fundamental for building **cloud-native applications**. APIs act as the glue between microservices, third-party integrations, and client applications, ensuring flexibility and scalability in AWS-hosted systems.</p>



## 1.7 Unit tests in development environments

### Why This Matters
<P align="justify">The exam expects you to know how to test AWS-integrated code locally/in dev without incurring cost, hitting real production resources, or requiring full cloud deployment for every test cycle — including mocking AWS services and using local emulation tools.</p>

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

<P align="justify">**Messaging services** allow independent components of an application to communicate by sending and receiving discrete units of data ("messages") through an intermediary, rather than calling each other directly. The intermediary (a queue, topic, or event bus) temporarily holds messages, decoupling the producer (sender) from the consumer (receiver) in both time and location — the producer doesn't need the consumer to be available at the moment the message is sent, and the consumer processes messages at its own pace.</p>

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

<P align="justify">Every AWS service can be controlled through a **REST-based control/data plane API**. The **AWS SDKs** (for Python, Java, JavaScript/TypeScript, .NET/C#, Go, etc.) are language-specific libraries that wrap these underlying APIs, handling request signing, serialization, retries, and pagination so developers can call AWS services programmatically instead of crafting raw HTTP requests. Writing application code that interacts with AWS services means using an SDK (or, less commonly, the raw API/CLI) to create, read, update, and delete AWS resources and data as part of the application's normal execution — for example, reading/writing to DynamoDB, uploading to S3, or invoking another Lambda function.</p>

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


## 1.10 Manage streaming data using AWS services

### Definition

<P align="justify">**Streaming data** is a continuous, unbounded sequence of records generated in near real time (e.g., clickstream events, IoT sensor readings, application logs, financial transactions) that must be ingested, processed, and often analyzed with low latency, rather than arriving as a single, finite batch. Unlike a queue (SQS), where a message is typically removed once processed by one consumer, a **stream** retains an ordered, replayable log of records for a configurable retention period, allowing **multiple independent consumers** to read and reprocess the same data at their own pace. Handling streaming data on AWS means writing producer code to put records onto a stream and consumer code to read, process, and checkpoint progress through that stream.</p>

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

<P align="justify">**Amazon Q Developer** is AWS's generative AI–powered coding assistant, designed to support developers throughout the software development lifecycle — from writing and completing code, to reviewing, testing, upgrading, debugging, and troubleshooting AWS resources — using natural-language prompts inside supported IDEs, the AWS CLI, the AWS Management Console, and chat tools like Slack. It is Amazon's AI-powered coding assistant and the successor to AWS CodeWhisperer, originating as a rebrand and expansion of CodeWhisperer. For the exam, think of it as the AI pair-programmer that is deeply integrated with AWS services and IAM-based access, distinguishing it from generic code-completion tools.</p>

---

### 1. Core Capabilities

<P align="justify">Amazon Q Developer provides agentic coding — such as automatically generating features and performing refactors — cloud-aware chat, AWS CLI command generation, built-in security scans, and license-aware code completions. Key capabilities relevant to the exam:</p>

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

<P align="justify">As of 2026, AWS has been **shifting focus toward its newer AI development tool, Kiro**, and has begun sunsetting parts of the standalone Q Developer product line (IDE plugins and paid subscriptions) — new signups closed in mid-2026, though existing customers continue to receive support for a transition period. This is a very recent, evolving situation, so if this topic is important for exam-day accuracy, verify AWS's current documentation for the latest state of Amazon Q Developer's availability and successor tooling.</p>

## 1.12 Use Amazon EventBridge to Implement Event-Driven Patterns 

### Definition

<P align="justify">**Amazon EventBridge** is a serverless **event bus** service that receives events from AWS services, custom applications, and SaaS partners, then routes those events to one or more targets based on **rules** you define — without the event producer needing to know anything about the consumers. It is the core AWS service for implementing **event-driven architecture**: producers publish events describing "something that happened" (e.g., an order was created, a file was uploaded), and EventBridge decides, based on rule-matching, which target(s) should be invoked in response — enabling loosely coupled, choreographed communication between independent components.</p>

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

<P align="justify">A **third-party service integration** is any dependency your application code calls outside of AWS-managed services — external APIs, payment processors, SaaS platforms, partner systems — that you don't control and whose availability, latency, and behavior can't be guaranteed by AWS SLAs. Implementing **resilient application code** for these integrations means designing your code so that failures, slowness, or unavailability of the third-party service degrade gracefully instead of cascading into failures of your own application. This builds directly on general fault-tolerance concepts (Skill 1.1.5) but focuses specifically on the added risk of depending on systems entirely outside AWS's and your organization's control.</p>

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

### What is AWS Lambda

AWS Lambda is a serverless computing service from AWS, where you run code without provisioning or managing servers.

**What Lambda does for you**

- No provisioning: you don't create EC2 instances, install operating systems, or patch security.
- Automatic scaling: from zero to thousands of simultaneous executions, as needed.
- Pay-as-you-go billing: you pay for the number of invocations and execution time (in milliseconds), not for idle server time.
- Managed high availability: AWS automatically distributes executions across multiple Availability Zones.

**What you send to Lambda:**

- The code (runtime: Python, Node.js, Java, etc.),
- The configuration (memory, timeout, environment variables, layers),
- The trigger (API Gateway, S3, SQS, EventBridge, etc.),
- The permissions (IAM execution role).

AWS takes care of the rest: provisioning, scaling, patching, isolation.

### Accessing private resources in your VPC

<p align="justify">To access private resources in your VPC, you need to "connect" the Lambda function to your VPC and correctly configure the permissions for the execution function and the security group.</p>

**Core Principle: Hyperplane ENI and IAM Permissions**

<p align="justify">By default, Lambda functions run in a Lambda-managed VPC and do not have access to their own VPC. To access private resources, you must associate the function with the specified VPC and select private subnets and security groups.</p>

<p align="justify">The underlying implementation mechanism is that the Lambda service creates a Hyperplane Elastic Network Interface (Hyperplane ENI) in your subnet, which serves as a network bridge between the function and the VPC resources. For Lambda to create this ENI, the function's execution role must have the relevant EC2 permissions. The simplest way is to attach the AWSLambdaVPCAccessExecutionRole managed policy.</p>

**Security Best Practices: Principle of Least Privilege**

<p align="justify">The AWSLambdaVPCAccessExecutionRole policy contains permissions to create and delete ENIs. However, your function code also inherits these permissions, meaning your business code can implicitly call EC2 APIs (e.g., delete ENIs) that you don't want it to have permission for.</p>

<p align="justify">The best practice is to add an explicit deny policy to the execution role, using the lambda:SourceFunctionArn condition key, allowing only the Lambda service itself to perform these EC2 operations (to create ENIs), denying calls initiated by the function code.</p>

**Crucial Distinction: Internet Access vs. Access to Private Resources**

<p align="justify">Connecting the function to a public subnet does not grant the function internet access. If the function is only connected to a VPC, it will lose its original ability to directly access the public internet. If you need to access both private resources in the VPC and the public internet, you will need to configure a NAT Gateway in the VPC and route traffic from the private subnet to the NAT Gateway.</p>

**Other Important Points**

<p align="justify">Private Subnets: To access private resources, select private subnets. If you select a public subnet, the function will not yet have a public IP address and will not be able to access the internet.</p>

<p align="justify">ENI Reuse: If multiple functions are configured with the same subnet and security group combination, Lambda will reuse the same Hyperplane ENI to reduce creation overhead and cold startup time.</p>

<p align="justify">Startup Status: When configuring a VPC for the first time, the function will be in the Pending state until the Hyperplane ENI is created, at which point it cannot be invoked until the configuration is complete and it transitions to the Active state.</p>

## 2.2 Configuring Lambda functions by defining variables and environment parameters

### Lambda functions

<p align=”justify”>Lambda functions are blocks of code that you write and run on the AWS Lambda platform, and they are not stored within your VPC. Lambda is a fully managed serverless computing service provided by AWS, where your code runs in a secure and isolated runtime environment, automatically created and managed by the Lambda service.</p>

**Where is the function located?**

<p align=”justify”>Storage location: After you create a function in the AWS Lambda console, upload the code, and configure it, it becomes a Lambda service resource, belonging to the AWS Lambda service, not your VPC account.</p>

<p align=”justify”>Execution environment: When the function is triggered, Lambda automatically allocates an isolated execution environment for it. This environment can be reused (i.e., "hot boot"), but AWS fully manages its creation and destruction.</p>

### Variables and Environment parameters

<p align=”justify”>"Variables" and "environment parameters" essentially refer to the same thing: Lambda Environment Variables. These are a set of key-value pairs stored in the function's configuration, and their main purpose is to allow you to adjust the function's behavior without modifying the code.</p>

**key-value pairs**

<p align=”justify”>In the Lambda configuration, you can define custom key-value pairs (such as DB_HOST and LOG_LEVEL). The "variable" here refers to the key name, and the "parameter" refers to the specific value or the configuration as a whole. The Lambda runtime environment will pass these key-value pairs to your code, and you can read these values ​​using standard programming language methods (such as os.environ in Python or process.env in Node.js).</p>

<p align=”justify”>It's important to note that, in addition to the variables you've customized, the Lambda runtime environment also automatically sets some system-reserved environment variables (such as AWS_REGION, AWS_LAMBDA_FUNCTION_NAME, etc.), which you cannot modify and which are used to provide information about the function's execution context.</p>

###  Configuring Lambda functions

<p align=”justify”>This refers to the ability to change the function's behavior without modifying the code. This is done through key-value pairs (environment variables) stored in the function's configuration and accessible at runtime.</p>

**Main Purpose**

<p align=”justify”>The main goal is to externalize settings that vary between environments (development, testing, production). This allows you to use the same function code to connect to different databases, define distinct log levels, or point to specific S3 buckets, simply by changing environment variables, without needing to redeploy the code.</p>

**How it Works**

<p align=”justify”>Storage and Access: Variables are stored in the function version configuration. The function code retrieves them using standard programming language methods, such as os.environ in Python or process.env in Node.js.</p>

<p align=”justify”>Evaluation Behavior: Values ​​are treated as literal strings. They are not evaluated before invocation (i.e., there is no variable expansion like $VAR). The interpretation of the value is the responsibility of your code.</p>

**Configuration Methods**

You can define environment variables using several tools:

- AWS Console: Graphical interface for adding key and value.
- AWS CLI: Update-function-configuration command. Note: This command replaces all existing variables. To add a new one, you must include the old ones in the request.
- AWS SAM / CloudFormation: Declarative definition in the template.yaml file under the Environment property.
- AWS SDKs: Use of the UpdateFunctionConfiguration and GetFunctionConfiguration API operations.

**Security and Limits**

- Size Limit: The total size of all environment variables cannot exceed 4 KB.
- Sensitive Data: For database credentials, API keys, and tokens, AWS recommends using AWS Secrets Manager instead of environment variables, as it offers greater security.
- Encryption: Variables are encrypted at rest by default using an AWS-managed key. You can choose to use a customer-managed key (KMS) for greater control.

**Practical Example of Use**

<P align="justify">A common scenario is controlling the log level. In a test environment, you can set the LOG_LEVEL variable to DEBUG to obtain more details, while in production it can be set to INFO to reduce the volume of logs.

In Python, the code would look like this:

```python
import os
import logging

# Recupera o nível de log da variável de ambiente, com padrão 'INFO'
log_level = os.environ.get('LOG_LEVEL', 'INFO')
logging.getLogger().setLevel(log_level)
```

## 2.3 Processing the lifecycle of events and errors using code

<P align="justify">"Processing the lifecycle of events and errors using code" means writing the handler to communicate failures in a granular way that is consistent with the invocation model, instead of just letting any exception bounce and hoping that Lambda will resolve it.

<P align="justify">AWS Lambda, in practice, deals with how your code should behave from the moment it receives an event until completion (success or failure), and how Lambda handles errors depending on the type of invocation.

<P align="justify">The central idea is: Lambda does not retrieval errors in the same way for all types of invocation. The code needs to be written knowing whether the function will be called synchronously, asynchronously, or through an event source mapping (such as streams and queues). Furthermore, batch error handling requires that the code knows how to report partial failures.

🔄 **Event Lifecycle and the Role of Code**

<P align="justify">The lifecycle begins when the event reaches the function. The handler code (lambda_handler) is executed with the event object (data) and the context (invocation metadata). What happens next depends on how the invocation was made:

<P align="justify">- Synchronous invocation (e.g., API Gateway, ALB): the client waits for the response. If the code throws an exception, Lambda returns the error to the caller. Lambda does not automatically retry; the calling service decides whether to retry.

<P align="justify">- Asynchronous invocation (e.g., S3, SNS): Lambda manages the queue. If the code returns an error (exception), by default Lambda retries up to 2 times (waiting 1 minute and then 2 minutes). If it fails after the attempts, the event can be discarded or sent to a DLQ (Dead Letter Queue) or failure target.

<P align="justify">- Event Source Mapping (e.g., DynamoDB Streams, Kinesis, SQS): Lambda reads batches from the source. If the code fails in the entire batch, Lambda retries the entire batch. For streams, this can block the shard until the event times out. Therefore, the code must be able to report failures item by item (partial batch response), allowing Lambda to retry only the items that failed.

🛠️ **How the code implements error handling**

<P align="justify">The most important point of "processing the lifecycle using code" is writing the handler in a way that correctly communicates to Lambda what went right and what went wrong.

1. For simple asynchronous invocations (without batching):  

<P align="justify">Just throw the exception. The code doesn't need to do anything special besides ensuring the failure is propagated. Lambda handles retries and the externally configured failure target.

2. For batch processing (streams and SQS):  

<P align="justify">The code should catch exceptions per item and return a batchItemFailures structure (or equivalent in the SDK used). Conceptual example in Python for DynamoDB Streams:

```python
def handler(event, context):
    failures = []
    for record in event["Records"]:
        seq = record["dynamodb"]["SequenceNumber"]
        try:
            processar(record)
        except Exception:
            failures.append({"itemIdentifier": seq})
    return {"batchItemFailures": failures}
```

<P align="justify">This tells Lambda: "these specific items failed; retry only them, not the entire batch". Without this return, Lambda assumes everything failed and retry the entire batch, which can cause unnecessary reprocessing and delays.

3. For fine-grained lifecycle control (asynchronous):

<P align="justify">The code can rely on the MaximumRetryAttempts and MaximumEventAgeInSeconds settings defined in the function. If the code wants to avoid retries for permanent errors, it can catch the exception and not rethrow it (swallow the error), but this must be done carefully so as not to silently miss events. A safer alternative is to manually send the event to a DLQ within the code.

⚠️ **Critical point: idempotence**

<P align="justify">Since Lambda can deliver the same event more than once (especially in asynchronous invocations and stream retries), the code must be idempotent. This means that processing the same event twice should not generate duplicate side effects (e.g., inserting the same record into the database twice). Error handling and the event lifecycle go hand in hand with idempotence: an error that triggers a retry cannot corrupt the system state.

## 2.4 Write and run test code using AWS tools and services

<P align="justify">This topic addresses a central principle: don't just test after deployment. You should use a suite of AWS tools to validate Lambda function logic at different layers (on-premise, cloud, integration), ensuring that the code behaves as expected before going into production.

### 🛠️ Three Layers of Testing Tools

| Testing Layer | Main Tools | Use Case |
| :--- | :--- | :--- |
| **Local Testing** | AWS SAM CLI + Docker | Run the function locally without deploying to the cloud, quickly verify the basic logic. |
| **Console Testing** | Lambda Console "Test Event" | After deployment, manually validate in the console whether the function responds to specific inputs. |
| **Integration/Unit Testing** | Moto (AWS service simulation) + PyTest, etc. | Simulate calls to dependent services (such as DynamoDB, S3) without connecting to real AWS resources. |

### 💻 Local Testing: Using SAM CLI

<P align="justify">This is the most recommended way to perform quick tests. The SAM CLI uses Docker to start a container that simulates the Lambda runtime environment, allowing you to run the function on your local machine.

**Prerequisites**: Install AWS SAM CLI and Docker (or Finch).

**Main Command**: After initializing the project (`sam init`), use `sam local invoke` to call the function. If you have a test event file (e.g., `events/s3.json`), you can pass it directly:

```bash
sam local invoke MyFunction --event events/event.json
```

<P align="justify">When the function is executed, you will see the log output (stderr) and the function result (stdout). This allows you to quickly iterate through the code without worrying about cloud deployment costs.

### ☁️ Testing in the console: creating test events

<P align="justify">After deploying the function to AWS, you can validate it directly in the Lambda console. The essence of a "test event" is a JSON document that simulates the function's input event (such as an API Gateway request or an S3 file event).

**Operation steps**:
1. In the function's "Test" tab, create a new test event.

2. Enter the JSON (you can use built-in templates such as S3, SQS, etc.).

3. Click "Test," Lambda will execute the function synchronously and display the execution result and detailed logs.

<P align="justify">This method is suitable for quickly verifying if the function's behavior in the cloud is correct, especially when confirming problems related to the deployment environment.

### 🧪 Integration Testing: Simulating AWS Services with Moto

<P align="justify">If your function depends on DynamoDB, S3, or SQS, connecting to real AWS resources for testing would be slow and expensive. The **Moto** library (for Python) can simulate these services locally.

**Example (simulating DynamoDB with PyTest)**:
```python
import pytest
import boto3
from moto import mock_aws

@mock_aws
def test_minha_funcao_com_dynamodb(): 
#1. Create mock DynamoDB table 
dynamodb = boto3.resource('dynamodb', region_name='us-east-1') 
table = dynamodb.create_table( 
TableName='MyTable', 
KeySchema=[{'AttributeName': 'id', 'KeyType': 'HASH'}], 
AttributeDefinitions=[{'AttributeName': 'id', 'AttributeType': 'S'}], 
BillingMode='PAY_PER_REQUEST' 
) 
table.put_item(Item={'id': '123', 'name': 'Test'})

# 2. Call your function's handler (assuming it gets the table via boto3)
from lambda_function import lambda_handler
response = lambda_handler({'id': '123'}, None)

# 3. Verify the result
assert response['statusCode'] == 200
```

This way, you can fully test the function's database access logic without connecting to the AWS cloud.


## 2.5 Integrate Lambda functions with AWS services

<P align="justify">Topic 2.5 Integrating Lambda functions with AWS services essentially addresses the following: Lambda rarely works in isolation; it needs to be triggered by other services, call other services, or be orchestrated by workflow services. The central domain of this integration lies in choosing the correct integration method (event-driven triggering, event source mapping, or orchestration), and understanding the coupling relationship and error handling responsibilities between the parties.

### 🔗 Three Main Integration Methods

In AWS documentation, Lambda integration with other services is primarily divided into the following categories:

| Integration Method | Representative Services | Applicable Features and Scenarios |
| :--- | :--- | :--- |
| **Event-driven** | S3, SNS, EventBridge, API Gateway | The event-producing service directly calls the Lambda function. It can be **synchronous** (like API Gateway waiting for a response) or **asynchronous** (like S3 sending an event and moving on). |
| **Event Source Mapping** | SQS, Kinesis, DynamoDB Streams, Kafka | Lambda **actively polls** event source data (such as queues, streams) and batch processes it. Suitable for data streaming or batch processing scenarios. |
| **Workflow Orchestration** | Step Functions | Used for multi-step scenarios and complex logic. Step Functions are responsible for coordinating the execution order of Lambda functions and data transfer, rather than connecting functions directly. |

### 🛠️ How to Implement Integration

**1. Event-Driven Triggering: "Push" from the service to Lambda**

<P align="justify">This is the most common method. For example, when a file is uploaded to S3, S3 sends an event (JSON format) to Lambda, which is executed immediately. Configuration is usually done by adding a "trigger" in the Lambda console, and AWS automatically adds the necessary permissions to the function's resource policy. For services with synchronous invocation, such as API Gateway, it is necessary to ensure that the function's execution time does not exceed the service's integration timeout (e.g., the default REST API Gateway timeout is 29 seconds).

**2. Event Source Mapping: Lambda Performs Active Polling**

<P align="justify">For SQS queues or Kinesis/DynamoDB streams, Lambda is not "called," but rather configured with an event source mapping. Lambda initiates an internal process that continuously polls the data in the queue or stream and passes it to the function in batches. In this case, error handling is especially important (it is necessary to use `batchItemFailures` to report partial failures, as mentioned earlier), otherwise it can cause queue blocking or reprocessing of the entire batch.

**3. Workflow Orchestration: Using Step Functions to Coordinate Complex Logic**

<P align="justify">When the workflow involves multiple steps (such as validation → payment → invoice issuance), it is not recommended to write all the logic in a single Lambda function. The correct approach is to divide it into multiple small functions and use Step Functions to control the execution order, error handling, and data transfer. The advantages of Step Functions are: support for **automatic retries and exponential backoff**, **conditional branching** (Choice state), **parallel processing**, and the ability to pause the flow awaiting human approval (using `waitForTaskToken`). AWS documentation explicitly recommends avoiding "Lambda monoliths," meaning not placing all orchestration logic within a single function.

### ⚠️ Design principles to observe

<P align="justify"><b>Keep functions stateless</b>: The Lambda runtime environment can be reused, but you shouldn't rely on the environment's internal state. Data that needs to be persisted (such as processing results) should be written to durable storage services like DynamoDB or S3 before the function terminates.

<P align="justify"><b>Minimize coupling</b>: Each function should focus on processing the event it receives, without needing to know the overall workflow or the event's origin. Constants that change infrequently should be configured as environment variables, not directly hardcoded.

<P align="justify"><b>Attention to eventual consistency and idempotence</b>: In event-driven architectures, the delivery order of events may not be guaranteed, and duplicate deliveries may occur. The code should be designed to be idempotent (for example, using a unique ID for deduplication), otherwise it can cause problems such as data duplication or incorrect accounting.


## 2.6 Tuning Lambda functions for optimal performance

<P align="justify">This topic deals with measuring, understanding, and optimizing the latency, cost, and throughput of a Lambda function. For the DVA-C02 exam, the most frequently tested points are: memory/CPU, cold start, concurrency, initialization outside the handler, and connections.

### 1. Memory: the main lever

<P align="justify">In Lambda, you don't configure the CPU directly. You choose the memory (128 MB to 10,240 MB), and the CPU, network, and disk bandwidth increase proportionally.

- With approximately 1,769 MB, the function has the equivalent of 1 full vCPU.
- Above that, it gains more vCPUs (up to 6).
- CPU-bound functions (encryption, compression, image processing) benefit greatly from more memory.
- I/O-bound functions (waiting for API/database responses) benefit little.

<P align="justify">Counterintuitive, but important: more memory can reduce the cost. Lambda charges per GB-second. If doubling the memory makes the function run in less than half the time, you pay less and it's still faster.

| Memory | Duration | Relative Cost (GB-s) |
|--------|----------|----------------------|
| 512 MB | 1,000 ms | 0.5 GB × 1.0 s = 0.50 |
| 1,024 MB | 400 ms | 1.0 GB × 0.4 s = 0.40 |

<P align="justify">Tool: AWS Lambda Power Tuning (an open-source project with Step Functions) runs the function with various memory configurations and shows the best balance between cost and speed. There is also AWS Compute Optimizer, which recommends memory based on historical data.


## 2.7 Use Lambda functions to process and transform data in near real-time

<P align="justify">This topic deals with using Lambda as a streaming data processing layer: data arrives continuously, and Lambda validates, enriches, transforms, and forwards it in seconds.

### 1. Core Concept

<P align="justify">"Near real-time" means latency of milliseconds to a few seconds between data being generated and processed. Instead of running batch jobs hourly, you react to each event or small batches of events.

**Typical cases:**

- Processing application logs and metrics
- Analyzing IoT clicks/telemetry
- Converting formats (JSON → Parquet, CSV → JSON)
- Masking sensitive data (PII) before storing it
- Enriching records with data from another source (DynamoDB, API)

### 2. Event Sources and How Lambda Consumes Them

There are two important invocation models: 
 
**Push (asynchronous):** the originating service invokes Lambda.

- S3: object upload triggers the function (e.g., resize image, process file)
- SNS, EventBridge: published events trigger the function

**Poll-based (Event Source Mapping):** Lambda itself polls the source and delivers batches of records to your function.

- Kinesis Data Streams
- DynamoDB Streams
- SQS
- Amazon MSK / Kafka (and Amazon MQ)

The first three are the most frequently tested topics in the streaming exam.

### 3. Kinesis Data Streams + Lambda

- The stream is divided into shards. Lambda reads each shard in order.
- The function receives a batch of records (BatchSize), with data in Base64.
- By default, there is 1 concurrent invocation per shard. You can increase this with the Parallelization Factor (up to 10 simultaneous batches per shard, maintaining the order by partition key).

Example in Python:

```python
import base64, json

def lambda_handler(event, context):
    resultados = []
    for record in event["Records"]:
        payload = base64.b64decode(record["kinesis"]["data"]).decode("utf-8")
        dado = json.loads(payload)

        # Transformação
        dado["temperatura_f"] = dado["temperatura_c"] * 9/5 + 32
        dado.pop("cpf", None)  # remove PII

        resultados.append(dado)

    # Enviar a um destino (DynamoDB, S3, outro stream...)
    return {"processados": len(resultados)}
```

# 3. Use data stores in application development

## 3.1 High cardinality partition keys for balanced partition access

### DynamoDB

<P align="justify">Amazon DynamoDB is a fully managed, serverless NoSQL database service from AWS. In short, it's a database designed to deliver stable single-digit millisecond performance at any scale, without requiring you to manage servers or underlying infrastructure.

### Partition

<P align="justify">A partition is a physical storage unit in DynamoDB. Think of it as a "piece" of your table, kept on SSD disks managed by AWS. When you create a table, DynamoDB doesn't store everything in one place: it divides the data into multiple partitions to allow for scaling.

**Analogy**

<P align="justify">Imagine a huge library with many lockers. Instead of putting all the books in a single locker (which would be overcrowded and have long lines), you distribute the books among several lockers.

- Library = table 
- Lockers = partitions 
- Books = items 
- Rule that decides which locker each book goes in = hash function applied to the partition key

### Partition Key

**The Two Roles of the Partition Key**

1. Locating the Item (Primary Role)

<P align="justify">It's the "address" of the item. Every direct read or write uses the partition key so DynamoDB knows exactly which partition to search, without scanning the entire table.

2. Distributing Data and Load (Consequence of Hashing)

Because DynamoDB applies a hash to the key, different values ​​tend to fall into different partitions. This spreads the data and traffic.

### High cardinality

<P align="justify">High cardinality is a statistical concept that, in the context of databases (especially NoSQL like DynamoDB), describes an attribute that has a large number of distinct and unique values.

In simple terms: it's a field where the values ​​vary greatly and rarely repeat.

**High Cardinality (Many unique values):**

* `UserID` (e.g., `user_001`, `user_002`, `user_003`...)
* `CPF` or `Email`
* `OrderID` (Order ID)
* `DeviceID` (Device ID)

Characteristic: The more users or orders the application has, the more unique values ​​there will be. The distribution is naturally spread out.

**Low Cardinality (Few repeated values):**

* `Status` (e.g., "Active", "Inactive", "Pending")
* `Gender` (e.g., "Male", "Female")
* `State` (e.g., "SP", "RJ", "MG")
* `Date` (if we consider only the day, without hour/minute)

Characteristic: The number of possible values ​​is limited and small. Many records will share the same value.

**🎯 Why does this matter in DynamoDB?**

In DynamoDB, the partition key goes through a hash function to determine which physical partition the data will be stored on.

<P align="justify">1. With High Cardinality (Good): Since there are millions of different `UserID`s, the hash spreads these IDs across many partitions. The read and write load is balanced.

<P align="justify">2. With Low Cardinality (Bad): If you use `Status` as the partition key, all items with the status "Active" will go to the same partition. This creates a hot partition, which overloads a single server while the others remain idle, causing slowness and throttling errors.

<P align="justify">Summary: High cardinality means "many different value options". In NoSQL database design, you want this in the partition key to ensure that data is spread evenly across the system.

## 3.2 Database consistency models

<P align="justify">A database consistency model defines the rules that determine when and how changes made to data become visible to different users, processes, or nodes in a distributed system.

In other words, it defines the level of assurance that all clients will see the same data after read and write operations.

This concept is especially important in distributed architectures, NoSQL databases, and systems that use replication.

**Why do we need consistency models?**

Imagine an e-commerce application with three database servers:

<img width="962" height="335" alt="Screenshot from 2026-11-26 08-28-07" src="https://github.com/user-attachments/assets/0d1b16e0-2d2e-44b4-8fdf-283fc8d92bec" />

Node A received an update, but nodes B and C have not yet.

If a customer checks the stock at node A, they will find 10 units. If another customer checks at node B, they will find 8.

This happens because replication can take some time.

Consistency models determine how this behavior will be handled.

### The problem that consistency solves

<P align="justify">In DynamoDB, each item is replicated across 3 Availability Zones. When you write data, it needs to be copied to these replicas, and this copying takes a short time (typically less than 1 second). Consistency is the guarantee that a read returns the most recent data, despite these replicas.

### DynamoDB Consistency Models

**1. Eventually Consistent (Default)**

<P align="justify">Reads can be serviced by any replica, including one that hasn't yet received the latest write. If you read immediately after writing, you might receive the old data. After a short interval, all replicas converge to the same value.

- Faster and cheaper
- Consumes 0.5 RCU per read of up to 4 KB
- Higher throughput
- Risk: May return outdated data for a few moments

**2. Strongly Consistent**

<P align="justify">Reads are directed to the partition leader, which always has the most up-to-date data. You are guaranteed to see the result of all previously confirmed writes.

- Consumes 1 RCU per read of up to 4 KB (double the amount)
- Slightly higher latency
- Must be explicitly requested: ConsistentRead = true
- May fail during network problems or unavailability (less available than the eventual one)
- Not supported in Global Secondary Indexes (GSI) or global tables (reading in another region)

**3. Transactional**

Used with `TransactGetItems` and `TransactWriteItems`. Ensures ACID (all or nothing) coverage across multiple items and tables.

- Consumes 2 RCUs (read) or 2 WCUs (write) per item up to 4 KB / 1 KB
- Ideal for operations such as bank transfer or stock debit + order creation

### Example in code (AWS SDK / Python)

```python
# Eventually consistent (standard)
table.get_item(Key={"pedidoId": "1001"})

# Highly consistent
table.get_item(Key={"pedidoId": "1001"}, ConsistentRead=True)
```

### Related Concepts (useful for the exam)

- **CAP Theorem:** In a distributed system, when faced with a network partition, a choice must be made between **consistency** and **availability**. Eventual reads prioritize availability; strong reads prioritize consistency.
- **ACID** (relational databases, such as RDS/Aurora): Atomicity, Consistency, Isolation, Durability.
- **BASE** (common in NoSQL): *Basically Available, Soft state, Eventually consistent*.
- **Amazon S3:** Since December 2020, it offers **strong read-after-write consistency** for all operations (new objects, overwrites, and deletes).
- **Aurora/RDS:** Read replicas are **asynchronous**, so reads on them are eventually consistent. Reads on the primary node are consistent.
- **DAX:** The DAX cache is **eventually consistent**. Strongly consistent reads made via DAX are passed to DynamoDB and do not use the cache.

### Summary

<P align="justify">Eventual consistency is cheaper and faster, but may return outdated data. Strong consistency guarantees the most recent data, at the cost of 2x the RCU consumption and lower availability. Transactions guarantee ACID across multiple items, at a cost of 2x.


## 3.3 differences between query and scan operations

### The central concept

<P align="justify">These are the two DynamoDB operations for **reading multiple items** from a table (or index). The difference lies in **how** DynamoDB finds the data:

- **Query:** goes directly to the correct partition using the partition key. It's a **directed** access.
- **Scan:** traverses **the entire table**, item by item, and only then applies filters. It's an **exhaustive** access.

### Query

<P align="justify">The Query operation requires you to provide the partition key value and then directly locates the partition where the data is stored through DynamoDB's internal mechanism, returning all items matching that partition key.

<P align="justify">If the table has a Sort Key, you can add conditions to the Sort Key to further filter and obtain a subset of data. For example, querying all items for a user with dates between January 1st and January 31st.

<P align="justify">Because Query directly accesses the target partition, the amount of data scanned is proportional to the amount of data returned, making it very efficient and suitable for scenarios where you clearly know "what to look for".

```python
table.query(
KeyConditionExpression=Key("clienteId").eq("C123") &

Key("dataPedido").between("2026-01-01", "2026-11-30")
)
```

**Features:**

- Requires the partition key (`=`)
- The sort key accepts `=`, `<`, `>`, `between`, `begins_with`
- Reads **only the items in the corresponding partition**
- Results are **sorted** by the sort key (ascending by default; use `ScanIndexForward=False` for descending)
- Works on tables and indexes (**LSI and GSI**)
- Efficient and inexpensive, and the cost increases with the volume returned, not the table size

### Scan

<P align="justify">The Scan operation always scans each item in the entire table or index and only then applies filter conditions to remove unwanted data. This process is equivalent to "read everything first, then discard what is not needed".

This brings two serious problems:

- Wasted capacity: even if you only want some data, Scan reads the entire table, consuming a huge amount of read capacity units (RCUs).
- Single-partition bottleneck: Scan tends to read adjacent data in the same partition consecutively, instantly consuming all the capacity of that partition, limiting other requests and affecting critical services.

<P align="justify">The official AWS documentation explicitly recommends: avoid using Scan on large tables and, if possible, design the table keys so that the application uses Query.

``python
table.scan(
FilterExpression=Attr("status").eq("ACTIVE")
)
```

**Characteristics:**

- Does not require any key
- Can filter by **any attribute**
- Reads the entire table, so it is **slow and expensive** on large tables
- Results are **not sorted**

### 1 MB Limit and Pagination

<P align="justify">Both Query and Scan return a maximum of 1 MB of data per call. If there is more, the response includes the `LastEvaluatedKey` field. To continue, you pass this value as `ExclusiveStartKey` in the next call.

``python
response = table.scan()
items = response["Items"]
while "LastEvaluatedKey" in response:

response = table.scan(ExclusiveStartKey=response["LastEvaluatedKey"])

items.extend(response["Items"])
```
SDKs also offer **paginators** that do this automatically.

### How to Make Scanning Less Harmful

When Scanning is Unavoidable:

| Technique | How it helps |
|---|---|
| **Parallel Scan** (`Segment` and `TotalSegments`) | Divides the table into segments read in parallel by multiple workers, reducing the total time |
| **`Limit`** | Reduces the size of each page, smoothing capacity consumption |
| **`ProjectionExpression`** | Returns only the necessary attributes (reduces network traffic, but not RCU) |
| **Eventual Consistency** | Half the RCU cost |
| **Index (GSI)** | Instead of scanning, create an index for the access pattern and use Query |

Caution: parallel scanning speeds up, but consumes more capacity at once, which can cause throttling and impact application traffic.

### Summary

<P align="justify">Query directly accesses a partition by key, being efficient and inexpensive. Scan reads the entire table and then filters, being slow and expensive. Filtering does not reduce the read cost. To avoid Scan, model keys and indexes according to access patterns, the subject of the next skill (1.3.4).

## 3.4 Defining Amazon DynamoDB keys and indexing

DynamoDB is a NoSQL database managed by AWS, based on documents and key-value pairs, that offers low latency and scalability.

To understand this capability, we need to study five concepts:

1. Primary Key.
2. Partition Key.
3. Sort Key.
4. Secondary Indexes.
5. Global Secondary Index (GSI) and Local Secondary Index (LSI).

### 1. Primary Key

The primary key uniquely identifies each item (record) within a DynamoDB table.

There are two types of primary keys:

- Simple Primary Key: uses only one Partition Key.
- Composite Primary Key: uses one Partition Key and one Sort Key.

**1.1 Simple Primary Key**

Imagine a table of users:

Table: Users

| userId (PK) | name | email |
| ----------- | ----- | ---------------- |
| 101 | João | joao@email.com |
| 102 | Maria | maria@email.com |
| 103 | Pedro | pedro@email.com |

In this example:

- `userId` is the Partition Key.
- Each user must have a unique `userId`.
- There cannot be two items with the same Partition Key value.

Key Structure

Partition Key

- userId

Uniquely identifies the item

Example query: search for user 102.

```
userId = 102
```

### 1.2 Composite Primary Key

Now imagine a sales application that stores customer orders.

Table: Orders

| customerId (PK) | orderId (SK) | total |
| --------------- | ------------ | ----- |
| 101 | ORDER-001 | 150 |
| 101 | ORDER-002 | 300 |
| 102 | ORDER-003 | 200 |
| 102 | ORDER-004 | 450 |

In this case:

- `customerId` is the Partition Key.
- `orderId` is the Sort Key.
- The combination of the two keys uniquely identifies each item.

Note that the same customer can have multiple orders.

Composite Key Structure

Partition Key

customerId

Sort Key  
orderId

The combination customerId + orderId must be unique.

One advantage is being able to query all orders for a specific customer or filter orders by sorting range.

For example:

```
customerId = 101
```

Returns all orders for customer 101.

```
customerId = 101
orderId begins_with "ORDER-00"
```

Filters the orders for this customer by the beginning of the Sort Key.

### 2. Secondary Indexes

Here is one of the most important concepts in this skill.

Imagine you have the table `Users`:

| userId (PK) | name | email |
| ----------- | ----- | ---------------- |
| 101 | João | joao@email.com |
| 102 | Maria | maria@email.com |
| 103 | Pedro | pedro@email.com |

Your primary key is `userId`.

But imagine you need to search for a user by email:

```
email = maria@email.com

```

The problem is that `email` is not part of the primary key.

To solve this, you can create a secondary index.

A secondary index allows you to query data using keys other than the table's primary keys.

There are two types:

- Global Secondary Index (GSI).
- Local Secondary Index (LSI).

### 3. Global Secondary Index (GSI)

The GSI allows you to query data using a partition key different from the table's primary key.

Example:

**Users Table**

| userId (PK) | name | email |
| ----------- | ----- | ---------------- |
| 101 | João | joao@email.com |
| 102 | Maria | maria@email.com |
| 103 | Pedro | pedro@email.com |

Table's primary key:

```
PK = userId
```

Now we create a GSI:

```
GSI:

PK = email
```

With this, we can query:

```
email = maria@email.com
```

Without needing to know the `userId`.

**GSI Features:**

- Can use a Partition Key different from the main table.
- Can have its own Sort Key.
- Allows queries using different access patterns.
- Has its own index structure and partition distribution.
- Supports eventual consistency, not strongly consistent read consistency.

### 4. Local Secondary Index (LSI)

LSI also allows querying data using an alternate key, but there is an important difference.

It maintains the same Partition Key as the primary table, but uses a different Sort Key.

Example:

**Orders Table**

| customerId (PK) | orderId (SK) | orderDate |
| --------------- | ------------ | ---------- |
| 101 | ORDER-001 | 2026-01-10 |
| 101 | ORDER-002 | 2026-02-15 |
| 102 | ORDER-003 | 2026-01-20 |

Primary Key:

``` PK = customerId
SK = orderId

```

We created an LSI:

``` LSI:

PK = customerId
SK = orderDate

```

Now we can query all orders for a customer using the date as the sorting criterion.

**LSI Characteristics:**

- Maintains the same Partition Key as the table.
- Allows an alternative Sort Key.
- Must be created along with the table.
- Allows strongly consistent or eventually consistent reads.
- Is subject to a 10 GB data limit per Partition Key value, considering the table and its LSIs.

### Summary 

Primary Key

**Simple Primary Key**

Partition Key only. Its value must be unique.

Primary Key

**Composite Primary Key**

Partition Key + Sort Key. The combination must be unique.

GSI

**Global Secondary Index**

Allows querying using a different Partition Key. Can be created after the table. Only eventual consistency in reads.

LSI

**Local Secondary Index**

Same Partition Key, different Sort Key. Must be created along with the table. Allows strong or eventual consistency.

Projection

**KEYS_ONLY / INCLUDE / ALL**

Defines which attributes will be available in the index.

## 3.5 Serializing and deserializing data to provide persistence to a data store

### 3.5.1 What is serialization?

**Serialization** is the process of converting an object or data structure into a format that can be stored or transmitted.

Applications work with objects in memory, but databases, files and messaging systems need data represented in a format they can store or transport.

For example, imagine a Java application managing customers.

An object in memory:

```
public class Customer {

    private Long id;
    private String name;
    private String email;

    // Constructor, getters and setters
}
```

An instance:

```
Customer customer = new Customer(
    1L,
    "Kleber",
    "kleber@email.com"
);
```

The application can serialize this object into JSON:

```
{
  "id": 1,
  "name": "Kleber",
  "email": "kleber@email.com"
}
```

Now the object is represented in a standardized format that can be stored or transmitted.

### 3.5.2 What is deserialization?

**Deserialization** is the reverse process.

It converts serialized data back into an object or data structure that an application can use.

For example, the application retrieves JSON from a database:

```
{
  "id": 1,
  "name": "Kleber",
  "email": "kleber@email.com"
}
```

It converts that JSON into a Java object:

```
Customer customer = objectMapper.readValue(
    json,
    Customer.class
);
```

The application can now access its properties:

```
System.out.println(customer.getName());
```

Output:

```
Kleber
```

### 3.5.3 What is data persistence?

**Storage**

Storage is the "where"—the physical medium or service that holds the data.

- It refers to the infrastructure or mechanism that stores bytes: hard drive, SSD, database, object storage (S3), cache (ElastiCache), etc.
- It is a resource (capacity, durability, throughput, cost).
- Example: "DynamoDB is a data storage service."

**Persistence**

Persistence is the "how and why"—the property/characteristic of data surviving the process that created it.

- It refers to the behavior of the data over time: does it continue to exist after the application is terminated, the server is restarted, or the process fails?
- It is a guarantee of durability (the data is not lost when RAM is freed).
- Example: "By serializing the object and saving it to DynamoDB, I ensured the persistence of that object."

**The Relationship Between the Two**

```text
Persistência = propriedade (dado sobrevive)
Armazenamento = meio (onde o dado fica)
```

- Storage is the vehicle; persistence is the result. You use a storage service to achieve persistence.
- Not all storage is persistent in the strict sense: an in-memory cache (e.g., Redis without persistence configured) is storage, but the data can be volatile. A relational database or DynamoDB, on the other hand, offers durable persistence.
- Not all persistence requires traditional external "storage": a file on local disk is persistence via file storage.

### 3.5.4 Common serialization formats

AWS applications can use different formats depending on the use case.

**a. JSON (JavaScript Object Notation)**

- Text-based format.
- Human-readable.
- Common in REST APIs.
- Widely used for data exchange.

Example: API Gateway receiving JSON from a client.

**b. XML (Extensible Markup Language)**

- Text-based format.
- Uses tags to represent information.
- Supports structured and hierarchical data.
- Common in legacy integrations and SOAP services.

**c. CSV (Comma-Separated Values)**

- Text-based tabular format.
- Represents data using rows and columns.
- Useful for importing, exporting and analytics.

Example: exporting customer records for analysis.

**d. Protocol Buffers (Protobuf)**

- Binary serialization format developed by Google.
- Compact and efficient.
- Uses predefined schemas.
- Useful for high-performance communication between services.

**e. Apache Avro**

- Binary-oriented data serialization system.
- Uses schemas, commonly defined in JSON.
- Useful in distributed data processing and event streaming.
- Often associated with Apache Kafka ecosystems.

#### Format comparison

| Format   | Representation       | Main characteristic        |
| -------- | -------------------- | -------------------------- |
| JSON     | Text                 | Human-readable             |
| XML      | Text                 | Tag-based structure        |
| CSV      | Text                 | Tabular data               |
| Protobuf | Binary               | Compact and efficient      |
| Avro     | Binary / JSON schema | Schema-based data exchange |

**Exam tip:** JSON is readable and widely used in APIs. Protobuf and Avro are useful when compact serialization and schema-based communication are important.

### 3.5.5 Serialization in AWS services

Serialization is particularly important when applications interact with AWS services.

Here are practical examples:

**Amazon DynamoDB**

DynamoDB stores structured items with attributes and data types.

AWS SDK for Java supports mapping Java objects to DynamoDB items and reconstructing them.

Example: saving a Customer object as a DynamoDB item.

**Amazon S3**

S3 stores objects such as files and documents.

Your application can serialize an object into JSON and upload it as an S3 object.

Example: storing customer information in a JSON file.

**Amazon SQS**

SQS transports messages between distributed application components.

Applications commonly serialize messages into JSON before sending them.

Example: sending an OrderCreated event to an SQS queue.

**Amazon Kinesis Data Streams**

Applications serialize records into bytes before sending them to a stream.

Example: transmitting sensor readings or application events.

### 3.5.6 Important concepts for the AWS exam

**Schema evolution**

A schema defines the structure of serialized data.

For example, the original Customer schema:

```
{
  "id": 1,
  "name": "Kleber"
}
```

A new version adds an age attribute:

```
{
  "id": 1,
  "name": "Kleber",
  "age": 37
}
```

The challenge: older applications might not understand the new attribute.

Schema evolution is the process of changing data structures while maintaining compatibility between different application versions.

Common compatibility approaches:

- Backward compatibility: newer consumers can read older data.
- Forward compatibility: older consumers can read newer data, provided the format and compatibility rules support it.
- Full compatibility: both directions are supported.

This is particularly important with event-driven architectures and Kafka.

## 3.6 Use, manage, and maintain data stores

This is exam-style study material (it maps to AWS Certified Developer – Associate, DVA-C02). The topic covers three verbs, and each one tends to show up as scenario questions:

- **Use**: reading and writing data correctly from application code.
- **Manage**: configuring capacity, scaling, security, and availability.
- **Maintain**: backups, monitoring, patching, and recovery.

---

### 3.6.1 USE: working with data stores from code

To master read and write operations on different data stores from an application perspective (i.e., through code/SDK).

#### 🗄️ Amazon RDS (Relational Database)

The essence of the operation: Executing SQL commands.

- Writing: Use INSERT, UPDATE, DELETE to manipulate records in tables.
- Reading: Use SELECT to query, combining with WHERE, JOIN, and other clauses to filter and associate data.
- Characteristics: Supports transactions (ACID), data is strongly structured (tables, rows, columns), operations are based on standard SQL statements, and the specific connection mode depends on the database engine (MySQL, PostgreSQL, etc.).

#### ⚡ Amazon DynamoDB (NoSQL Key-Value/Document)

The essence of the operation: Calling specific APIs, with emphasis on "item" operations.

- Write: PutItem (write/replace an item), UpdateItem (update attributes), DeleteItem (delete); batch use of BatchWriteItem (up to 25 items).
- Read: GetItem (find an item by primary key), Query (query by partition key), Scan (scan the entire table, poor performance); batch use of BatchGetItem (up to 100 items).
- Characteristic: No fixed schema, operations must specify the primary key, supports conditional writes and transactions, but lacks complex SQL operations like JOIN.

#### 📦 Amazon S3 (Object Storage)

The essence of the operation: Managing Objects and Buckets.

- Writing: PutObject (upload a file), CopyObject (copy), multipart upload for large files.
- Reading: GetObject (download a file), ListObjects (list the contents of a Bucket).
- Characteristic: Data is stored as complete file objects; it is not possible to modify only a part of the file (it is necessary to resend the entire file); reading and writing are generally performed via HTTP API; and there is no concept of "rows" or "columns".

#### 🚀 Amazon ElastiCache (In-Memory Cache)

The essence of the operation: Using cache commands like Redis/Valkey or Memcached.

- Write: SET (set key-value), LPUSH (insert into list), HSET (set hash field), etc. (using Redis as an example).
- Read: GET, LRANGE, HGET, etc.
- Characteristic: Closest to the traditional "read and write" concept, but generally used to accelerate access to hot data, the data is in memory (with persistence option), focusing on extremely low latency and not on complex queries.

### 3.6.2 MANAGE: capacity, scaling, security, and availability

#### 1. Capacity and Scalability Configuration

- Capacity Mode Selection: For unpredictable or spiked workloads, choose On-Demand; for stable and predictable traffic, choose Provisioned and combine with Auto Scaling for automatic adjustment.
- Capacity Unit Adjustment: Understand the relationship between RCU/WCU and item size (e.g., 1 RCU = 1 strongly consistent read of up to 4 KB; 1 WCU = 1 write of up to 1 KB per second), and configure initial capacity accordingly.
- Index Management: Manage Global Secondary Indexes (GSI) and Local Secondary Indexes (LSI) to meet different access patterns, and understand their impact on capacity consumption.

#### 2. Security Configuration

As a developer, you need to know how to authorize your application to securely access data stores.

- Access control: Use IAM roles instead of hardcoded access keys, granting minimum privileges so that the application (such as Lambda functions) can access specific resources like DynamoDB or S3.
- Encryption: Configure encryption at rest (such as keys managed by KMS) and encryption in transit (TLS/SSL) to protect data.

#### 3. Availability and Durability Guarantee

- Backup and Recovery: Configure on-demand backups and point-in-time recovery (PITR) for DynamoDB, ensuring that data can be restored in case of malfunction or failure.
- Multi-AZ Deployment: For RDS, understand that Multi-AZ is for high availability (automatic failover), while Read Replicas are for read scalability (asynchronous replication), and know when to use each.
- Global Replication: Understand that DynamoDB Global Tables provide multi-region active-active replication to reduce latency and provide disaster recovery.

### 3.6.3 MAINTAIN: backups, monitoring, and upkeep

#### 1. Backups and Recovery (the core part)

This is the most concrete implementation of "maintenance". Developers need to configure and manage data store backup mechanisms through code or API.

- AWS Backup: A fully managed backup service that can be natively integrated with DynamoDB, RDS, EBS, EFS, etc. Developers can use backup plans to schedule automatic backups, and it also supports cross-account and cross-region copying, cold storage tiers, and Vault Lock protection.
- Point-in-Time Recovery (PITR): For DynamoDB, enabling PITR can maintain continuous backups of the last 35 days, allowing restoration to any point in time in case of malfunction.
- RDS Automatic Backups: Developers need to understand the backup retention window and how to perform point-in-time recovery to a new instance.

#### 2. Monitoring and Auditing

Developers need to ensure that the state of the data stores is observable.

- AWS Backup Audit Manager: Can audit whether backup policies are compliant and generate audit reports.
- Logs and metrics: Combined with CloudWatch to monitor DynamoDB read and write performance, RDS connection latency, etc. (DVA-C02 best practices include using SDK logs for debugging and configuring CloudWatch alarms).
- Change tracking: DynamoDB Streams can capture data changes for event-driven processing.

#### Upkeep

- Data lifecycle management: For example, using DynamoDB TTL to automatically delete expired items, or using S3 lifecycle policies to transition objects to cooler storage tiers or delete them.
- Index cleanup: Periodically review whether Global Secondary Indexes (GSIs) are still needed; unused GSIs increase write costs.
- Backup integrity verification: Ensuring that backups can actually be restored (AWS Backup supports backup integrity verification).

## 3.7 Manage data lifecycles

### 3.7.1 Learning objectives

**Data lifecycle management** is the process of managing data from its creation until its deletion.

In an application, not all data needs to remain in the same storage system or be retained forever.

For example, an e-commerce application generates different types of data:

- Customer information.
- Orders and transactions.
- Application logs.
- Temporary sessions.
- Product images.
- Historical reports.

Each type of data has different storage, retention, access and deletion requirements.

By studying this topic, you should understand how to:

1. Define data retention policies.
2. Automatically transition data between storage classes.
3. Archive infrequently accessed data.
4. Expire and delete unnecessary data.
5. Configure Amazon S3 Lifecycle policies.
6. Understand DynamoDB Time to Live (TTL).
7. Manage backups and retention periods.
8. Apply lifecycle management to reduce storage costs.

**Main idea:** Manage data lifecycles means deciding where data should be stored, how long it should be retained, when it should move to another storage tier and when it should be deleted.

### 3.7.2 What is a data lifecycle?

A data lifecycle represents the different stages through which data passes during its existence.

A typical lifecycle contains five stages:

1. **Data creation**

   An application generates data, such as a customer registration or transaction.

2. **Active storage**

   Data is stored in a system optimized for frequent access.

3. **Infrequent access**

   Data is accessed less frequently but still needs to be available.

4. **Archiving**

   Older data is moved to lower-cost storage for long-term retention.

5. **Expiration and deletion**

   Data is removed when it is no longer required.

#### Practical example

Imagine an e-commerce application that stores customer orders.

| Data age               | Storage strategy          | Access frequency |
| ---------------------- | ------------------------- | ---------------- |
| 0–30 days              | Standard storage          | Frequent         |
| 31–90 days             | Infrequent access storage | Occasional       |
| 91–365 days            | Archive storage           | Rare             |
| After retention period | Delete, if permitted      | None             |

This is an illustrative policy, not a universal retention recommendation.

The objective is to avoid paying for expensive storage when the data no longer requires frequent access.

### 3.7.3 Data retention policies

### 3.7.4 Amazon S3 Lifecycle Management

### 3.7.5 DynamoDB Time to Live (TTL)

### 3.7.6 Amazon CloudWatch Logs retention

## 3.8 Data caching services

This topic covers how to use caching services in AWS to improve application performance, reduce database load, decrease response times, and handle frequent data requests efficiently.

For the AWS Certified Developer – Associate (DVA-C02), focus especially on Amazon ElastiCache, Amazon DynamoDB Accelerator (DAX), caching strategies, cache invalidation, and consistency trade-offs.

### 1. What is caching?

Caching is the practice of storing frequently accessed data in a fast storage layer so that an application can retrieve it without repeatedly accessing the original data source.

A cache usually stores data in memory (RAM), which is much faster to access than persistent storage such as a relational database.

**Without caching:**

<img width="968" height="272" alt="Screenshot from 2026-11-28 10-04-14" src="https://github.com/user-attachments/assets/9c7bcbee-b8a4-4419-97cd-5b77d07c5545" />

**With caching:**

<img width="962" height="316" alt="Screenshot from 2026-11-28 10-05-28" src="https://github.com/user-attachments/assets/a52da4ed-a2f4-4109-9a64-167128cca8ff" />


#### **Cache hit vs. cache miss**

| Term               | Meaning                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Cache hit          | Requested data is already in the cache.                                                                |
| Cache miss         | Requested data is not in the cache, so the application must retrieve it from the original data source. |
| Cache eviction     | Removing cached data to free memory or make room for other data.                                       |
| Cache invalidation | Marking or removing cached data because it is no longer valid.                                         |
| TTL (Time to Live) | Defines how long an item remains valid in the cache.                                                   |

**Example:**

Imagine an e-commerce application with a product catalog.

- A customer requests product `ID=100`.
- The application checks the cache.
- If the product is cached, it returns the data immediately.
- If it is not cached, the application queries the database, stores the result in the cache, and returns it.

The next request for the same product can be served directly from the cache.

### **2. Amazon ElastiCache**

Amazon ElastiCache allows applications to retrieve frequently accessed data from an in-memory data store instead of repeatedly querying databases.

It supports two major engines:

- **Redis OSS / Valkey:** Advanced data structures, persistence options, replication, and more sophisticated caching capabilities.
- **Memcached:** Simple, distributed, in-memory key-value caching.

AWS also offers ElastiCache Serverless, which simplifies capacity management.

#### **2.1 Redis OSS / Valkey**

<img width="818" height="480" alt="Screenshot from 2026-11-28 10-10-23" src="https://github.com/user-attachments/assets/0fadc92b-0095-402e-a0a0-38670dc0dbed" />

#### **2.2 Memcached**

<img width="729" height="490" alt="Screenshot from 2026-11-28 10-12-20" src="https://github.com/user-attachments/assets/3c5c0e66-8291-4337-9dae-5295dade1ede" />

Memcached is a simple, distributed, in-memory key-value cache.

It is designed primarily for straightforward caching scenarios.

Characteristics:

- Stores data as key-value pairs.
- Supports multiple nodes.
- Distributes data across cache nodes.
- Supports expiration through TTL.
- Does not provide Redis-style persistence or advanced data structures.
- Commonly used to cache database query results.

**Example:**

```
Key: customer:500

Value:
{
  "id": 500,
  "name": "John"
}
```

### **3. Amazon DynamoDB Accelerator (DAX)**

A fully managed, in-memory cache designed specifically for Amazon DynamoDB.

DAX is designed to improve the read performance of DynamoDB tables.

It sits between the application and DynamoDB, caching frequently accessed items and query results.

<img width="957" height="410" alt="Screenshot from 2026-11-28 10-14-38" src="https://github.com/user-attachments/assets/c40056e8-48d5-41b0-b343-ec36984925c8" />

#### **How DAX works**

1. The application sends a read request to DAX.
2. DAX checks whether the requested data is cached.
3. On a cache hit, DAX returns the result without reading DynamoDB.
4. On a cache miss, DAX retrieves the data from DynamoDB and caches it.
5. Subsequent eligible reads can use the cached result.

DAX supports two main cache types:

| Cache       | Purpose                                           |
| ----------- | ------------------------------------------------- |
| Item cache  | Caches individual items retrieved by primary key. |
| Query cache | Caches results from Query and Scan operations.    |

#### **Important DAX characteristics**

- Designed specifically for DynamoDB.
- Provides microsecond read latency for cached data under suitable conditions.
- Supports eventually consistent reads from its cache.
- Strongly consistent reads are passed through to DynamoDB rather than served from the cache.
- Writes are passed to DynamoDB, and DAX updates its item cache for write-through behavior.
- Applications generally use a DAX client rather than the standard DynamoDB client.

**When should you use DAX?**

Use DAX when:

- Your application uses DynamoDB.
- It performs a large number of repeated read operations.
- Low read latency is important.
- Eventually consistent cached reads are acceptable.

Do not confuse DAX with ElastiCache. DAX is specifically designed for DynamoDB, while ElastiCache provides a more general-purpose caching layer.

### **4. Caching strategies**

A caching strategy defines how the application reads and writes data between the cache and the primary database.

Three important strategies are:

#### **4.1 Cache-aside (Lazy Loading)**

Very important

The application checks the cache first. If the data is missing, it retrieves the data from the database and stores it in the cache.

<img width="957" height="260" alt="Screenshot from 2026-11-28 10-18-31" src="https://github.com/user-attachments/assets/26a2d945-7dcf-4231-860a-b97375354780" />

Example:

```
public Product getProduct(Long id) {

    String key = "product:" + id;

    Product cached = cache.get(key);

    if (cached != null) {
        return cached;
    }

    Product product = repository.findById(id)
        .orElseThrow();

    cache.put(key, product);

    return product;
}
```

Advantages:

- Only requested data is loaded into the cache.
- Simple to implement.
- Cache failures can often be handled by falling back to the database.

Disadvantages:

- The first request is slower because it causes a cache miss.
- Cached data can become stale.
- Cache misses can overload the database if many requests happen simultaneously.

#### **4.2 Write-through**

When the application writes or updates data, the cache is updated as part of the write operation.

<img width="956" height="199" alt="Screenshot from 2026-11-28 10-19-38" src="https://github.com/user-attachments/assets/435d2efc-dd31-4551-bb9d-7b74904e6e9c" />

Advantages:

- Helps keep cached data current after successful writes.
- Reduces stale data caused by application updates.

Disadvantages:

- Writes can take longer.
- Data that is rarely read may still be placed in the cache.
- Updating two systems introduces failure-handling complexity.

#### **4.3 Write-behind (Write-back)**

The application writes data to the cache first. The cache or associated processing mechanism writes the data to the database asynchronously later.

<img width="960" height="296" alt="Screenshot from 2026-11-28 10-20-22" src="https://github.com/user-attachments/assets/2abdcd06-673c-4adc-ac8c-a85033f7ee14" />

Advantages:

- Can reduce write latency.
- Can combine or batch writes before persisting them.

Disadvantages:

- Data may be lost if the cache fails before persistence.
- Requires reliable asynchronous processing.
- The database may temporarily contain older data.

#### **Strategy comparison**

| Strategy      | Read behavior                        | Write behavior                                                |
| ------------- | ------------------------------------ | ------------------------------------------------------------- |
| Cache-aside   | Check cache; load on miss            | Application updates database and invalidates or updates cache |
| Write-through | Read from cache when available       | Update database and cache together                            |
| Write-behind  | Read from cache                      | Write cache first; persist asynchronously                     |
| Read-through  | Cache loads data from source on miss | Usually separate write strategy                               |

**Exam distinction:** Cache-aside is a common application-managed pattern. Write-through updates the cache as part of the write path. Write-behind delays persistence to the database.

### **5. Cache invalidation and expiration**

One of the biggest challenges with caching is ensuring that the application does not return outdated information.

Imagine this scenario:

1. A product costs R$ 250 in the database.
2. The application caches the product.
3. An administrator changes its price to R$ 300.
4. The cache still contains R$ 250.
5. Customers may receive the old price until the cache is updated or invalidated.

There are several ways to handle this.

#### **5.1 Time to Live (TTL)**

TTL defines how long an entry can remain in the cache before it expires.

Example:

```
Key: product:100
Value: {"name": "Keyboard", "price": 250}
TTL: 300 seconds
```

After five minutes, the cached entry expires. A subsequent request can retrieve the latest value from the database and populate the cache again.

TTL is useful for:

- Product catalogs.
- Configuration data.
- User profiles.
- Frequently accessed reference data.

#### **5.2 Explicit invalidation**

When data changes, the application removes the corresponding cache entry.

```
public void updateProduct(Product product) {

    repository.save(product);

    cache.evict("product:" + product.getId());
}
```

The next request causes a cache miss and loads the updated data from the database.

#### **5.3 Event-based invalidation**

A service publishes an event when data changes. Another component consumes the event and invalidates or refreshes the corresponding cache entry.

For example:

```
Product Service
      |
      | ProductUpdated event
      v
   Amazon SNS
      |
      v
Cache Invalidation Consumer
      |
      v
Amazon ElastiCache
```

This approach can be useful in microservices architectures where multiple applications maintain cached copies of shared information.

#### **5.4 Cache eviction policies**

When a cache reaches its memory limit, it may need to remove existing entries.

| Policy               | Meaning                                                                    |
| -------------------- | -------------------------------------------------------------------------- |
| LRU                  | Least Recently Used: removes entries that have not been accessed recently. |
| LFU                  | Least Frequently Used: removes entries accessed less frequently.           |
| FIFO                 | First In, First Out: removes the oldest inserted entries.                  |
| TTL-based expiration | Removes entries whose expiration time has passed.                          |

**Important distinction:**

- Expiration determines when data becomes invalid according to its TTL.
- Eviction determines which data is removed when memory is needed.
- Invalidation removes data because the application knows it is no longer valid.

#### **5.5 Common caching problems**

| Problem           | Explanation                                                                             | Possible solution                                 |
| ----------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Stale data        | Cache contains outdated information.                                                    | TTL, invalidation, write-through                  |
| Cache stampede    | Many requests simultaneously retrieve the same missing or expired data.                 | Locking, request coalescing, TTL jitter           |
| Cache penetration | Repeated requests for nonexistent records reach the database.                           | Cache negative results briefly, validate requests |
| Cache avalanche   | Many entries expire around the same time, causing a large increase in database traffic. | Add randomized TTL, stagger expiration            |

### **6. Other AWS caching services**

ElastiCache and DAX are important, but AWS also provides caching at other layers of an application.

**Amazon CloudFront**

Caches content at edge locations closer to users.

Typical use cases:

- Images, CSS, JavaScript and videos.
- Static website content.
- Cacheable API responses.


**Amazon API Gateway — API caching**

Can cache API responses for a configured stage and method, reducing calls to backend services.

Typical use cases:

- Frequently requested API responses.
- Read-heavy endpoints.
- Reducing backend processing.


**Amazon ElastiCache**

Caches application data in memory.

Typical use cases:

- Database query results.
- User sessions.
- Shopping carts.
- Frequently accessed business data.


**Amazon DynamoDB Accelerator (DAX)**

Caches DynamoDB items and query results.

Typical use cases:

- Read-heavy DynamoDB applications.
- Repeated reads requiring microsecond-level latency.

#### **Understand the difference**

| Service           | What it caches                   | Cache location / purpose          |
| ----------------- | -------------------------------- | --------------------------------- |
| ElastiCache       | Application data                 | In-memory cache                   |
| DAX               | DynamoDB items and query results | DynamoDB-specific in-memory cache |
| CloudFront        | HTTP content and responses       | Global edge locations             |
| API Gateway cache | API responses                    | API stage/method caching          |

A useful way to remember this:

- **ElastiCache:** Cache application data.
- **DAX:** Accelerate DynamoDB reads.
- **CloudFront:** Cache content closer to users.
- **API Gateway:** Cache API responses.

## 3.9 Specialized data storage based on access patterns

### What are specialized data stores?

<P align="justify">Purpose-built databases refer to databases designed specifically for a particular type of data model or access pattern, not universal relational databases. The core philosophy of AWS is "choosing the right tool for the right job": instead of forcing all data into a relational database, choose the most suitable storage engine based on the data form (document, graph, time series, etc.) and access patterns (read-intensive, complex relationship queries, etc.).

**📊 Main Types and Corresponding Services**

AWS offers more than 15 database engines, of which the following are typical specialized stores (in contrast to relational databases like RDS/Aurora):

- Graph database (Amazon Neptune): specialized in handling highly connected datasets, querying millions of relationships with millisecond latency. Typical scenarios include fraud detection, social networks, and recommendation systems.

- Time series database (Amazon Timestream): optimized for timestamped data (such as IoT device telemetry, DevOps metrics), providing extremely fast collection and analysis.

- Wide column database (Amazon Keyspaces): compatible with Apache Cassandra, suitable for large-scale industrial applications (such as equipment maintenance, fleet management), where column names and formats may vary between rows.

- Grid database (Amazon QLDB): provides immutable and cryptographically verifiable transaction records, used for systems of record, supply chains, or banking transactions.

- Document database (Amazon DocumentDB): MongoDB compatible, used to store JSON-like semi-structured data, suitable for content management, catalogs, and user profiles.

- In-memory database (Amazon ElastiCache / MemoryDB): Stores data directly in memory, providing microsecond latency, used for caching, session management, and game rankings.

### Access patterns

<P align="justify">"Use specialized data stores based on access patterns": first you describe how the application accesses the data; then you choose the storage whose model was designed for that type of access. The same dataset can have different access patterns — and the solution can combine more than one store (e.g., DynamoDB as the source of truth + OpenSearch for searching + ElastiCache for hot reads).

<P align="justify">An access pattern describes how an application will read and write data: what operations it performs, how often, which "key" it searches by, what volume it returns, and the expected latency. It is the central criterion for choosing the data store and modeling the keys/indexes.

In other words, the access pattern answers questions such as:

- What am I looking for? One item by ID? Multiple items from the same "group"? Free text? A time range?
- How do I search? By exact key, by range, by word match, by relationships between entities?
- How often and in what volume? Many small reads? A few huge reads? High-concurrency writes? Data that is only read once?
- What are the consistency and latency requirements? Do you need the most recent data? Can you accept occasional consistency? Do you need milliseconds?
- How does the data grow and age? Does it increase continuously? Does it need to expire? Does it need to be archived?

<P align="justify">**The central point of Skill 1.3.9 is: choosing specialized data storage based on the application's "access pattern," not the "data format."** Amazon OpenSearch Service is the typical representative of this skill in the exam—it's suitable for **full-text search, log analysis, and complex queries with relevance sorting**, not for generic transactional storage or simple key-value operations. The essence of the exam is to assess whether you can distinguish: when to use OpenSearch, when to use DynamoDB, and when to use RDS.

### 🎯 What OpenSearch Solves

OpenSearch is a fully managed service that inherits the capabilities of Elasticsearch, with key capabilities including:

- **Full-text search**: supports keyword matching, relevance scoring, and fuzzy search, suitable for scenarios such as product catalogs, articles, and documents where it is necessary to "find the most relevant content".
- **Log analytics and observability**: ingests large volumes of logs in near real-time through Kinesis Data Firehose for searching and visualization, making it a common solution for application monitoring and security analysis.
- **Complex querying and aggregation**: supports multi-field filtering, aggregations, and statistical analysis, which DynamoDB and RDS cannot match in flexibility.
- **Real-time dashboards**: OpenSearch Dashboards (equivalent to Kibana) provides visualization and alerts.

### ⚖️ Decision Comparison: OpenSearch vs. Other Storage Solutions

The following table helps you quickly make the distinction during the exam:

| Access Pattern | Recommended Storage | Reason |
|---|---|---|
| Full-text search, relevance matching, multi-field filtering, log analysis | **OpenSearch** | Designed specifically for search and analysis scenarios, supports relevance sorting and complex aggregations |
| Simple key search, high-scale write, single millisecond latency | **DynamoDB** | Key-value/document, suitable for highly concurrent PutItem/GetItem operations |
| Relational JOIN, multi-row transactions, ad hoc filtering | **RDS/Aurora** | SQL model, supports complex cross-table operations and transactions |
| Frequent read caching, low latency | **ElastiCache/DAX** | In-memory caching, not the source of truth for the data |

<P align="justify">**Exam Conclusion**: If the question scenario describes "keyword search in large volumes of text," "need for ranking by relevance," or "real-time analysis of logs and dashboards," the answer is usually OpenSearch. If it describes "simple search by ID" or "high-concurrency writing," choose DynamoDB.

### 🔗 Common Architectural Pattern: DynamoDB + OpenSearch

<P align="justify">In exams and practice, a common combination is to **use DynamoDB as the primary database and OpenSearch as the search layer**. DynamoDB supports fixed access patterns and high-performance writes, while OpenSearch supports flexible queries and full-text search. DynamoDB data is synchronized in real-time to OpenSearch via zero-ETL or Streams + Lambda for indexing, allowing the application to take advantage of both services.

<P align="justify">**Exam Pitfall**: OpenSearch is **not suitable as a primary database** for transactional storage. Official AWS best practices clearly state that the OpenSearch Service should be used to query data, not as the application's primary database. In the exam, if a question describes "need for strong transactions" or "source of truth for writes," do not choose OpenSearch.

