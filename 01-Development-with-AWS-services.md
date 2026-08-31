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


