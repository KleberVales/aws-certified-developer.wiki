# 1. Prepare application artifacts for deployment on AWS

## 1.1 Manage code module dependencies
## 1.2 Organize files and a directory structure for application deployment
## 1.3 Code repositories in deployment environments
## 1.4 Application requirements for resources
## 1.5 Application configurations for specific environments

# 2. Testing applications in development environments

## 2.1 Testing deployed code using AWS tools and services
## 2.2 Integration testing and simulating APIs for external dependencies
## 2.3 Testing applications using development endpoints
## 2.4 Application stack updates in existing environments
## 2.5 Testing event-driven applications

- AWS Lambda
- Amazon API Gateway
- AWS SAM
- AWS CloudFormation
- Amazon SQS
- Amazon SNS
- Amazon EventBridge
- Amazon CloudWatch

# 3. Automate deployment tests

## 3.1 Application testing events
## 3.2 Deploy API resources across multiple environments
## 3.3 Create application environments that use approved versions for integration testing
## 3.4 Infrastructure as Code (IaC)
## 3.5 Manage environments across individual AWS services
## 3.6 Amazon Q Developer to generate automated tests

- AWS Lambda	Test events, versions, and aliases.
- Amazon API Gateway	Stages, endpoints, and deploying APIs across environments.
- AWS SAM	Define, build, test, and deploy serverless applications.
- AWS CloudFormation	Infrastructure as Code (IaC), stacks, and stack updates.
- Amazon ECS	Container environments and task definitions.

# 4. Deploy the code using AWS Continuous Integration and Continuous Delivery (CI/CD) services

## 4.1 Lambda deployment package options
## 4.2 API Gateway stages and custom domains
## 4.3 Update existing IaC templates
## 4.4 Manage application environments using AWS services
## 4.5 Deployment strategies
## 4.6 Commit code to a repository to invoke build, test, and deploy actions
## 4.7 Orchestrated workflows to deploy code to different environments
## 4.8 Application rollbacks using existing deployment strategies
## 4.9 Labels and branches for version and release management
## 4.10 Existing runtime configurations to create dynamic deployments
## 4.11 Configure deployment strategies for application releases

- AWS CodePipeline	Orchestrate CI/CD pipelines and multiple deployment stages.
- AWS CodeBuild	Compile code, execute tests, and generate artifacts.
- AWS CodeDeploy	Deploy application versions and perform rollbacks.
- AWS CodeCommit	Git-based source code repository concepts.
- AWS CloudFormation	Deploy and update infrastructure.
- AWS SAM	Package and deploy serverless applications.
- AWS Lambda	Deployment packages, versions, aliases, and traffic shifting.
- Amazon API Gateway	Stages, custom domains, and stage variables.
- AWS AppConfig	Manage application configurations across environments.
- AWS Secrets Manager	Manage application secrets.
- Amazon ECS / AWS Fargate	Deploy and run containerized applications.
- Amazon S3	Store deployment artifacts.

---

.\
.\
.\
.\
.

---

# 1. Prepare application artifacts for deployment on AWS

## 1.1 Manage code module dependencies

Manage code module dependencies (e.g., environment variables, configuration files, container images) in the package.

### 1.1.1 Understanding code module dependencies

When preparing an application for deployment on AWS, you must ensure that all dependencies required by the application are available in the deployment package or environment.

A dependency is anything an application needs to execute correctly.

Dependencies can include:

- External libraries and frameworks.
- Environment variables.
- Configuration files.
- Runtime versions (Java, Python, Node.js).
- Container images.
- Database drivers.
- External services and APIs.
- Application-specific modules.

**Example:**

Imagine a Java Spring Boot application that connects to an Amazon RDS database and uses Amazon S3.

The application might require:

Dependency | Purpose
-- | --
Java 21 | Application runtime
Spring Boot | Application framework
PostgreSQL JDBC Driver | Database connectivity
AWS SDK for Java | Access AWS services
application.properties | Application configuration
Environment variables | Database credentials and application settings
Docker image | Package the application and runtime environment

If one of these dependencies is missing or incorrectly configured, the application may fail during startup or execution.

### 1.1.2 Dependency management

Dependency management is the process of defining, downloading, organizing, and packaging the libraries and modules required by an application.

For Java applications, common dependency management tools include:

- Maven
- Gradle

### 1.1.3 Environment variables

Environment variables allow applications to receive configuration values from their execution environment without changing application code.

They are especially useful when the same application needs to run in different environments:

- Development
- Testing
- Staging
- Production

For example, the application code should not need to change when the database endpoint changes from development to production.

**Example**

Suppose your Spring Boot application needs to connect to PostgreSQL.

Instead of hardcoding the connection information:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/devdb
spring.datasource.username=admin
spring.datasource.password=123456
```

You can use environment variables:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

**Environment variables in AWS Lambda**

AWS Lambda supports environment variables that can be configured independently of the function's deployment ZIP package.

Example:

```bash
aws lambda update-function-configuration \
  --function-name my-function \
  --environment "Variables={STAGE=production,LOG_LEVEL=INFO}"
```

In Java, retrieve the values using:

```java
String stage = System.getenv("STAGE");
String logLevel = System.getenv("LOG_LEVEL");
```

Important characteristics:

- Environment variables are key-value pairs.
- They are available to the function at runtime.
- They allow configuration changes without modifying application code.
- They are part of the function's version-specific configuration.
- The total size limit is 4 KB.
- Lambda encrypts environment variables at rest.

AWS provides two important services for managing sensitive configuration:

<img width="957" height="261" alt="Screenshot from 2026-12-04 18-05-45" src="https://github.com/user-attachments/assets/96cb8226-3f45-450c-8a52-914175170941" />

### 1.1.4 Container images and dependencies

A container image packages an application together with the components required to run it.

These components can include:
- Application code.
- Runtime (Java, Python, Node.js).
- Required libraries.
- System dependencies.
- Configuration files.
- Startup commands.

A Docker image helps maintain a consistent execution environment across development, testing, and production.

**Dockerfile example**

Consider a Spring Boot application running on Java 21.

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY build/libs/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Amazon Elastic Container Registry (ECR)**

<img width="953" height="130" alt="Screenshot from 2026-12-04 18-09-23" src="https://github.com/user-attachments/assets/e074a2ed-99db-45c1-b600-42665d83932d" />

Typical deployment workflow:

<img width="963" height="493" alt="Screenshot from 2026-12-04 18-09-55" src="https://github.com/user-attachments/assets/6fc20ed2-7875-4a98-842a-28df65a204d8" />

Example:

```bash
# Authenticate Docker with ECR
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag the image
docker tag my-spring-app:1.0 \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0

# Push the image
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
```


## 1.2 Organize files and a directory structure for application deployment

### 1.2.1 The core idea

Most AWS deployment services expect specific files in specific locations. If the structure is wrong, the deployment fails or behaves unexpectedly. The skill is knowing:

- What each service expects in the package (where the config file and the code go).
- What to exclude (secrets, tests, dev dependencies, .git).
- How to separate code, configuration, and infrastructure so one codebase can deploy to many environments.

#### A well-organized repository

```text
my-app/
├── src/                    # Application code
│   ├── handlers/
│   └── lib/
├── tests/                  # Excluded from the deploy package
├── config/                 # Per-environment, non-secret config
│   ├── dev.json
│   ├── staging.json
│   └── prod.json
├── scripts/                # Deployment hook scripts (CodeDeploy)
├── template.yaml           # SAM / CloudFormation (IaC)
├── samconfig.toml          # SAM deploy settings per environment
├── buildspec.yml           # CodeBuild (root by default)
├── appspec.yml             # CodeDeploy (must be at root)
├── Dockerfile              # If using containers
├── .dockerignore
├── .gitignore
├── package.json / requirements.txt
└── README.md
```

Principles

- Separate code from config: environment-specific values go in config files, environment variables, Parameter Store, or AppConfig, not hardcoded.
- Never commit secrets: use Secrets Manager or Parameter Store and add sensitive files to .gitignore.
- Keep infrastructure as code beside the app, version-controlled together.
- Keep the package minimal: ship only what runs.

### 1.2.2 AWS Lambda: Flat Structure and Root Directory Requirements

The directory structure must align with the deployment target service's "contract" for file locations. AWS services have strict requirements for the location of specific files within deployment packages. For example, Lambda requires the handler file to be at the root of the .zip package.

When deploying with a .zip package, Lambda's runtime searches for code in the /var/task directory (the root after extraction).

**Key Rules:**

- Python: The file containing the handler function (such as lambda_function.py) must be at the root of the .zip package, not inside a subdirectory.
- Node.js: Similarly, index.js or index.mjs must be at the root. node_modules folders should also be at the root level alongside the entry file.
- Dependencies: Python dependency folders (such as boto3/) should be directly at the root, not nested inside a package/ folder. The correct structure is: lambda_function.py + boto3/ + bin/ all at the same level.

Common Mistake: Compressing the entire project folder (such as my_function/) into a .zip will cause Lambda to be unable to find the handler, because the handler is actually located at my_function/lambda_function.py inside the zip, rather than at the root.

### 1.2.3 CodeDeploy (EC2/On-Premises): appspec.yml Must Be at the Root

When using CodeDeploy to deploy applications to EC2, the appspec.yml file is the "instruction manual" that tells CodeDeploy which files to copy where and which scripts to run.

#### Structural Requirements:

- appspec.yml must be located at the root directory of the source bundle. If it's placed in a subfolder, CodeDeploy will report an error and fail to deploy.
- Deployment scripts (such as scripts/start.sh) are typically placed in subdirectories, and then referenced in appspec.yml using relative paths.

Reference Structure (Spring Boot + Docker example):

```text
your-app/
├── appspec.yml          # Must be at root
├── docker-compose.yml
├── scripts/
│   ├── install.sh
│   ├── start.sh
│   └── stop.sh
└── imageDefinitions.json
```

In appspec.yml, the hooks section references scripts via location: scripts/start.sh.

### 1.2.4 AWS AppConfig: Organizing Configuration Files by Environment/Region

When using AppConfig to manage configuration for multiple environments, the directory structure needs to reflect the dimensions of "environment" or "region".

Recommended Structure:

```text
configuration-files.zip
└── appconfig-configurations
    └── MyConfigurations
        ├── us-east-1
        │   └── configuration.json
        └── us-west-2
            └── configuration.json
```

When creating a pipeline in CodePipeline, the Input artifact configuration path must exactly match this structure. For example, to reference the configuration for the us-west-2 region, fill in: appconfig-configurations/MyConfigurations/us-west-2/configuration.json.

### 1.2.5 Elastic Beanstalk (Python): Entry Point Naming Conventions

Elastic Beanstalk has implicit naming requirements for Python applications. By default, it looks for application.py and expects the WSGI object inside to be named application.

Typical Structure:

```text
my-flask-app/
├── application.py       # Entry point, must expose "application" object
├── requirements.txt     # Dependencies, EB will automatically run pip install
├── .ebextensions/
│   └── python.config    # Optional: customize environment variables, WSGIPath, etc.
└── .ebignore            # Exclude files that don't need deployment (such as .git, tests/)
```

If you use a different filename (such as app.py), you must specify it in .ebextensions with WSGIPath: app:app.

## 1.3 Code repositories in deployment environments

### 1.3.1 Understanding code repositories

A code repository is a storage location where application source code, configuration files, scripts, and other development assets are maintained and versioned.

#### Version control systems

Version control systems (VCS) track changes to files over time.

The most common example is Git.

Git allows developers to maintain a history of modifications and recover previous versions when necessary.

Important Git concepts:

Concept | Description
-- | --
Repository | Location containing project files and version history
Commit | A recorded change in the repository
Branch | An independent line of development
Merge | Combines changes from different branches
Clone | Creates a local copy of a repository
Pull | Retrieves and integrates remote changes
Push | Sends local commits to a remote repository
Tag | Identifies a specific point in repository history
Remote | Reference to another repository, commonly hosted on a server

#### Basic Git workflow

A typical developer workflow:

<img width="944" height="598" alt="Screenshot from 2026-12-05 08-57-09" src="https://github.com/user-attachments/assets/54375c87-95e8-4d02-b092-b66befac73a3" />

Example commands:

```bash
# Clone a repository
git clone git@github.com:organization/application.git

# Create a feature branch
git checkout -b feature/new-endpoint

# Check modified files
git status

# Stage changes
git add .

# Commit changes
git commit -m "Add new endpoint"

# Push branch to remote
git push origin feature/new-endpoint
```

AWS exam connection: A CI/CD pipeline can use a remote repository as the source of application code and automatically trigger a deployment when new changes are pushed.

### 1.3.2 AWS code repository services

AWS provides services for hosting source code and integrating repositories with deployment workflows.

The most important services to understand are:

<img width="966" height="562" alt="Screenshot from 2026-12-05 09-02-08" src="https://github.com/user-attachments/assets/b49211c4-d3f9-46c9-aecb-fded11b60924" />

Let's examine how these services work together.

### 1.3.3 AWS CodeCommit

AWS CodeCommit is a fully managed source control service that hosts private Git repositories.

It allows development teams to store and manage source code without maintaining their own Git servers.

#### Main characteristics
   - Supports Git-based version control.
   - Hosts private repositories.
   - Integrates with AWS IAM for access control.
   - Supports HTTPS and SSH connectivity.
   - Integrates with AWS developer tools.
   - Supports repository notifications and triggers.

Example repository structure:

```text
my-application/
│
├── src/
├── tests/
├── build.gradle
├── Dockerfile
├── buildspec.yml
└── README.md
```

Developers can interact with CodeCommit using standard Git commands.

For example:

```bash
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/my-application
```

#### Authentication and authorization

CodeCommit integrates with AWS IAM.

IAM policies control which users and roles can access repositories and perform operations.

Examples of permissions:

Permission | Purpose
-- | --
codecommit:GitPull | Clone and pull repository content
codecommit:GitPush | Push commits to a repository
codecommit:GetRepository | Retrieve repository information
codecommit:CreateRepository | Create a repository
codecommit:DeleteRepository | Delete a repository

For example, a developer may have permission to clone and push code but not delete repositories.

Important: Authentication establishes who the developer is. Authorization determines what that developer can do.

#### CodeCommit and deployment pipelines

CodeCommit can act as a source provider for CodePipeline.

For example:

- A developer pushes a new commit.
- CodePipeline detects the change.
- CodePipeline retrieves the source revision.
- CodeBuild compiles the application.
- Automated tests execute.
- The deployment stage releases the application.

<img width="948" height="473" alt="Screenshot from 2026-12-05 09-09-00" src="https://github.com/user-attachments/assets/b4c2a1bb-1bbe-4388-9875-11ef2449c20f" />

Important current AWS information: AWS CodeCommit stopped accepting new customers on July 25, 2024. Existing customers can continue using the service. For new repository integrations, external providers such as GitHub and GitLab are important alternatives.

This is worth knowing because the exam may reference CodeCommit as an AWS repository service, even though it is no longer available for new customers.

### 1.3.4 AWS CodeConnections – Connecting external repositories

AWS CodeConnections (formerly AWS CodeStar Connections) allows AWS services to connect to external source code providers.

Supported providers include:
- GitHub.
- GitHub Enterprise Server.
- GitLab.
- Bitbucket Cloud.

This is particularly useful when an organization maintains its source code outside AWS but wants to use AWS deployment services.

#### How CodeConnections works

Imagine that your Java application is stored in GitHub, but you want AWS CodePipeline to automatically deploy it.

Without a connection, you would need to establish and manage the integration between the external provider and AWS.

CodeConnections simplifies this integration.

<img width="943" height="393" alt="Screenshot from 2026-12-05 09-11-06" src="https://github.com/user-attachments/assets/2524645d-872a-4cc7-82f7-2a8d9290834a" />

### 1.3.5 AWS CodePipeline – Using repositories in deployment environments

<img width="964" height="120" alt="Screenshot from 2026-12-05 09-12-13" src="https://github.com/user-attachments/assets/454df5ed-a0f4-4b65-b32d-e3d6aad4b503" />

CodePipeline connects different services and automates the movement of application changes from source code to deployment.

A pipeline consists of stages and actions.

#### Pipeline stages

A common pipeline contains three main stages:

Stage | Responsibility | Example service
-- | -- | --
Source | Retrieve application source code | GitHub / CodeCommit
Build | Compile and test application | CodeBuild
Deploy | Release application | CodeDeploy / ECS / Lambda

Example:

<img width="942" height="413" alt="Screenshot from 2026-12-05 09-13-39" src="https://github.com/user-attachments/assets/0adb27aa-6373-4ac7-a8ea-b16607bd7160" />

### 1.3.6 AWS CodeBuild – Retrieving source code and building applications

<img width="972" height="142" alt="Screenshot from 2026-12-05 09-15-17" src="https://github.com/user-attachments/assets/8d932a08-68b1-48f1-94ea-90fbea1c5a0f" />

CodeBuild can retrieve source code from supported repositories and build the application automatically.

Supported source providers include:
- CodeCommit.
- GitHub.
- GitHub Enterprise.
- Bitbucket.
- Amazon S3.
- Other supported providers and integrations.

#### The buildspec.yml file

CodeBuild uses a build specification file called buildspec.yml.

This file defines the commands and configuration used during the build process.

By default, CodeBuild looks for:

```text
buildspec.yml
```

at the root of the source directory.

Example for a Java Spring Boot application using Gradle:

```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      java: corretto21

  pre_build:
    commands:
      - echo Starting build process

  build:
    commands:
      - ./gradlew clean test bootJar

  post_build:
    commands:
      - echo Build completed

artifacts:
  files:
    - build/libs/*.jar
```


## 1.4 Application requirements for resources

### 1.4.1 Overview

When deploying an application to AWS, you must ensure that the infrastructure provides enough resources to run it reliably.

An application has resource requirements such as:
- CPU: Processing capacity required to execute application code.
- Memory (RAM): Space required for application processes, runtime, caches, and data.
- Storage: Disk capacity and performance required for application files, logs, temporary files, and databases.
- Network capacity: Throughput and connectivity required by application workloads.
- Concurrency: Number of requests, tasks, or processes that may execute simultaneously.

The goal is to select AWS resources and configure their capacity according to the application's workload.

For the exam, understand how AWS services expose resource settings and how to choose an appropriate compute option.

Core idea: Application requirements should drive resource selection—not the other way around.

### 1.4.2 Understand application resource requirements

Before choosing an AWS service or instance type, identify the application's workload characteristics.

#### CPU requirements

CPU determines how much processing capacity is available to the application.

CPU-intensive workloads include:
- Image and video processing.
- Data compression and encryption.
- Complex calculations.
- Machine learning inference.
- Large data transformations.

A Java Spring Boot API may require more CPU when it performs intensive business calculations, processes many simultaneous requests, or executes complex transformations.

Important concepts:

Concept | Meaning
-- | --
vCPU | Virtual CPU capacity exposed by an AWS compute resource
CPU utilization | Percentage of allocated CPU capacity being used
CPU throttling | Restriction of CPU execution when a configured limit is reached
CPU-bound workload | Workload limited primarily by processing capacity

Exam tip: If an application has high CPU utilization and requests are becoming slower, increasing memory alone may not solve the problem. You may need more CPU capacity or a different compute configuration.

#### Memory requirements

Memory is used by the operating system, application processes, runtime, and in-memory data.

For Java applications, memory may be consumed by:
- JVM heap.
- JVM non-heap memory.
- Metaspace.
- Thread stacks.
- Direct buffers.
- Native libraries.
- Operating system processes.

Example:

```bash
java -Xms512m -Xmx2g -jar application.jar
```

JVM option | Meaning
-- | --
-Xms512m | Initial heap size
-Xmx2g | Maximum heap size

The JVM heap is only one part of the process's total memory consumption.

For example, configuring -Xmx2g does not mean that a container with 2 GB of memory is sufficient. The JVM also needs memory outside the heap, and the container or operating system needs resources too.

Exam tip: If a container is terminated because it exceeds its memory limit, increasing the JVM heap can make the problem worse.

#### Storage requirements

Applications may require storage for:
- Application binaries and dependencies.
- Temporary files.
- Logs.
- Uploaded files.
- Database files.
- Cached data.

Consider two different requirements:

Requirement | Relevant storage characteristic
-- | --
Store large files | Capacity
Read and write many small files | IOPS and latency
Process large sequential files | Throughput
Preserve data after instance replacement | Persistent storage

AWS storage choices include:
- Amazon EBS: Block storage for EC2 instances.
- Amazon EFS: Shared, elastic file storage.
- Amazon S3: Object storage for files and artifacts.
- Instance store: Temporary block storage physically associated with the host.

The correct choice depends on how the application accesses and retains data.

#### Network requirements

Network capacity matters for applications that:
- Exchange large volumes of data.
- Communicate with databases and external APIs.
- Serve large numbers of clients.
- Transfer files.
- Process streaming data.

When selecting compute resources, consider network bandwidth and connectivity requirements in addition to CPU and memory.

### 1.4.3 Amazon EC2: Select compute resources

<img width="972" height="142" alt="Screenshot from 2026-12-05 10-14-06" src="https://github.com/user-attachments/assets/e124fbd5-7c31-41bb-9777-3270995e9b72" />

#### EC2 instance families

AWS provides different instance families optimized for different workloads.

Instance family | Optimization | Typical workloads
-- | -- | --
General purpose (T, M) | Balanced CPU and memory | Web applications, APIs, development environments
Compute optimized (C) | High CPU performance | Batch processing, high-performance web servers
Memory optimized (R, X, u) | Large memory capacity | In-memory databases, caching, analytics
Storage optimized (I, D, H) | High local storage performance or capacity | Distributed databases, data processing
Accelerated computing (P, G, Inf, Trn) | Hardware accelerators | Machine learning, graphics, specialized workloads

Examples:
- t3.medium: General-purpose burstable instance.
- m7i.large: General-purpose instance.
- c7i.large: Compute-optimized instance.
- r7i.large: Memory-optimized instance.

The exact specifications depend on the instance type and generation.

#### Burstable performance instances

T-family instances provide a baseline CPU performance and can use CPU credits to burst above that baseline.

They are suitable for workloads with variable CPU demand.

For example:
- A small API normally uses little CPU.
- During a traffic spike, it temporarily needs more processing capacity.
- CPU credits allow it to burst above its baseline performance.

Important concepts:

Term | Meaning
-- | --
Baseline performance | Sustained CPU performance level
CPU credits | Units that represent available CPU burst capacity
Standard mode | Uses accumulated credits to burst above baseline
Unlimited mode | Can sustain higher CPU usage beyond accumulated credits, subject to additional charges when applicable

Exam tip: T-family instances are often appropriate for workloads with low average CPU utilization and occasional spikes. They are not necessarily the best choice for applications that continuously require high CPU utilization.

#### Choosing an EC2 instance

Consider this example:

A Spring Boot API requires:
- Consistent CPU performance.
- 8 GB of memory.
- Moderate network throughput.
- Continuous operation.

A memory-optimized instance may not be necessary if memory demand is moderate. A general-purpose instance could be more appropriate.

If the application instead performs intensive data processing, a compute-optimized instance may be a better fit.

Remember: Do not select an instance based only on the application's programming language. Select it based on measured resource consumption and workload characteristics.

### 1.4.4 Amazon ECS: Apply CPU and memory requirements to containers

<img width="973" height="147" alt="Screenshot from 2026-12-05 10-19-24" src="https://github.com/user-attachments/assets/dd4eb2f3-67c9-4108-ae64-db02061602d0" />

This is especially important when deploying Dockerized applications.

#### Task-level and container-level resources

An ECS task definition can specify CPU and memory at two levels:
- Task level: Resources allocated or available to the entire task.
- Container level: Resource reservations or limits for an individual container.

A task can contain multiple containers. For example, a task might run an application container and a logging sidecar.

Example task definition fragment:

```json
{
  "family": "spring-boot-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "1024",
  "memory": "2048",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/api:1.0",
      "essential": true,
      "memory": 1536,
      "cpu": 768,
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ]
    }
  ]
}
```

In this example:

Setting | Value | Meaning
-- | -- | --
Task CPU | 1024 CPU units | 1 vCPU
Task memory | 2048 MiB | 2 GiB
Container CPU | 768 CPU units | CPU allocation for the container
Container memory | 1536 MiB | Container memory limit

The task-level values define the overall task resources. The container-level settings configure resources for the individual container.

If a container exceeds its hard memory limit, it can be terminated.

Important distinction:
- memory: Hard memory limit for the container.
- memoryReservation: Soft memory reservation for the container on ECS with the EC2 launch type.

#### AWS Fargate CPU and memory combinations

When using Fargate, you cannot choose arbitrary CPU and memory combinations. The task definition must use a supported combination.

The following are common combinations for Linux tasks:

CPU | vCPU | Supported memory
-- | -- | --
256 | 0.25 | 512 MiB, 1 GB, 2 GB
512 | 0.5 | 1–4 GB
1024 | 1 | 2–8 GB
2048 | 2 | 4–16 GB
4096 | 4 | 8–30 GB
8192 | 8 | 16–60 GB
16384 | 16 | 32–120 GB
32768 | 32 | 60, 120, or 244 GB

Some larger configurations require specific Linux Fargate platform versions. Windows has a more limited set of supported combinations. Always check the current compatibility table. 
Amazon Elastic Container Service+1


Example:

Suppose your application requires:
- 1 vCPU.
- 3 GB RAM.
A valid Fargate configuration is:

```json
{
  "cpu": "1024",
  "memory": "3072"
}
```

But this combination is invalid:

```json
{
  "cpu": "256",
  "memory": "3072"
}
```

The second configuration is invalid because 0.25 vCPU does not support 3 GB of memory.

### 1.4.5 AWS Lambda: Memory also controls CPU capacity

<img width="973" height="147" alt="Screenshot from 2026-12-05 10-23-59" src="https://github.com/user-attachments/assets/b7d6304b-e8f8-4535-95ca-d30947aedc75" />

This is an important distinction from EC2 and ECS.

With Lambda, you do not independently select the function's vCPU count.

#### Memory configuration

Lambda allows memory allocation from:
- 128 MB
- Up to 10,240 MB (10 GB)
- In increments of 1 MB

At 1,769 MB, a function receives the equivalent of one vCPU's capacity. Increasing memory also increases the CPU power available to the function.

For example:

Lambda memory | CPU capacity
-- | --
128 MB | Very limited CPU capacity
512 MB | More CPU capacity
1,024 MB | More CPU capacity
1,769 MB | Equivalent of 1 vCPU
3,538 MB | Approximately 2 vCPUs worth of proportional CPU capacity

The final row is an approximate illustration of the proportional allocation, not a separately configurable vCPU setting.

### 1.5.6 Auto Scaling: Adjust resources according to demand

<img width="973" height="147" alt="Screenshot from 2026-12-05 10-26-26" src="https://github.com/user-attachments/assets/3c531034-a871-4aee-9d44-be0dbd7042e5" />

#### Vertical scaling versus horizontal scaling

These are two fundamental scaling approaches.

<img width="953" height="559" alt="Screenshot from 2026-12-05 10-27-02" src="https://github.com/user-attachments/assets/3d5daa6e-f156-4be1-8caa-b906e4b78321" />

<img width="953" height="691" alt="Screenshot from 2026-12-05 10-27-28" src="https://github.com/user-attachments/assets/c1813e26-483e-4d11-b4b9-a4f266b1200c" />

Scaling type | What changes? | Example
-- | -- | --
Vertical | Resources per instance | 2 vCPUs → 4 vCPUs
Horizontal | Number of instances or tasks | 2 instances → 5 instances

#### EC2 Auto Scaling

An EC2 Auto Scaling group manages a collection of EC2 instances.

You can define:
- Minimum capacity: Lowest number of instances.
- Desired capacity: Target number of instances.
- Maximum capacity: Highest number of instances.

Example:
```text
Minimum capacity: 2
Desired capacity: 2
Maximum capacity: 6
```

When demand increases, Auto Scaling can launch additional instances, up to the maximum capacity.

When demand decreases, it can terminate unnecessary instances, respecting the minimum capacity.

## 1.5 Application configurations for specific environments

### 1.5.1 Overview

Applications often need different configurations depending on the environment where they run.

For example, a Spring Boot application deployed to development, testing, staging, and production may use the same application code but different configuration values.

Typical environment-specific settings include:
- Database connection URLs.
- API endpoints.
- Logging levels.
- Feature flags.
- Timeout values.
- Retry policies.
- Cache settings.
- Resource limits.
- External service credentials.

The objective is to separate application configuration from application code so that you can deploy the same application artifact to multiple environments without rebuilding it for each environment.

Core idea: The application code should remain consistent across environments, while configuration values change according to the target environment.

For the AWS exam, focus on:
1. Environment-specific configuration.
2. Environment variables and configuration files.
3. AWS Systems Manager Parameter Store.
4. AWS Secrets Manager.
5. AWS AppConfig.
6. Configuration deployment strategies and validation.
7. IAM permissions and secure configuration management.

### 1.5.2 Environment-specific configuration

Consider a Spring Boot REST API that connects to a database.

The application may run in four environments:

Environment | Database | Logging level | Feature
-- | -- | -- | --
Development | Development database | DEBUG | Experimental features enabled
Testing | Test database | INFO | Test features enabled
Staging | Staging database | INFO | Production-like behavior
Production | Production database | WARN | Stable features enabled

The application code does not need to change between these environments.

Only the configuration changes.

**Why separate configuration from code?**

Benefits include:

Benefit | Explanation
-- | --
Reusability | The same application artifact works in different environments
Security | Sensitive values do not need to be embedded in source code
Flexibility | Configuration can change without rebuilding the application
Maintainability | Configuration is easier to manage centrally
Deployment consistency | Reduces differences between development and production
Operational control | Changes can be deployed independently of application releases

Exam tip: If a question describes the need to change application settings without modifying or redeploying application code, consider external configuration services such as AWS AppConfig or Parameter Store.

### 1.5.3 AWS AppConfig

<img width="988" height="142" alt="Screenshot from 2026-12-05 13-43-05" src="https://github.com/user-attachments/assets/8a87d4a5-5681-4edc-ab59-6c44f1928e99" />

It is especially useful when configuration changes frequently or must be deployed safely without rebuilding and redeploying the application.

Examples:
- Enable or disable a feature without deploying new code.
- Change an API timeout.
- Adjust retry behavior.
- Change a percentage-based rollout.
- Update application settings in production.
- Deploy a configuration gradually and automatically roll it back if problems occur.

AWS AppConfig supports feature flags and free-form configuration data.

**Why use AWS AppConfig?**

Imagine an e-commerce application that introduces a new payment method.

Without feature flags, you might need to deploy new application code every time you want to enable or disable that payment method.

With AppConfig, the application can contain the feature implementation, while AppConfig controls whether the feature is enabled.

For example:

```json
{
  "newPaymentMethod": {
    "enabled": false
  }
}
```

To enable it, you deploy a new configuration:

```json
{
  "newPaymentMethod": {
    "enabled": true
  }
}
```

The application reads the new configuration and changes its behavior without requiring a new application deployment.

Important distinction: AppConfig does not create application features. Developers implement the feature in the application; AppConfig controls configuration values and feature availability.

### 1.5.4 AWS AppConfig components

To use AppConfig, understand five important concepts:
1. Application.
2. Environment.
3. Configuration profile.
4. Configuration version.
5. Deployment strategy.

**Application**

An AppConfig application is a logical namespace that organizes configuration resources for an application.

Example:

```text
Application: SmartSalesStore
``` 

This represents the application whose configuration you want to manage.

**Environment**

An environment represents a deployment target or logical group of targets.

Examples:

```text
Development
Testing
Staging
Production
```

You can associate CloudWatch alarms with an environment so AppConfig can monitor deployments and roll back problematic changes.

An environment is a logical AppConfig resource; it does not automatically create an EC2 instance, ECS cluster, or Lambda function.

**Configuration profile**

A configuration profile defines the configuration data that AppConfig manages.

It tells AppConfig where the configuration is stored and what type of configuration it represents.

AppConfig supports two main configuration profile types:

Profile type | Purpose | Example
-- | -- | --
Feature flags | Enable or disable application features | Enable a new checkout
Free-form configuration | Store general application settings | API timeout, retry count, service limits

A configuration profile can use the AppConfig hosted configuration store or an external source, such as Parameter Store, S3, or Secrets Manager.

The hosted configuration store is recommended when you want to use the full set of AppConfig capabilities.


**Configuration version**

A configuration version represents a particular revision of configuration data.

For example:

```text
Version 1:
{
  "timeout": 5
}

Version 2:
{
  "timeout": 10
}
```

You can deploy a specific configuration version to an environment.

This makes configuration changes traceable and allows you to return to an earlier version when necessary.

**Deployment strategy**

A deployment strategy defines how quickly a configuration change is released to the targets.

For example, you can release a configuration gradually instead of making it available to all application instances immediately.

Deployment strategies can control:
- The percentage of targets receiving the configuration.
- The rate at which the rollout progresses.
- The time between rollout steps.
- The monitoring or bake period after deployment.

AppConfig structure

<img width="946" height="588" alt="Screenshot from 2026-12-05 13-48-47" src="https://github.com/user-attachments/assets/99241510-dc10-4d50-be8d-63a7b22ea0d7" />

# 2. Testing applications in development environments

## 2.1 Testing deployed code using AWS tools and services

### **2.1.1 Overview**

Testing deployed code means verifying that an application works correctly after it has been deployed to an AWS environment.

Unlike unit testing, which tests individual functions or classes in isolation, testing deployed code verifies how the application behaves when running with actual AWS resources and services.

For example, imagine you have developed a Spring Boot REST API and deployed it to Amazon ECS.

You need to verify that:

- The application starts successfully.
- The API endpoints respond correctly.
- The application can connect to its database.
- IAM permissions allow access to required AWS services.
- Network connectivity is working.
- Logs and metrics are being generated.
- Errors are handled correctly.
- The application performs as expected under load.

AWS provides several services and tools to support this process.

#### **Main AWS services and tools to understand**

| AWS service/tool         | Testing purpose                                         |
| ------------------------ | ------------------------------------------------------- |
| AWS CodeBuild            | Run automated tests during build workflows              |
| AWS CodePipeline         | Orchestrate build, test, and deployment stages          |
| Amazon CloudWatch        | Monitor logs, metrics, alarms, and application behavior |
| AWS X-Ray                | Trace requests across distributed applications          |
| AWS Lambda testing tools | Invoke and test deployed Lambda functions               |
| Amazon API Gateway       | Test deployed API endpoints                             |
| AWS Systems Manager      | Execute commands and inspect managed EC2 instances      |
| AWS SAM CLI              | Build, locally test, and invoke serverless applications |
| AWS CLI / SDKs           | Invoke AWS services and inspect deployed resources      |

**Core idea:** Testing does not end when the code compiles. You must verify the deployed application's behavior in its target AWS environment.

### **2.1.2 Types of application testing**

Before studying the AWS services, understand the main testing categories.

#### **I. Unit testing**

Unit tests validate individual components in isolation.

Example:

```
@Test
void shouldCalculateTotalPrice() {
    OrderService service = new OrderService();

    BigDecimal result =
        service.calculateTotal(
            new BigDecimal("100.00"),
            new BigDecimal("10.00")
        );

    assertEquals(
        new BigDecimal("110.00"),
        result
    );
}
```

This test verifies application logic without requiring AWS infrastructure.

Typical tools:

- JUnit.
- Mockito.
- AssertJ.

#### **II. Integration testing**

Integration tests verify whether multiple components work together.

Examples:

- Application connects to PostgreSQL.
- Service writes and reads data from DynamoDB.
- Application publishes a message to Amazon SQS.
- Lambda function accesses an S3 bucket.

Integration tests may use real AWS resources, local test infrastructure, or controlled test doubles.

#### **III. End-to-end testing**

End-to-end tests verify the complete application flow.

Example:

```
Client
  |
  v
API Gateway
  |
  v
Lambda Function
  |
  v
DynamoDB
  |
  v
API Response
```

An end-to-end test can submit an HTTP request and verify that the expected response is returned after the complete flow executes.

#### **IV. Smoke testing**

Smoke tests are quick tests performed after deployment to verify that the most important functionality is available.

Examples:

- Application health endpoint returns HTTP 200.
- API Gateway responds successfully.
- Lambda function can be invoked.
- Application can connect to its database.

Example:

```
curl -i https://api.example.com/health
```

Expected response:

```
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"UP"}
```

Smoke tests are useful immediately after deployment because they help detect major failures before the environment is used by testers or customers.

#### **V. Regression testing**

Regression testing verifies that new code changes have not broken existing functionality.

For example, after modifying the checkout service, you execute existing tests to ensure that customer registration, product searches, and order creation still work.

#### **VI. Performance and load testing**

These tests evaluate how an application behaves under different workloads.

Examples:

- Response time with 100 concurrent users.
- Throughput under high request volume.
- CPU and memory consumption.
- Behavior during traffic spikes.
- Ability to recover after temporary failures.

AWS tools such as CloudWatch and AWS Distributed Load Testing solutions can support performance analysis and test execution.

#### **Testing types compared**

| Test type        | Main objective                                     | Typical execution            |
| ---------------- | -------------------------------------------------- | ---------------------------- |
| Unit             | Validate isolated logic                            | During development/build     |
| Integration      | Validate component interactions                    | During build or test stage   |
| End-to-end       | Validate complete application flow                 | Against deployed environment |
| Smoke            | Verify basic deployment health                     | Immediately after deployment |
| Regression       | Detect previously working functionality that broke | After code changes           |
| Performance/load | Evaluate capacity and response times               | Dedicated test environment   |

**Exam tip:** If a question asks how to verify that an application works after deployment, consider smoke tests, integration tests, and end-to-end tests rather than relying only on unit tests.

### 2.1.3 AWS CodeBuild: Run automated tests

<img width="954" height="149" alt="Screenshot from 2026-12-05 17-02-46" src="https://github.com/user-attachments/assets/c7ccd562-63be-4a52-a3a2-353cf661633d" />

#### I. How CodeBuild supports testing

CodeBuild can execute:
- Unit tests.
- Integration tests.
- Functional tests.
- Configuration tests.
- Code coverage analysis.

You define the build and test commands in a file named buildspec.yml.

For a Java Spring Boot application using Gradle:

```JSON
version: 0.2

phases:
  install:
    runtime-versions:
      java: corretto21

  pre_build:
    commands:
      - echo Starting tests

  build:
    commands:
      - ./gradlew clean test
      - ./gradlew bootJar

reports:
  junit-reports:
    files:
      - "**/build/test-results/test/*.xml"
    file-format: JUNITXML

artifacts:
  files:
    - build/libs/*.jar
```

This buildspec performs the following operations:

Phase | Responsibility
-- | --
install | Configures the build runtime
pre_build | Performs preparation steps
build | Runs tests and builds the application
reports | Publishes test results
artifacts | Defines files to be exported

The reports section is particularly important because it allows CodeBuild to generate test reports from files produced by your test framework.

#### II. CodeBuild test reports

CodeBuild supports report groups that collect test results from build executions.

Supported test report formats include:
- JUnit XML.
- NUnit XML.
- NUnit3 XML.
- TestNG XML.
- Cucumber JSON.
- Visual Studio TRX.

For Java projects, JUnit XML is commonly generated by Maven Surefire or Gradle test tasks.

The CodeBuild report provides information such as:
- Number of tests executed.
- Passed tests.
- Failed tests.
- Test execution duration.
- Individual test results.

CodeBuild test reports normally expire after 30 days. You can export raw test result files to Amazon S3 when you need longer-term retention.

#### III. Understanding the reports section

Example:

```yaml
reports:
  junit-reports:
    files:
      - "**/build/test-results/test/*.xml"
    file-format: JUNITXML
```

Important details:

Property | Meaning
-- | --
reports | Defines test report groups
junit-reports | Name of the report group
files | Locations of test result files
file-format | Format of the test results

The test command must actually generate the XML files before CodeBuild can publish the report.

Important: Defining a report group does not execute the tests. You must run the test command in a build phase.

#### IV. Test failure and build failure

Suppose your build executes:

```bash
./gradlew test
```

If a test fails, Gradle normally returns a nonzero exit code.

CodeBuild detects the failed command and the build can fail.

This is useful in a CI pipeline because failed tests can prevent subsequent deployment stages from executing.

Exam scenario: A company wants to run JUnit tests and view individual test failures in the AWS console. Use CodeBuild with a reports section in buildspec.yml.

### 2.1.4 AWS CodePipeline: Automate testing in the deployment workflow

<img width="954" height="149" alt="Screenshot from 2026-12-05 17-07-51" src="https://github.com/user-attachments/assets/678e6b61-bb16-48e2-bdb6-dce1a5248381" />

CodePipeline is not itself a test execution engine. It orchestrates the services and actions that perform testing.

#### I. Example pipeline

```text
Source
  |
  v
Build
  |
  v
Test
  |
  v
Deploy to Development
  |
  v
Integration / Smoke Tests
  |
  v
Deploy to Production
```

Possible actions:

Stage | AWS service/action | Purpose
-- | -- | --
Source | CodeCommit / GitHub connection | Retrieve application code
Build | CodeBuild | Compile and package application
Test | CodeBuild | Execute automated tests
Deploy | CodeDeploy / CloudFormation / ECS action | Deploy application
Validation | CodeBuild | Execute smoke or integration tests

### 2.1.5 Amazon CloudWatch: Monitor and troubleshoot deployed applications
### 2.1.5 AWS X-Ray and distributed tracing
### 2.1.6 Test deployed AWS Lambda functions
### 2.1.7 AWS Systems Manager Run Command: Test and inspect EC2 applications
### 2.1.8 AWS CodeDeploy: Validate deployments with lifecycle hooks

## 2.2 Integration testing and simulating APIs for external dependencies

### 2.2.1 Overview

This skill focuses on testing how your application interacts with external systems and services, especially when those dependencies are unavailable, expensive, slow, or difficult to reproduce in a development environment.

You need to understand two complementary approaches:

- Integration testing: Verify that different components work together correctly, including communication with databases, APIs, queues, and AWS services.
- Mocking external dependencies: Simulate the behavior of external services so you can test your application without depending on the real service.

### 2.2.2 Mocking External Dependencies

Mock is a fake object that returns pre-programmed responses. It does not run real logic, does not maintain realistic state, and does not enforce real behavior.

When your code calls third-party APIs (e.g., Stripe, Salesforce) or other AWS services during development, you should isolate that dependency.

**Implementation Pattern (Python/Lambda Example):**

```python
# business_logic.py
import requests

def process_payment(order_id, amount):
    response = requests.post("https://api.paymentgateway.com/charge", json={"amount": amount})
    if response.status_code == 200:
        return {"status": "success", "order": order_id}
    raise Exception("Payment failed")

# test_business_logic.py
from unittest.mock import patch, Mock

@patch("business_logic.requests.post")
def test_process_payment_success(mock_post):
    # Configure the mock to return a successful response
    mock_response = Mock()
    mock_response.status_code = 200
    mock_post.return_value = mock_response

    result = process_payment("order-123", 100)
    
    assert result["status"] == "success"
    # Verify the external API was called with correct parameters
    mock_post.assert_called_once_with(
        "https://api.paymentgateway.com/charge", 
        json={"amount": 100}
    )
```

Instead of calling a third-party client directly inside your handler, encapsulate it. Then use unittest.mock or pytest-mock to replace it.

#### Simulating External APIs with API Gateway Mock Integrations

If you need to provide a stub API endpoint for frontend or dependent teams to develop against before the real backend is ready, use Amazon API Gateway Mock Integrations .

This feature generates a response directly from API Gateway without invoking any backend Lambda or HTTP endpoint. You configure the method's integration request and response mapping templates.

Example: Return a fixed 200 response to unblock a frontend team.

```json
// Integration Request Mapping Template
{
  "statusCode": 200
}
```

```json
// Integration Response Mapping Template
{
  "statusCode": 200,
  "message": "This is a mock response. Real backend not yet connected."
}
``` 

You can also inject logic based on query parameters to simulate different status codes (e.g., 200 for internal scope, 403 for external) .

### 2.2.3 Integration Testing

Once your unit/mock tests pass, you should validate against real AWS services in a staging environment.

**Using SAM CLI Local:**

You can run your Lambda and API Gateway locally to test integration before deploying .

```bash
sam local start-api
```

This spins up a local HTTP server that invokes your Lambda functions. You can then use curl or Postman to send real HTTP requests and verify the response.

**Using a Real Test Account (Staging):**

Deploy your SAM template to a dedicated staging stack. This is the only way to verify:

- IAM Permissions: Does the Lambda execution role actually have permission to write to the DynamoDB table? 
- Event Source Mappings: Does the SQS trigger actually fire and batch messages correctly? 
- Network/VPC: If your Lambda is in a VPC, can it reach the external API or the RDS instance?

Best Practice: Run your mock-based tests on every pull request (fast, cheap). Run your true integration tests against a staging environment before merging to production (slower, but validates real cloud behavior) .

## 2.3 Testing applications using development endpoints

### 2.3.1 Overview

This skill focuses on testing applications through dedicated development and testing endpoints before exposing changes to production users.

A key AWS service for this skill is Amazon API Gateway. It allows you to create, configure, deploy, and manage APIs with separate stages such as:
- dev – development and debugging.
- test – automated integration testing.
- staging – pre-production validation.
- prod – production traffic.

You should understand how API Gateway stages work, how deployments are associated with stages, how to configure stage-specific settings, and how to invoke development endpoints without affecting production.

Exam objective: Given an application that uses API Gateway, identify how to expose and test a new API version in a development environment while keeping the production API isolated.

### 2.3.2 Amazon API Gateway

Amazon API Gateway is a managed service for creating, publishing, securing, monitoring, and managing APIs.

It can act as the entry point to backend services such as:
- AWS Lambda functions.
- HTTP-based applications running on Amazon ECS or EC2.
- Other HTTP endpoints.
- AWS services through service integrations.

**API Gateway request flow**

<img width="945" height="453" alt="Screenshot from 2026-12-06 08-28-01" src="https://github.com/user-attachments/assets/e02678e0-f0aa-4bfa-b034-fe84a158b5de" />

API Gateway handles the API-facing layer. It can apply authorization, request validation, throttling, logging, and other API management features before invoking the backend.

**API Gateway API types**

API type | Characteristics | Common use
-- | -- | --
REST API | Feature-rich API management, resource-based model | APIs requiring features such as usage plans, API keys, request validation, and caching
HTTP API | Simpler, lower-cost API option with lower latency in many use cases | Lightweight HTTP APIs and Lambda proxy integrations
WebSocket API | Maintains persistent, bidirectional connections | Chat, live notifications, real-time applications

Exam tip: Do not assume every API Gateway feature is available for every API type. For example, REST API features such as API caching and usage plans should not automatically be attributed to HTTP APIs.

### 2.3.3 API Gateway stages

A stage is a named reference to a deployment of your API—essentially a snapshot of your API at a point in time. Each stage has its own invoke URL, and you can configure it independently with settings like caching, throttling, logging, and stage variables .

A **deployment** is a snapshot of your API configuration at a particular point in time.

A **stage** is a named reference to a deployment.

Think of it this way:
- Deployment = a specific version of your API.
- Stage = an environment or lifecycle reference that points to that version.

A stage is a named reference to a deployed API configuration.

It represents an environment or a version of your API that clients can invoke.

For example:

```text
API Gateway
    |
    +-- dev
    |
    +-- test
    |
    +-- staging
    |
    +-- prod
``` 

Each stage can have its own settings and deployment reference.


### 2.3.4 Stage variables

Stage variables are key-value pairs associated with an API Gateway stage.

They allow you to configure different integration values for different stages without changing the API's overall structure.

They are similar to environment variables, but they are managed by API Gateway.

**Example: different backend for each stage**

Suppose you have two Lambda functions:

```text
orders-function-dev
orders-function-prod
```

You want to use the same API configuration but invoke a different Lambda function depending on the stage.

You can define:

Stage | Variable | Value
-- | -- | --
dev | lambdaFunction | orders-function-dev
prod | lambdaFunction | orders-function-prod

For a REST API Lambda integration, the integration URI can reference the variable:

```text
arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:123456789012:function:${stageVariables.lambdaFunction}/invocations
```

When a request reaches the dev stage, API Gateway substitutes the variable with orders-function-dev.

When it reaches prod, it substitutes orders-function-prod.

<img width="942" height="285" alt="Screenshot from 2026-12-06 08-41-12" src="https://github.com/user-attachments/assets/fed475d0-cb1f-41a8-bde7-cac544df618f" />

### 2.3.5 Testing API Gateway endpoints

There are two important ways to test API Gateway APIs:

1. Test a method using the API Gateway console.
2. Invoke a deployed API through its stage endpoint.

These approaches are different.

**Test a method before deployment**

For REST APIs, API Gateway provides a Test feature in the method configuration.

You can use it to test an API method without first creating a deployment.

Example:

```text
GET /orders/123
```

**Invoke a deployed development endpoint**

After deploying the API to dev, you can call the endpoint using tools such as:
- curl
- Postman
- Browser
- Application code
- Automated integration tests

Example REST API URL:

```text
https://abc123.execute-api.us-east-1.amazonaws.com/dev/orders
```

Test with curl:

```bash
curl -X GET \
  https://abc123.execute-api.us-east-1.amazonaws.com/dev/orders
```

Create an order:

```bash
curl -X POST \
  https://abc123.execute-api.us-east-1.amazonaws.com/dev/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "CUST-123",
    "amount": 150.00
  }'
``` 

### 2.3.6 Canary deployments for API Gateway

Another important concept is the canary release.

A canary deployment allows you to test a new API deployment with only a percentage of incoming traffic while the existing deployment continues serving the rest.

This is particularly useful when you want to validate a new API version under real traffic conditions.

**How canary deployment works**

Suppose your production API currently uses Version 1.

You deploy Version 2 and configure a canary release that receives 10% of the traffic.

<img width="947" height="392" alt="Screenshot from 2026-12-06 08-58-03" src="https://github.com/user-attachments/assets/edc0ae09-7255-4726-8ad2-1110df117450" />


### 2.3.7 REST API vs. HTTP API deployment behavior

The exam may ask you to distinguish API Gateway REST APIs and HTTP APIs.

One particularly important difference is automatic deployment.

Feature | REST API | HTTP API
-- | -- | --
Named stages | Yes | Yes
Deployment snapshots | Explicit deployments | Deployments supported
Automatic deployment | Not the same automatic stage behavior as HTTP APIs | Can be enabled per stage
Default stage | No special $default stage behavior | Supports $default
Stage variables | Supported | Supported
Canary deployment | Supported | Do not assume REST API canary capabilities apply


## 2.4 Application stack updates in existing environments

### 2.4.1 Overview

This skill focuses on updating an application stack that has already been deployed to an environment, such as development, testing, or staging, without unnecessarily recreating the infrastructure or affecting other environments.

The core exam concept is: AWS SAM deploys via CloudFormation, so updating an existing stack means updating the CloudFormation stack—you do not create a new stack or manually modify resources.

The main AWS technologies and concepts to understand are:
- AWS SAM (Serverless Application Model): Defines and deploys serverless application infrastructure.
- AWS CloudFormation: Provisions and updates infrastructure using templates and stacks.
- CloudFormation stacks: Represent deployed collections of AWS resources.
- Parameters and parameter overrides: Allow the same template to be deployed with different environment-specific values.
- SAM configuration files: Store deployment settings for different environments.
- Change sets: Preview infrastructure changes before applying them.
- Stack updates and rollback: Apply changes while managing deployment failures.

Exam objective: Given an existing application deployed in multiple environments, understand how to update one environment using the same infrastructure template while preserving environment-specific configuration and avoiding unintended changes to other environments.

### 2.4.2 AWS SAM and CloudFormation

#### What is AWS SAM?

AWS SAM is an open-source framework for building and deploying serverless applications on AWS.

It simplifies the definition of resources such as:
- AWS Lambda functions.
- Amazon API Gateway APIs.
- Amazon DynamoDB tables.
- Amazon SQS queues.
- Amazon SNS topics.
- Event source mappings.

SAM uses a template based on AWS CloudFormation.

Example architecture:

<img width="943" height="434" alt="Screenshot from 2026-12-06 09-24-03" src="https://github.com/user-attachments/assets/4fa6425c-bd41-4dd8-a5ff-687236f56648" />

The important relationship is:
- SAM defines the serverless application.
- CloudFormation manages the infrastructure lifecycle.
- A CloudFormation stack represents a deployed instance of the template.

#### What is a CloudFormation stack?

A CloudFormation stack is a collection of AWS resources managed as a single unit.

For example, an application stack named orders-dev might contain:

```text
orders-dev
    |
    +-- Lambda function
    |
    +-- API Gateway API
    |
    +-- DynamoDB table
    |
    +-- SQS queue
    |
    +-- IAM execution role
```

You can update the stack by submitting a modified template.

CloudFormation compares the desired configuration with the existing stack and determines which resources need to be created, updated, replaced, or deleted.

Important: Updating a stack does not mean recreating every resource. CloudFormation attempts to modify only the resources affected by the template changes, according to each resource's update behavior.

### 2.4.3 Deploying the same application to multiple environments

A common deployment strategy is to use the same SAM template for development, staging, and production, but configure each environment independently.

For example:

<img width="953" height="304" alt="Screenshot from 2026-12-06 09-25-37" src="https://github.com/user-attachments/assets/e21f3154-5aff-4b6f-9530-862810dff559" />

The same template defines the resources, but each environment can have different:
- Stack names.
- Database table names.
- Lambda environment variables.
- API configuration.
- Resource sizes and capacity settings.
- AWS accounts or Regions.
- Deployment parameters.

#### Why use separate stacks?

A separate CloudFormation stack provides an independent deployment boundary.

For example:

Environment | Stack name | DynamoDB table
-- | -- | --
Development | orders-dev | orders-dev-table
Staging | orders-staging | orders-staging-table
Production | orders-prod | orders-prod-table

This allows you to update staging without modifying the production stack.

Important distinction:
- Different stages of API Gateway can reference different API deployments.
- Different CloudFormation stacks represent separate infrastructure deployments.
- A SAM configuration environment selects deployment settings; it does not automatically create an isolated AWS environment unless the settings point to a separate stack/account/Region.

### 2.4.4 AWS SAM

AWS SAM (Serverless Application Model) is an open-source framework for building, testing, and deploying serverless applications on AWS. It consists of two main parts:

- A template specification — a shorthand syntax that extends CloudFormation, purpose-built for serverless resources (Lambda, API Gateway, DynamoDB, SQS, etc.).
- A CLI tool (sam) — commands for building, testing locally, and deploying those templates.

#### I. Configure environments using AWS SAM

There are two important ways to provide environment-specific configuration:
1. Parameters in the SAM template.
2. SAM CLI configuration environments in samconfig.toml.

- a. Define parameters in template.yaml

Suppose you have an application that uses DynamoDB.

You can define a parameter for the table name:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - prod

Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Sub 'orders-${Environment}'
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: id
          AttributeType: S
      KeySchema:
        - AttributeName: id
          KeyType: HASH

  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: java21
      Handler: com.example.OrderHandler::handleRequest
      CodeUri: .
      Environment:
        Variables:
          TABLE_NAME: !Ref OrdersTable
          ENVIRONMENT: !Ref Environment
``` 

Notice:
- Environment is a CloudFormation parameter.
- !Ref Environment retrieves its value.
- !Sub builds a resource name using the parameter.
- The Lambda function receives the table name through its environment variables.

This allows one template to define multiple environments.

- b. Deploy using parameter overrides

You can specify a different parameter value when deploying each environment.

Development:

```bash
sam deploy \
  --stack-name orders-dev \
  --parameter-overrides Environment=dev \
  --capabilities CAPABILITY_IAM \
  --resolve-s3
```

Staging:

```bash
sam deploy \
  --stack-name orders-staging \
  --parameter-overrides Environment=staging \
  --capabilities CAPABILITY_IAM \
  --resolve-s3
```

Production:

```bash
sam deploy \
  --stack-name orders-prod \
  --parameter-overrides Environment=prod \
  --capabilities CAPABILITY_IAM \
  --resolve-s3
``` 

The --parameter-overrides option supplies CloudFormation parameter values.

Exam tip: If a question asks how to reuse the same SAM template with different environment-specific values, think about template parameters and parameter overrides.

#### II. Updating an existing environment with AWS SAM

Now let's focus on the central scenario of this skill.

You already have an application deployed to staging:

```text
CloudFormation stack: orders-staging

Resources:
    OrdersFunction
    OrdersTable
    OrdersApi
```

You modify the application:
- Add a new Lambda function.
- Update the existing Lambda code.
- Add a new API endpoint.
- Change a DynamoDB configuration.

You want to deploy these changes to the existing staging environment.

- The deployment workflow

<img width="846" height="482" alt="Screenshot from 2026-12-06 09-58-52" src="https://github.com/user-attachments/assets/f64deed2-b76f-4b99-b754-1d27bc911dde" />


### 2.4.5 CloudFormation

AWS CloudFormation is a service that lets you model and provision your entire AWS infrastructure using a text file (a template). Instead of manually creating resources one by one, you describe what you want, and CloudFormation handles the provisioning, configuration, and dependencies for you.

**Core Concepts: Templates and Stacks**

The easiest way to understand CloudFormation is through its two main concepts:

- Templates: These are your blueprints. They are text files (in JSON or YAML format) that declare the AWS resources you want (like EC2 instances, databases, or Lambda functions) and their properties . Because they are just text, you can store them in a version control system to track changes over time .

- Stacks: When you submit a template to CloudFormation, it creates a "stack." A stack is a single unit that manages all the resources defined in that template as a group. If you delete the stack, CloudFormation deletes all the resources within it, making cleanup easy and reliable .

#### I. CloudFormation change sets

A change set lets you preview what CloudFormation intends to do before updating an existing stack.

This is particularly important when updating staging or production infrastructure.

- a. Why use change sets?

Suppose you modify a DynamoDB table in your SAM template.

You want to know whether CloudFormation will:  
Add a resource.  
Modify a resource.  
Delete a resource.  
Replace an existing resource.

A change set provides this preview.

<img width="945" height="469" alt="Screenshot from 2026-12-06 10-04-40" src="https://github.com/user-attachments/assets/43501074-7cf1-400d-b135-a95a24ef59de" />

- b. Types of resource changes

Change set action | Meaning
-- | --
Add | Create a new resource
Modify | Update an existing resource
Remove | Delete a resource from the stack
Replacement | Recreate a resource with a new physical ID

Example:

Your original stack contains:

```text
OrdersFunction
OrdersTable
OrdersApi
```

You modify the template to add an SQS queue and update the Lambda function.

The change set might show:

```text
OrdersFunction   Modify
OrdersTable      No change
OrdersApi        No change
OrdersQueue      Add
```

This allows you to review the expected infrastructure changes before applying them.

- c. Create a change set with AWS CLI

For a CloudFormation stack, you can create a change set directly:

```bash
aws cloudformation create-change-set \
  --stack-name orders-staging \
  --change-set-name update-orders-staging \
  --change-set-type UPDATE \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM
```

Then inspect it:

```bash
aws cloudformation describe-change-set \
  --stack-name orders-staging \
  --change-set-name update-orders-staging
```

Execute it:

```bash
aws cloudformation execute-change-set \
  --stack-name orders-staging \
  --change-set-name update-orders-staging
```

This example assumes a template that can be supplied directly in the request. For a packaged SAM application, use the SAM deployment workflow, which uploads artifacts and prepares the CloudFormation template.

#### II. Understanding CloudFormation resource update behavior

Not all resource changes have the same impact.

When you update a stack, CloudFormation can perform three important types of updates.

a. No interruption

The resource is updated without disrupting its operation or changing its physical ID.

Example:

```text
Existing Lambda function
        |
        v
Update supported configuration
        |
        v
Same physical resource
```

b. Some interruption

The resource is updated, but it may experience temporary service disruption.

Example:

An EC2 instance property might require a temporary interruption while the service reconfigures it.

c. Replacement

CloudFormation creates a replacement resource, updates references to it, and normally deletes the old resource afterward.

Example:

```text
Existing resource: Database-A
          |
          v
Change requires replacement
          |
          v
Create Database-B
          |
          v
Update references
          |
          v
Delete Database-A
```

This can have serious implications for databases and other stateful resources.

Update behavior | Physical ID | Possible impact
-- | -- | --
No interruption | Unchanged | Minimal disruption
Some interruption | Unchanged | Temporary interruption
Replacement | Changes | New resource created; old resource normally deleted

## 2.5 Testing event-driven applications

### 2.5.1 Understanding event-driven architecture

An event-driven architecture (EDA) is a software architecture in which components communicate by producing and consuming events.

An event represents something that has happened in the system.

Examples:
- An order was created.
- A payment was approved.
- A customer was registered.
- A file was uploaded to Amazon S3.
- An inventory item was updated.

Instead of one service directly calling another service and waiting for a response, the producer publishes an event. Another component processes that event independently.

#### Main components

<img width="945" height="506" alt="Screenshot from 2026-12-07 10-50-58" src="https://github.com/user-attachments/assets/8708b46b-680e-4cb5-b042-089203c22886" />

Component | Responsibility
-- | --
Producer | Creates and publishes events
Event | Describes something that happened
Broker | Receives and routes events or messages
Consumer | Receives and processes events
Event source | The service or resource that generates events
Target | The destination that receives an event
DLQ | Stores messages or events that could not be processed successfully

### 2.5.2 AWS services used in event-driven architectures

The most important AWS services for this skill are:

<img width="931" height="772" alt="Screenshot from 2026-12-07 10-53-03" src="https://github.com/user-attachments/assets/18325569-efce-4891-acba-243b316f5b73" />


### 2.5.3 Testing Amazon SQS event-driven applications

#### Understanding SQS

Amazon Simple Queue Service (SQS) allows producers to send messages to a queue. Consumers retrieve and process those messages.

There are two main queue types:

Feature | Standard queue | FIFO queue
-- | -- | --
Throughput | Very high | Supports ordering and deduplication
Message ordering | Best-effort | Strict within a message group
Delivery | At least once | Designed for exactly-once processing semantics within its deduplication window
Duplicate messages | Possible | Deduplication reduces duplicates during its deduplication interval
Typical use | Independent background tasks | Ordered transactions or workflows

Important: FIFO deduplication does not guarantee that your entire application processes a business operation exactly once. Consumers should still be idempotent.

#### Visibility timeout

When a consumer receives a message, SQS temporarily hides it from other consumers.

This period is called the visibility timeout.

```text
1. Message is sent to SQS
          |
          v
2. Consumer receives message
          |
          v
3. Message becomes invisible
          |
          v
4. Consumer processes message
          |
          v
5. Consumer deletes message
          |
          v
6. Message is permanently removed
```

What happens if processing fails?
- If the consumer does not delete the message, it becomes visible again after the visibility timeout.
- Another consumer can receive and process it.
- The same message may therefore be processed more than once.

Testing scenarios:
- Process a message successfully.
- Simulate a consumer crash before deleting the message.
- Verify that the message becomes available again.
- Verify that duplicate processing does not create duplicate business operations.
- Test a visibility timeout that is too short for the processing duration.

#### Dead-letter queues (DLQs)

A DLQ stores messages that cannot be successfully processed after a configured number of receives.

Example:

```text
Orders Queue
     |
     v
Lambda Consumer
     |
     +---- Success ----> Delete message
     |
     +---- Failure ----> Retry
                              |
                              v
                      Maximum receives reached
                              |
                              v
                         Dead-letter Queue
``` 

The SQS redrive policy defines:
- maxReceiveCount: how many receives are allowed before moving a message to the DLQ.
- deadLetterTargetArn: the destination DLQ.

Example configuration:

```json
{
  "maxReceiveCount": 3,
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:123456789012:orders-dlq"
}
``` 

### 2.5.4 Testing Amazon SNS applications

#### Understanding SNS

Amazon Simple Notification Service (SNS) is a publish/subscribe messaging service.

A producer publishes a message to a topic. SNS distributes that message to subscribed endpoints.

Common subscribers include:
- Amazon SQS queues.
- AWS Lambda functions.
- HTTPS endpoints.
- Email endpoints.
- SMS endpoints.

Example: An order is created and multiple services need to react to the event.

```text
                 Order Service
                      |
                      | Publish
                      v
                  SNS Topic
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        SQS          Lambda      Email
     Inventory     Notification  Customer
      Service        Service
``` 

This pattern is called fan-out.

#### Testing SNS

Publish a message:

```bash
aws sns publish \
  --topic-arn arn:aws:sns:us-east-1:123456789012:orders \
  --message '{"orderId":"1001","status":"CREATED"}'
```

Check the response for a MessageId. This confirms that SNS accepted the publish request, not that every subscriber completed its processing.

To test the complete workflow:
1. Publish a test message.
2. Verify that the expected subscribers receive it.
3. Verify that each consumer processes it correctly.
4. Simulate a subscriber failure.
5. Verify retry and failure handling.
6. Inspect the appropriate logs and metrics.

### 2.5.5 Testing Amazon EventBridge applications

#### Understanding EventBridge

Amazon EventBridge is a serverless event bus that receives events and routes them to targets based on rules.

An event generally contains:
- source: identifies the event source.
- detail-type: describes the event category.
- detail: contains event-specific information.
- time: event timestamp.
- resources: related resources.

Example event:

```json
{
  "Source": "com.example.orders",
  "DetailType": "OrderCreated",
  "Detail": "{\"orderId\":\"1001\",\"status\":\"CREATED\"}",
  "EventBusName": "orders-event-bus"
}
``` 

#### EventBridge architecture

```text
Event Producer
      |
      v
Event Bus
      |
      v
Event Rule
      |
      | Event pattern matches
      v
Target
      |
      +---- Lambda
      +---- SQS
      +---- SNS
      +---- Step Functions
```

The rule determines which events should be delivered to which targets.

### 2.5.6 Testing AWS Lambda with event sources

### 2.5.7 Testing Amazon Kinesis Data Streams

### 2.5.8 Testing DynamoDB Streams

### 2.5.9 Idempotency and duplicate event processing

In event-driven applications, idempotency means that processing the same event multiple times produces the same result as processing it once, while duplicate event processing is the phenomenon where the same event is delivered to and executed by a function multiple times. Because AWS's event sources (such as SQS, DynamoDB Streams, SNS) universally follow at-least-once delivery semantics, duplicate events are inevitable, so Lambda functions must be designed to be idempotent.

#### At-least-once delivery

Many AWS event integrations provide at-least-once delivery.

This means an event may be delivered more than once.

For example:

```text
SQS Message
    |
    v
Lambda processes order 1001
    |
    v
Database updated successfully
    |
    v
Lambda crashes before message deletion
    |
    v
SQS makes message visible again
    |
    v
Lambda processes order 1001 again
``` 

If your application charges a customer's credit card twice, duplicate processing becomes a serious business problem.

AWS recommends designing Lambda functions to be idempotent because event source mappings can process records more than once.

#### What is idempotency?

An operation is idempotent when executing it multiple times produces the same final result as executing it once.

Example:

```text
First execution:
Order 1001 -> PAID

Second execution:
Order 1001 -> PAID

Third execution:
Order 1001 -> PAID
```

The operation does not create another payment or another order update.

#### Implementing idempotency

A common approach is to use a unique event or business identifier.

Example:

```text
Incoming Event
      |
      v
Check eventId in database
      |
      +---- Already processed
      |          |
      |          v
      |       Ignore event
      |
      +---- Not processed
                 |
                 v
          Process business logic
                 |
                 v
          Record eventId
``` 

Example Java 21 pseudocode:

```java
public void process(OrderCreatedEvent event) {

    if (repository.existsByEventId(event.eventId())) {
        return;
    }

    paymentService.process(event.orderId());

    repository.saveProcessedEvent(event.eventId());
}
``` 

This is a simplified illustration. In production, the business operation and recording of the processed event should be coordinated atomically where possible. Otherwise, a failure between those operations can still cause inconsistent results.

# 3. Automate deployment tests

## 3.1 Application testing events

### 3.1.1 Overview

Application test events are predefined inputs used to validate application behavior without requiring a complete production deployment or real users.

In AWS, test events commonly consist of JSON payloads that simulate requests, messages, or other events received by application components.

They help developers verify:
- Application logic and business rules.
- Input validation and error handling.
- Integration with AWS services.
- Event-driven application behavior.
- Compatibility with different event sources.

Main AWS services and tools:

Service / Tool | Purpose
-- | --
AWS Lambda | Execute functions using test event payloads.
Amazon API Gateway | Test API requests and integrations.
AWS SAM | Build and locally test serverless applications.
AWS CLI | Invoke Lambda functions with JSON payloads.
Amazon EventBridge | Generate events to test event-driven applications.

### 3.1.2 AWS Lambda – Creating Test Events

AWS Lambda allows developers to create and execute test events directly from the Lambda console.

A test event is a JSON document representing the input received by a Lambda function.

#### Example: Testing a Lambda function

Consider a Lambda function that processes customer registration requests.

Example Lambda function (Python):

```python
import json

def lambda_handler(event, context):

    name = event.get("name")
    email = event.get("email")

    if not name or not email:
        return {
            "statusCode": 400,
            "body": json.dumps({
                "message": "Name and email are required"
            })
        }

    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": "Customer registered",
            "name": name,
            "email": email
        })
    }
``` 

Create a test event with the following JSON:

```json
{
    "name": "John",
    "email": "john@example.com"
}
```

Expected result:

```json
{
    "statusCode": 200,
    "body": "{\"message\": \"Customer registered\", \"name\": \"John\", \"email\": \"john@example.com\"}"
}
```

The Lambda console sends the JSON payload to the function and displays the execution result.

### 3.1.3 Understanding the JSON event structure

One of the most important concepts for the AWS exam is that the event JSON structure depends on the service invoking Lambda.

Lambda does not receive the same JSON structure from every AWS service.

For example:

#### Direct invocation

When you invoke Lambda directly with a custom payload:

```json
{
    "customerId": 123,
    "action": "CREATE"
}
``` 

Your handler receives the same structure:

```python
def lambda_handler(event, context):
    customer_id = event["customerId"]
    action = event["action"]
``` 

#### API Gateway event

When API Gateway invokes Lambda through a proxy integration, Lambda receives an event containing HTTP request information.

Example (API Gateway REST API proxy event):

```json
{
    "resource": "/customers",
    "path": "/customers",
    "httpMethod": "POST",
    "headers": {
        "Content-Type": "application/json"
    },
    "body": "{\"name\":\"John\",\"email\":\"john@example.com\"}",
    "isBase64Encoded": false
}
```

Notice that the customer data is inside the body property.

The Lambda function must extract and parse it:

```python
import json

def lambda_handler(event, context):

    body = json.loads(event["body"])

    name = body["name"]
    email = body["email"]

    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": "Customer received",
            "name": name
        })
    }
```

Exam tip: If the question describes API Gateway proxy integration, don't assume that the Lambda event is simply the request body. It usually contains HTTP metadata, query parameters, headers, path parameters, and a body.

#### Amazon SQS event

When SQS triggers Lambda, the event contains a Records array.

```json
{
    "Records": [
        {
            "messageId": "12345",
            "body": "{\"orderId\":1001,\"status\":\"CREATED\"}",
            "eventSource": "aws:sqs"
        }
    ]
}
```

The function processes the messages:

```python
def lambda_handler(event, context):

    for record in event["Records"]:
        message = json.loads(record["body"])
        order_id = message["orderId"]

        print(f"Processing order {order_id}")
```

#### Amazon S3 event

When an object is uploaded to an S3 bucket and triggers Lambda, the event contains information about the bucket and object.

```json
{
    "Records": [
        {
            "eventSource": "aws:s3",
            "eventName": "ObjectCreated:Put",
            "s3": {
                "bucket": {
                    "name": "my-upload-bucket"
                },
                "object": {
                    "key": "documents/file.pdf"
                }
            }
        }
    ]
}
```

The Lambda function can extract the bucket and object key:

```python
def lambda_handler(event, context):

    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = record["s3"]["object"]["key"]

        print(f"Bucket: {bucket}, Object: {key}")
``` 

### 3.1.4 Generating test events with AWS SAM

AWS Serverless Application Model (SAM) provides tools to generate sample event payloads and invoke Lambda functions locally.

This is particularly useful when developing serverless applications.

#### Generate an API Gateway event

Command:

```bash
sam local generate-event apigateway http-api-proxy \
    > events/apigateway_event.json
``` 

This generates a sample JSON event representing an API Gateway HTTP API proxy request.

You can modify the generated JSON to represent your application's test scenario.

#### Invoke Lambda locally

Command:

```bash
sam local invoke CustomerFunction \
    --event events/apigateway_event.json
``` 

Where:
- CustomerFunction is the logical ID of the function in the SAM template.
- --event specifies the JSON event file.


## 3.2 Deploy API resources across multiple environments

### 3.2.1 Overview

Deploying API resources across multiple environments means creating isolated deployment targets (stages) for development, testing, and production, each with its own configuration, backend integrations, and lifecycle. For the DVA-C02 exam, you must understand how API Gateway stages work, how to use stage variables to differentiate environments, and how to automate multi-environment deployments using IaC tools like AWS SAM and CloudFormation.

**Key AWS concepts**

Concept | Purpose
-- | --
API Gateway Stage | Represents a named deployment environment.
API Deployment | A snapshot of API configuration deployed to a stage.
Stage Variables | Configuration values that can change depending on the stage.
Custom Domain | Provides a friendly domain name for an API.
Base Path Mapping / API Mapping | Routes a custom domain path to a specific API stage.
AWS SAM | Defines and deploys serverless APIs and their supporting resources.
CloudFormation | Automates infrastructure deployment across environments.


### 3.2.2 API Gateway Stages

A stage is a named, logical reference to the lifecycle state of your API (e.g., dev, test, prod). Each stage is a snapshot of your API configuration that clients can invoke via a unique URL .

Amazon API Gateway supports deploying an API to multiple stages.

Each stage represents a separately accessible deployment of the API.

Example architecture:

<img width="949" height="615" alt="Screenshot from 2026-12-07 16-07-58" src="https://github.com/user-attachments/assets/bb1b1e8c-610b-47e3-9836-f95601d6fe0e" />

#### CLI Example (HTTP API):

```bash
# Create a deployment
aws apigatewayv2 create-deployment --api-id abc123 --region us-east-1

# Create a new stage associated with that deployment
aws apigatewayv2 create-stage --api-id abc123 --deployment-id fedcba \
  --stage-name prod --region us-east-1

# Update an existing stage to point to a new deployment
aws apigatewayv2 update-stage --api-id abc123 --stage-name prod \
  --deployment-id newdep456 --region us-east-1
```

#### REST API vs. HTTP API – Deployment Differences

AWS API Gateway supports REST APIs and HTTP APIs. Both support stages, but there are important differences.

Feature | REST API | HTTP API
-- | -- | --
Stages | Supported | Supported
Named stages | Supported | Supported
$default stage | No | Yes
Automatic deployment | Not the standard behavior | Supported
Stage variables | Supported | Supported
API caching | Supported | Not supported
Canary deployments | Supported | Not supported

### 3.2.3 Stage Variables

Stage variables are key-value pairs associated with an API Gateway stage.

They allow the same API configuration to use different backend resources depending on the environment.

Think of stage variables as environment-specific configuration values.

#### Example: Different Lambda functions

Suppose you have two Lambda functions:

```text
customer-service-dev
customer-service-prod
``` 

You want the same API Gateway resource to invoke different Lambda functions depending on the stage.

Configure the following stage variables:

Stage | Variable | Value
-- | -- | --
dev | lambdaFunction | customer-service-dev
prod | lambdaFunction | customer-service-prod


### 3.2.4 Automating Deployments with AWS SAM

AWS Serverless Application Model (SAM) simplifies the deployment of serverless applications.

It allows you to define API Gateway resources, Lambda functions, permissions and other AWS resources using Infrastructure as Code.

You can use the same SAM template to deploy your application to different environments.

#### Example SAM template

Consider the following template:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - test
      - prod

Resources:

  CustomerFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub customer-service-${Environment}
      Runtime: python3.12
      Handler: app.lambda_handler
      CodeUri: src/
      Environment:
        Variables:
          ENVIRONMENT: !Ref Environment

  CustomerApi:
    Type: AWS::Serverless::Api
    Properties:
      StageName: !Ref Environment

  CustomerFunctionPermission:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunction
      FunctionName: !Ref CustomerFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub
        - arn:${AWS::Partition}:execute-api:${AWS::Region}:${AWS::AccountId}:${ApiId}/*/GET/customers
        - ApiId: !Ref CustomerApi

  CustomerApiGet:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub customer-api-handler-${Environment}
      Runtime: python3.12
      Handler: app.lambda_handler
      CodeUri: src/
      Events:
        GetCustomers:
          Type: Api
          Properties:
            RestApiId: !Ref CustomerApi
            Path: /customers
            Method: GET
``` 

This illustrates how a parameter can determine the environment name and stage.

For example:

```bash
sam deploy \
    --stack-name customer-api-dev \
    --parameter-overrides Environment=dev \
    --capabilities CAPABILITY_IAM
```

For testing:

```bash
sam deploy \
    --stack-name customer-api-test \
    --parameter-overrides Environment=test \
    --capabilities CAPABILITY_IAM
```

For production:

```bash
sam deploy \
    --stack-name customer-api-prod \
    --parameter-overrides Environment=prod \
    --capabilities CAPABILITY_IAM
``` 

## 3.3 Create application environments that use approved versions for integration testing

### 3.3.1 Overview

The objective of this skill is to understand how to create isolated application environments and control which application versions are deployed to each environment.

In a typical software development lifecycle, applications move through multiple environments:
- Development (DEV): Developers implement and test new features.
- Testing (TEST): QA teams execute automated and integration tests.
- Staging (STG): A production-like environment used for final validation.
- Production (PROD): The environment serving real customers.

The main principle is:

Integration tests should run against an approved application version, not necessarily the latest version available.

For example:
1. Developer deploys version 1.0.0 to DEV.
2. Version 1.0.0 passes initial tests.
3. Version 1.0.0 is promoted to TEST.
4. Integration tests validate the application and its dependencies.
5. Once approved, the same version is promoted to STAGING and eventually PROD.

This approach provides consistency, traceability, and safer deployments.

<img width="949" height="712" alt="Screenshot from 2026-12-08 09-41-16" src="https://github.com/user-attachments/assets/2db3e6d8-3d89-40c1-810f-7954e2763984" />

AWS provides several services and mechanisms to implement this strategy. The exam specifically mentions:
1. AWS Lambda aliases.
2. Container image tags.
3. AWS Amplify branches.
4. AWS Copilot environments.

Let's understand each one.

### 3.3.2 AWS Lambda Aliases

<img width="834" height="103" alt="Screenshot from 2026-12-08 09-44-11" src="https://github.com/user-attachments/assets/f02df1ca-bb00-4fd8-9005-fae65e2a7c14" />

An AWS Lambda function can have multiple published versions.

Each published version is an immutable snapshot of the function code and configuration (with some qualifications for external dependencies and service configuration).

For example:

Version | Description
-- | --
$LATEST | Latest unpublished changes
1 | First published version
2 | Second published version
3 | Third published version

A Lambda alias is a named pointer to a specific published version.

Think of an alias as an environment reference.

Example:

Alias | Points to
-- | --
dev | Version 3
test | Version 2
prod | Version 1

This allows different environments to invoke different versions of the same Lambda function.

**How aliases work**

<img width="808" height="498" alt="Screenshot from 2026-12-08 09-46-55" src="https://github.com/user-attachments/assets/f1838229-b92d-4dd8-9363-2dede71335c1" />

Suppose you have a Lambda function called:

OrderProcessor

You publish three versions:
- Version 1: Initial implementation.
- Version 2: Improved order processing.
- Version 3: New payment integration.

`You can configure:`

```text
OrderProcessor
    |
    |-- Version 1
    |-- Version 2
    |-- Version 3
    |
    |-- dev  --> Version 3
    |-- test --> Version 2
    |-- prod --> Version 1
``` 
The TEST environment can continue using version 2 while developers work on version 3.

### 3.3.3 Container Image Tags

<img width="913" height="106" alt="Screenshot from 2026-12-08 09-49-14" src="https://github.com/user-attachments/assets/2d40f867-b840-4172-b75c-9996cddfe8e4" />

Containerized applications are commonly deployed using Docker images.

An image contains the application and its runtime dependencies.

For example:

```text
order-service:1.0.0
order-service:1.1.0
order-service:latest
```

A container image tag identifies a particular image in a container registry.

AWS services such as Amazon ECS, Amazon EKS, and AWS App Runner can use container images stored in Amazon ECR.

**Using tags for different environments**

Imagine an application called order-service.

You build and push images to Amazon ECR:

```text
order-service:1.0.0
order-service:1.1.0
order-service:1.2.0
``` 

You can deploy different image versions to different environments:

Environment | Image
-- | --
DEV | order-service:1.2.0
TEST | order-service:1.1.0
PROD | order-service:1.0.0

This allows TEST and PROD to continue using approved versions while development progresses.

### 3.3.4 AWS Amplify Branches

<img width="791" height="105" alt="Screenshot from 2026-12-08 09-52-14" src="https://github.com/user-attachments/assets/9f41db2e-684a-445d-a9da-3178ddbc9682" />

AWS Amplify provides tools to build, deploy, and host web applications.

One of its important capabilities is branch-based deployments.

Amplify can connect to a Git repository, such as GitHub, and automatically create separate deployment environments for different Git branches.

**How branch-based environments work**

Imagine a GitHub repository with the following branches:

```text
main
develop
feature/payment
``` 

You can configure Amplify to deploy each branch independently.

Git branch | Amplify environment | Purpose
-- | -- | --
develop | DEV | Development and initial testing
main | PROD | Production
feature/payment | Preview | Testing a new feature

<img width="561" height="523" alt="Screenshot from 2026-12-08 09-53-54" src="https://github.com/user-attachments/assets/a5b7a98a-86b2-4911-a1b3-03cc4bc22bd1" />

Each branch can have its own deployment URL.

For example:

```text
develop:
https://develop.example.amplifyapp.com

main:
https://main.example.amplifyapp.com

feature/payment:
https://feature-payment.example.amplifyapp.com
``` 

When developers push changes to a connected branch, Amplify can automatically build and deploy the application.

This enables continuous integration and continuous deployment (CI/CD).

**Pull request previews**

One particularly useful feature is Pull Request Preview.

Suppose a developer creates a pull request:

```text
feature/payment → develop
``` 

Amplify can automatically create a temporary deployment for that pull request.

The QA team can access the preview URL and test the proposed changes before merging them.

Workflow:
1. Developer creates a feature branch.
2. Developer pushes changes.
3. Developer opens a pull request.
4. Amplify builds a preview environment.
5. QA performs integration and acceptance testing.
6. The pull request is approved and merged.
7. Amplify deploys the updated target branch.

<img width="914" height="354" alt="Screenshot from 2026-12-08 09-59-17" src="https://github.com/user-attachments/assets/ec95e70e-ff31-401e-8a8d-dec1db0208c7" />


### 3.3.5 AWS Copilot Environments

<img width="891" height="106" alt="Screenshot from 2026-12-08 10-04-58" src="https://github.com/user-attachments/assets/7b7f1ac6-552e-408f-8002-1475241d49fb" />

AWS Copilot is a command-line tool designed to simplify the deployment and management of containerized applications on AWS.

It helps developers deploy applications and manage infrastructure using AWS services, particularly:
- Amazon ECS.
- AWS Fargate.
- AWS App Mesh (for supported architectures).
- Amazon ECR.
- AWS CloudFormation.

An important concept in Copilot is the environment.

A Copilot environment represents an isolated deployment environment for an application.

For example:

```text
Application: my-store

    |
    |-- Environment: dev
    |       |
    |       |-- Frontend service
    |       |-- Order service
    |       |-- Product service
    |
    |-- Environment: test
    |       |
    |       |-- Frontend service
    |       |-- Order service
    |       |-- Product service
    |
    |-- Environment: prod
            |
            |-- Frontend service
            |-- Order service
            |-- Product service
``` 

Each environment has its own deployed resources and configuration.

**Creating environments with Copilot**

First, initialize an application:

```bash
copilot init
``` 

Create a development environment:

```bash
copilot env init --name dev
```

Deploy the environment:

```bash
copilot env deploy --name dev
```

Create a test environment:

```bash
copilot env init --name test
``` 

Deploy it:

```bash
copilot env deploy --name test
```

You can deploy application services to a specific environment:

```bash
copilot svc deploy \
    --name orders \
    --env test
``` 

#### Why use AWS Copilot?

Without Copilot, developers would need to configure several AWS resources manually.

Copilot simplifies the process by generating and managing infrastructure using CloudFormation.

It also provides a consistent workflow for deploying containerized applications across environments.

Remember:
- AWS Copilot is a CLI tool for containerized applications.
- Copilot environments represent isolated deployment environments.
- You can create DEV, TEST, and PROD environments.
- Services can be deployed to specific environments.
- Copilot uses CloudFormation to provision and manage infrastructure.

When to use it: When deploying containerized microservices to multiple isolated environments, particularly on Amazon ECS and AWS Fargate.


## 3.4 Infrastructure as Code (IaC)

### 3.4.1 Overview

Infrastructure as Code (IaC) is the practice of defining, provisioning, and managing infrastructure through code instead of manually creating resources using the AWS Management Console.

Instead of manually creating resources such as:
- AWS Lambda functions.
- Amazon API Gateway APIs.
- Amazon DynamoDB tables.
- Amazon S3 buckets.
- IAM roles and policies.
- Amazon SQS queues.
- Amazon SNS topics.

You describe the desired infrastructure in a template, and AWS automatically provisions the resources.

The two main technologies covered by this exam objective are:
1. AWS CloudFormation
2. AWS Serverless Application Model (AWS SAM)

#### Why use Infrastructure as Code?

Consider a Java Spring Boot application that uses:
- API Gateway.
- Lambda.
- DynamoDB.
- S3.
- IAM roles.

You could create every resource manually through the AWS Console. However, this approach introduces problems:
- Manual configuration errors.
- Difficulty reproducing environments.
- Inconsistent DEV, TEST, and PROD infrastructure.
- Difficult infrastructure version control.
- Time-consuming deployments.

With IaC, you define the infrastructure once and deploy it repeatedly.

<img width="950" height="522" alt="Screenshot from 2026-12-08 10-30-12" src="https://github.com/user-attachments/assets/8ea2048f-08eb-4968-8d7d-11085feeebd3" />


### 3.4.2 AWS CloudFormation

<img width="901" height="105" alt="Screenshot from 2026-12-08 10-44-24" src="https://github.com/user-attachments/assets/657a3a80-222c-4048-9a7e-b6d71445a520" />

AWS CloudFormation is an AWS service that allows you to model and provision AWS resources using templates.

CloudFormation supports templates written in:
- YAML.
- JSON.

You define the resources and their configuration. CloudFormation handles provisioning and managing the resources.

**How CloudFormation works**

The basic workflow is:
1. Create a CloudFormation template.
2. Upload or provide the template to AWS.
3. Create a CloudFormation stack.
4. CloudFormation provisions the defined resources.
5. Update the template when infrastructure changes.
6. CloudFormation applies the changes to the stack.

<img width="960" height="474" alt="Screenshot from 2026-12-08 10-47-19" src="https://github.com/user-attachments/assets/3e276d87-547a-4f3e-8a81-08bd56b37fab" />

**What is a CloudFormation stack?**

A stack is a collection of AWS resources managed together by CloudFormation.

For example, imagine an application that requires:
- One Lambda function.
- One IAM role.
- One DynamoDB table.
- One API Gateway API.

You define these resources in a CloudFormation template.

When you deploy the template, CloudFormation creates a stack containing those resources.

```text
CloudFormation Template
        |
        v
   Stack: my-application
        |
        |-- Lambda Function
        |
        |-- IAM Role
        |
        |-- DynamoDB Table
        |
        |-- API Gateway
``` 

You can manage the resources through the stack rather than creating each one manually.

Important: If you delete a stack, CloudFormation generally deletes the resources it manages, subject to deletion policies, retention settings, and resource-specific behavior.

#### CloudFormation deployment and stack management

CloudFormation can be used directly through the AWS Console, AWS CLI, SDKs, and CI/CD pipelines.

I. Creating a stack

Using the AWS CLI:

```bash
aws cloudformation create-stack \
    --stack-name my-application \
    --template-body file://template.yaml \
    --region us-east-1
``` 

This creates a CloudFormation stack based on the template.

II. Updating a stack

When you modify the template, you can update the stack:

```bash
aws cloudformation update-stack \
    --stack-name my-application \
    --template-body file://template.yaml
```

CloudFormation compares the desired template with the current stack configuration and applies the required changes.

III. Deleting a stack

```bash
aws cloudformation delete-stack \
    --stack-name my-application
```

CloudFormation attempts to delete the stack and its managed resources, subject to retention policies and resource-specific behavior.

IV. CloudFormation rollback

If a stack creation or update fails, CloudFormation can roll back the operation.

For example:

```text
Update stack
     |
     v
Create new resources
     |
     v
Resource creation fails
     |
     v
Rollback
     |
     v
Restore previous stack state
```

This helps maintain infrastructure consistency.

Important concepts:
- ROLLBACK_COMPLETE: Stack creation failed and rollback completed.
- UPDATE_ROLLBACK_COMPLETE: Stack update failed and rollback completed.
- UPDATE_COMPLETE: Stack update succeeded.

For certain failures, you may need to inspect events and resolve the underlying problem before retrying.

### 3.4.3 AWS Serverless Application Model (AWS SAM)

<img width="903" height="111" alt="Screenshot from 2026-12-08 10-55-35" src="https://github.com/user-attachments/assets/a79d739a-35f9-4d49-a63a-6bd4d42d48d2" />

AWS Serverless Application Model (SAM) is an open-source framework provided by AWS for building, testing, and deploying serverless applications.

SAM simplifies the development and deployment of serverless applications by providing:
- A simplified syntax for defining serverless resources.
- Local development and testing capabilities.
- Integration with AWS CloudFormation.
- Commands to package and deploy serverless applications.

SAM is particularly useful when working with:
- AWS Lambda.
- Amazon API Gateway.
- Amazon DynamoDB.
- Amazon S3.
- Amazon SQS.
- Amazon SNS.
- EventBridge.

#### CloudFormation vs. SAM

This distinction is very important.

AWS CloudFormation | AWS SAM
-- | --
General-purpose IaC service | Framework focused on serverless applications
Supports a broad range of AWS resources | Simplifies serverless resource definitions
Uses YAML or JSON | Uses YAML or JSON
Defines infrastructure directly | Adds simplified serverless resource types
Provisions resources using stacks | Uses CloudFormation to provision resources

Important: SAM is not a replacement for CloudFormation. SAM extends CloudFormation through a transform that converts SAM-specific syntax into CloudFormation resources.

#### The SAM template structure

A SAM template usually contains:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Description: My serverless application

Resources:
  # Serverless resources

Outputs:
  # Deployment outputs
``` 

The most important declaration is:

```yaml
Transform: AWS::Serverless-2016-10-31
``` 

It tells CloudFormation to process the template using the AWS SAM transform.

Without this transform, CloudFormation would not recognize SAM-specific resource types such as AWS::Serverless::Function.

#### AWS SAM CLI – Building, Testing, and Deploying

The AWS SAM CLI is a command-line tool that helps developers develop and deploy serverless applications.

It provides commands to:
- Initialize projects.
- Build applications.
- Validate templates.
- Test applications locally.
- Package deployment artifacts.
- Deploy CloudFormation stacks.

I. Installing and initializing a SAM project

Create a new project:

```bash
sam init
``` 

This command starts an interactive project initialization process.

You can choose a runtime, application template, and package type.

For example, you could create a Java application.

II. Validate the template

```bash
sam validate
```

Validates the SAM template structure and syntax.

For additional validation using AWS:

```bash
sam validate --lint
``` 

This uses cfn-lint to check the template against CloudFormation rules.

III. Build the application

```bash
sam build
``` 

<img width="945" height="509" alt="Screenshot from 2026-12-08 11-05-01" src="https://github.com/user-attachments/assets/73326c1a-a350-4279-8cac-1f1ce2ab6ece" />


### 3.4.4 Deploying the same infrastructure across multiple environments

One of the main reasons to use IaC is to deploy consistent infrastructure across DEV, TEST, and PROD.

You can reuse the same template and customize its configuration using CloudFormation Parameters.

#### Using Parameters

Consider this template:

```yaml

AWSTemplateFormatVersion: '2010-09-09'

Parameters:
  Environment:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - test
      - prod

Resources:
  ApplicationBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "my-app-${Environment}-${AWS::AccountId}-${AWS::Region}"

  ApplicationQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Sub "my-app-${Environment}-queue"

Outputs:
  EnvironmentName:
    Value: !Ref Environment

  BucketName:
    Value: !Ref ApplicationBucket
```

The same template can create different environments.

Deploy DEV:

```bash
aws cloudformation create-stack \
    --stack-name my-app-dev \
    --template-body file://template.yaml \
    --parameters ParameterKey=Environment,ParameterValue=dev
``` 

Deploy TEST:

```bash
aws cloudformation create-stack \
    --stack-name my-app-test \
    --template-body file://template.yaml \
    --parameters ParameterKey=Environment,ParameterValue=test
``` 

Deploy PROD:

```bash
aws cloudformation create-stack \
    --stack-name my-app-prod \
    --template-body file://template.yaml \
    --parameters ParameterKey=Environment,ParameterValue=prod
```

<img width="947" height="205" alt="Screenshot from 2026-12-08 11-14-31" src="https://github.com/user-attachments/assets/84473c8f-f1ee-42bf-80ad-2eda31142168" />

Each stack has its own resources and lifecycle.

Important: The resources are not automatically shared just because they originate from the same template. Each stack creates its own resources, unless you explicitly reference shared resources.

## 3.5 Manage environments across individual AWS services

### 3.5.1 Overview

This skill focuses on managing different application environments within individual AWS services, especially when the same application needs separate configurations for:
- Development (DEV): Development and debugging.
- Testing (TEST): Integration and automated testing.
- Production (PROD): Serving real users.

The key concept is that AWS services often provide their own mechanisms for separating environments.

For example, Amazon API Gateway supports stages, which allow you to deploy different versions of an API to different environments.

Other AWS services provide different mechanisms, such as:
- Lambda versions and aliases.
- S3 bucket separation.
- DynamoDB table separation.
- Systems Manager Parameter Store.
- AWS Secrets Manager.
- Amazon RDS databases.
- CloudWatch logging and monitoring.

The objective is to understand how to configure, deploy, and manage these environments without allowing development or testing changes to interfere with production.

#### Why separate environments?

Imagine you are developing a Java Spring Boot application with the following architecture:

<img width="945" height="340" alt="Screenshot from 2026-12-08 13-00-53" src="https://github.com/user-attachments/assets/25661cfd-a324-4551-9d0d-c7ee4c6fe37f" />

Without environment separation, a developer testing a new feature could accidentally:
- Modify production data.
- Break a production API.
- Change production configurations.
- Expose test endpoints to customers.
- Deploy an unfinished application version.

Separating environments allows you to test changes safely before production deployment.

### 3.5.2 Amazon API Gateway – Stages

<img width="882" height="105" alt="Screenshot from 2026-12-08 13-01-30" src="https://github.com/user-attachments/assets/5bb05f07-a852-4ccc-965f-357e4a57354e" />

This is the most important service for this exam objective.

Amazon API Gateway allows you to create, publish, monitor, and manage APIs.

A stage represents a named reference to a deployment of an API.

You can create multiple stages for the same API, such as:

```text
API: OrdersAPI

    |
    |-- Stage: dev
    |
    |-- Stage: test
    |
    |-- Stage: prod
```

Each stage can have its own:
- Deployment.
- Endpoint URL.
- Stage variables.
- Logging configuration.
- Throttling settings.
- Cache configuration.
- Monitoring settings.

### 3.5.3 API Gateway Stage Variables

Stage variables are key-value pairs that allow you to configure different values for each API Gateway stage.

They are particularly useful when different environments need to invoke different backend resources.

For example, you have a Lambda function called OrderProcessor.

You want:
- DEV to invoke the development Lambda function.
- TEST to invoke the testing Lambda function.
- PROD to invoke the production Lambda function.

Instead of creating completely different APIs, you can use stage variables.

#### Example: Different Lambda functions per environment

Configure the following stage variables:

Stage | Variable | Value
-- | -- | --
DEV | lambdaFunction | OrderProcessor-Dev
TEST | lambdaFunction | OrderProcessor-Test
PROD | lambdaFunction | OrderProcessor-Prod

In the API Gateway integration configuration, reference the variable:

```text
${stageVariables.lambdaFunction}
```

This allows the integration to resolve to a different Lambda function depending on the stage.

Conceptually:

<img width="952" height="268" alt="Screenshot from 2026-12-08 13-05-50" src="https://github.com/user-attachments/assets/36cebf8f-7821-46cd-9f46-1a5d778d4333" />

### 3.5.4 API Gateway Stage Configuration

Each API Gateway stage can have its own configuration.

This is important because DEV, TEST, and PROD do not necessarily require the same operational settings.

#### Logging and monitoring

API Gateway supports CloudWatch logging.

You can configure:
- Execution logging.
- Access logging.
- Log levels.
- Metrics.
- Tracing integrations.

For example:

Setting | DEV | TEST | PROD
-- | -- | -- | --
Execution logging | INFO | INFO | ERROR
Access logging | Enabled | Enabled | Enabled
Detailed metrics | Optional | Enabled | Enabled
Tracing | Optional | Enabled | Enabled

### 3.5.5 Managing environments across AWS Lambda

### 3.5.6 Managing environments across Amazon S3

### 3.5.7 Managing environments across Amazon DynamoDB

### 3.5.8 Managing environments across Amazon RDS

## 3.6 Amazon Q Developer to generate automated tests

### 3.6.1 Overview

Amazon Q Developer is an AI-powered assistant for software development. It can help developers create, understand, improve, and test application code.

For the AWS Certified Developer – Associate exam, focus on how Amazon Q Developer can help you:
- Generate unit tests for application code.
- Generate test cases for different scenarios.
- Identify edge cases and potential bugs.
- Explain existing code and suggest test coverage improvements.
- Accelerate test development inside an IDE.

Key concept: Amazon Q Developer assists developers in generating tests, but the developer remains responsible for reviewing, validating, and executing those tests.

### 3.6.2 What is Amazon Q Developer?

Amazon Q Developer is a generative AI assistant designed to support the software development lifecycle.

It integrates with development environments such as:
- Visual Studio Code.
- JetBrains IDEs, including IntelliJ IDEA.
- AWS Management Console.
- Command-line development workflows.

It can assist with tasks such as:

Capability | Description
-- | --
Code generation | Generate code from natural-language instructions.
Code explanation | Explain existing code and its behavior.
Code transformation | Refactor or modify existing code.
Test generation | Generate unit tests and test cases.
Debugging assistance | Help identify possible causes of errors.
Documentation | Generate explanations and documentation.

For this exam objective, the most important capability is test generation.

### 3.6.3 How Amazon Q Developer Generates Unit Tests

Amazon Q Developer can analyze source code in your IDE and generate unit tests based on the code's behavior.

The test-generation workflow can:
1. Analyze the selected source file or code.
2. Identify methods and possible test scenarios.
3. Generate unit tests.
4. Add the tests to the appropriate test file in the project.
5. Help identify and correct errors in generated tests.
6. Let the developer review and accept or reject the proposed changes.

The feature is available through supported IDE integrations, including Visual Studio Code and JetBrains IDEs.

**How to use it**

In the IDE:
1. Open your project.
2. Open the Amazon Q Developer chat panel.
3. Select the source code or file you want to test.
4. Invoke the test-generation feature.

The feature was originally documented and commonly demonstrated using the /test command. Current documentation refers to it as unit test generation or Generate tests. 

Example prompt:

```text
/test Generate unit tests for OrderService.java.
Cover successful operations, invalid input, null values,
boundary conditions, and exception scenarios.
```

You can also select a method or class and use the IDE's Amazon Q Generate tests action.

### 3.6.4 Example: Java and JUnit 5

Imagine a Spring Boot application with the following service:

**OrderService.java**

```java
public class OrderService {

    public double calculateTotal(double price, int quantity) {

        if (price < 0 || quantity < 0) {
            throw new IllegalArgumentException("Invalid values");
        }

        return price * quantity;
    }
}
```

You can ask Amazon Q Developer:

```text
Generate JUnit 5 unit tests for OrderService.

Include:
- A valid price and quantity.
- Zero quantity.
- Zero price.
- Negative price.
- Negative quantity.
- Boundary conditions.

Use descriptive test method names.
``` 

Amazon Q might generate tests similar to these:

**OrderServiceTest.java**

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class OrderServiceTest {

    private final OrderService service = new OrderService();

    @Test
    void shouldCalculateTotal() {
        double result = service.calculateTotal(10.0, 3);

        assertEquals(30.0, result);
    }

    @Test
    void shouldReturnZeroWhenQuantityIsZero() {
        double result = service.calculateTotal(10.0, 0);

        assertEquals(0.0, result);
    }

    @Test
    void shouldReturnZeroWhenPriceIsZero() {
        double result = service.calculateTotal(0.0, 3);

        assertEquals(0.0, result);
    }

    @Test
    void shouldThrowExceptionWhenPriceIsNegative() {
        assertThrows(
            IllegalArgumentException.class,
            () -> service.calculateTotal(-10.0, 2)
        );
    }

    @Test
    void shouldThrowExceptionWhenQuantityIsNegative() {
        assertThrows(
            IllegalArgumentException.class,
            () -> service.calculateTotal(10.0, -2)
        );
    }
}
```

The important point is that Amazon Q helps create the test code. You still need to review the generated assertions and execute the tests to verify that they correctly validate the intended behavior.

### 3.6.5 Amazon Q Developer in the Software Testing Lifecycle

Amazon Q Developer can support the testing process, but it does not replace the complete testing infrastructure.

<img width="931" height="508" alt="Screenshot from 2026-12-08 13-40-07" src="https://github.com/user-attachments/assets/b1ef0012-35c2-4ee0-911f-968496f95d76" />

# 4. Deploy the code using AWS Continuous Integration and Continuous Delivery (CI/CD) services

## 4.1 Lambda deployment package options

### 4.1.1 Overview

This topic focuses on the two fundamental ways to package and deploy your function code: .zip file archives and container images. You must understand the key differences, constraints, and configuration requirements for each.

### 4.1.2 What is a Lambda Deployment Package?

A Lambda deployment package contains the application code and everything required to execute the function.

It can include:
- Application source code.
- Runtime dependencies and libraries.
- Configuration files.
- Supporting resources.
- Native binaries, when compatible with the Lambda execution environment.

AWS Lambda supports two primary deployment package formats:
1. .zip file archive
2. Container image

<img width="1002" height="497" alt="Screenshot from 2026-12-08 14-54-47" src="https://github.com/user-attachments/assets/f6928c8a-2dbf-4318-a3c1-6f85a83773fb" />

### 4.1.3 Option 1 – ZIP Deployment Package

A ZIP deployment package is the traditional way to deploy Lambda functions.

You create a .zip archive containing your function code and its dependencies, then upload it to Lambda.

#### Package structure

For example, a Python function:

```text
my-lambda/
├── lambda_function.py
├── requirements.txt
└── requests/
    ├── __init__.py
    └── ...
```

For Java, the package usually contains a JAR file:

```text
my-lambda.zip
└── lib/
    ├── application.jar
    └── dependency.jar
```

Java applications can also use a shaded or uber JAR containing application dependencies.

Important: Lambda needs to find the handler and dependencies in the expected package structure.

#### Deployment size limits

These are important exam numbers:

Limit | Maximum size
-- | --
Direct upload through Lambda API/SDK | 50 MB zipped
Direct upload through Lambda console | 50 MB zipped
ZIP package contents | 250 MB unzipped
ZIP package + attached layers | 250 MB unzipped

If the ZIP file exceeds 50 MB, upload it to Amazon S3 and reference the S3 object when deploying.

For example:

```bash
# Upload package to S3
aws s3 cp function.zip s3://my-lambda-artifacts/

# Deploy package from S3
aws lambda update-function-code \
  --function-name my-function \
  --s3-bucket my-lambda-artifacts \
  --s3-key function.zip
```

The S3 bucket must be in the same AWS Region as the Lambda function.

#### Lambda Layers

A Lambda Layer is a ZIP archive containing additional code, libraries, or other dependencies that can be shared across multiple Lambda functions.

Instead of packaging the same dependencies inside every function, you can place them in a layer.

<img width="905" height="529" alt="Screenshot from 2026-12-08 14-59-04" src="https://github.com/user-attachments/assets/0c9adb3b-59d8-4797-ad82-8e45a7fefe81" />

Example:

Imagine you have three Lambda functions:
- customer-function
- order-function
- payment-function

All three use the same logging library.

Without Layers:

```text
customer-function.zip
├── customer.py
└── logging-library/

order-function.zip
├── order.py
└── logging-library/

payment-function.zip
├── payment.py
└── logging-library/
```

With Layers:

```text
Lambda Layer
└── logging-library/

customer-function.zip
└── customer.py

order-function.zip
└── order.py

payment-function.zip
└── payment.py
```

#### Each function references the shared layer.

Important Lambda Layer limitations:
- A function can use up to 5 layers.
- Layers are versioned.
- You can share layers across functions and accounts.
- The combined unzipped size of the function package and its layers cannot exceed 250 MB.
- Layers are supported by ZIP-based Lambda functions, not container-image functions.

### 4.1.4 Option 2 – Container Image Deployment Package

AWS Lambda also supports deploying functions as container images.

Instead of uploading a ZIP archive, you build a Docker-compatible container image containing:
- Application code.
- Runtime.
- Dependencies.
- Supporting libraries.
- Operating system components.

You then push the image to Amazon Elastic Container Registry (Amazon ECR), and Lambda uses that image to execute the function.

#### Deployment architecture

<img width="1246" height="662" alt="Screenshot from 2026-12-08 15-02-29" src="https://github.com/user-attachments/assets/dd617a32-1d45-4e54-ba17-7a95dc24a87d" />

The deployment workflow:
1. Write application code.
2. Create a Dockerfile.
3. Build the container image.
4. Push the image to Amazon ECR.
5. Create or update the Lambda function using the image URI.

Example:

```bash
# Build image
docker build -t my-lambda .

# Authenticate Docker with ECR
aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin \
123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag image
docker tag my-lambda:latest \
123456789012.dkr.ecr.us-east-1.amazonaws.com/my-lambda:latest

# Push image to ECR
docker push \
123456789012.dkr.ecr.us-east-1.amazonaws.com/my-lambda:latest
```

Then configure Lambda to use the image:

```bash
aws lambda create-function \
  --function-name my-lambda \
  --package-type Image \
  --code ImageUri=123456789012.dkr.ecr.us-east-1.amazonaws.com/my-lambda:latest \
  --role arn:aws:iam::123456789012:role/lambda-execution-role
```

#### Container image size limit

Deployment format | Maximum size
-- | --
ZIP package (unzipped) | 250 MB
Container image (uncompressed) | 10 GB

Container images support significantly larger deployment packages.

#### Container image requirements

Some important requirements:
- Images must be stored in Amazon ECR.
- Lambda supports Linux container images.
- Images must use a supported image manifest format.
- Lambda container images must target a single architecture (x86_64 or arm64).
- You must provide a compatible runtime interface client when using an OS-only or alternative base image.
- Lambda container images do not support Lambda Layers.

## 4.2 API Gateway stages and custom domains

### 4.2.1 Overview

This skill tests your understanding of how API Gateway manages API lifecycle states (stages) and how to expose those stages through user-friendly URLs (custom domains). 

### 4.2.2 What is an API Gateway Stage?

An API Gateway stage is a named reference to a particular deployment of an API.

Think of a stage as an environment where a specific version of your API is published and accessible.

For example, imagine you are developing an e-commerce application with an API Gateway in front of your Java Spring Boot microservices.

You might have three stages:

- dev – Development environment.
- test – Testing environment.
- prod – Production environment.

<img width="911" height="477" alt="Screenshot from 2026-12-09 08-24-19" src="https://github.com/user-attachments/assets/43911dae-6b00-4a91-abc1-a54e7811c6cc" />

Each stage can have its own:
- Deployment version.
- Stage variables.
- Logging configuration.
- Monitoring configuration.
- Throttling settings.
- Cache settings (REST APIs).
- Canary deployment configuration (REST APIs).

#### API Gateway deployment vs stage

These concepts are particularly important for the exam.

Deployment: A snapshot of your API configuration that is published and made available for invocation.

Stage: A named reference to a deployment.

Example:

```text
API Gateway
    |
    |-- Deployment v1
    |       |
    |       +-- Stage: dev
    |
    |-- Deployment v2
            |
            +-- Stage: test
            |
            +-- Stage: prod
```

Multiple stages can reference the same deployment.

For example:

```text
Deployment v2
    |
    |-- test
    |
    +-- prod
```

If you modify your API configuration, you generally need to create a new deployment for the changes to become available through a stage.

Important: Updating an API configuration does not automatically update the existing deployment snapshot.

For REST APIs, you must redeploy the API to the desired stage.

#### Default API URL

When you deploy an API, API Gateway generates a default invocation URL.

For a REST API:

```text
https://{api-id}.execute-api.{region}.amazonaws.com/{stage}
```

Example:

```text
https://abc123.execute-api.us-east-1.amazonaws.com/prod
```

### 4.2.3 Stage Configuration

Each stage can have different configurations, allowing you to manage application environments independently.

#### Stage settings

For REST APIs, important stage settings include:

Setting | Purpose
-- | --
Logging | Send execution logs to CloudWatch Logs
Metrics | Publish API metrics to CloudWatch
Throttling | Control request rates
Caching | Cache backend responses
Stage variables | Define environment-specific values
Canary settings | Gradually test a new deployment

For example:

```text
API Gateway
    |
    |-- dev
    |    |-- Logging: Enabled
    |    |-- Throttling: 100 req/sec
    |    |-- Cache: Disabled
    |
    |-- prod
         |-- Logging: Enabled
         |-- Throttling: 1000 req/sec
         |-- Cache: Enabled
```

These are illustrative values, not AWS default limits.

Exam scenario: Your development API needs detailed logging, while production requires caching and different throttling settings. Configure different settings for each stage instead of creating separate APIs.

#### Stage variables

Stage variables are key-value pairs associated with a stage.

They work similarly to environment variables and allow the same API configuration to use different backend resources depending on the stage.

Example:

```text
Stage: dev

lambdaFunction = orders-dev
```

```text
Stage: prod

lambdaFunction = orders-prod
```

You can reference a stage variable in a Lambda integration:

```text
${stageVariables.lambdaFunction}
```

Conceptually:

<img width="911" height="477" alt="Screenshot from 2026-12-09 08-31-50" src="https://github.com/user-attachments/assets/83f65b71-9bc1-4dac-915d-a65e20fa65cd" />


### 4.2.4 Custom Domain Names

A custom domain name allows you to replace the default API Gateway URL with a domain that is easier to remember and more professional.

Instead of exposing:

```text
https://abc123.execute-api.us-east-1.amazonaws.com/prod
```

You can expose:

```text
https://api.mystore.com
```

This is especially useful for production applications.

<img width="929" height="452" alt="Screenshot from 2026-12-09 08-34-01" src="https://github.com/user-attachments/assets/04501e50-6529-47ad-b92b-f705f310319b" />

#### How custom domains work

To configure a custom domain, you generally need:
1. A registered domain name.
2. An SSL/TLS certificate.
3. An API Gateway custom domain configuration.
4. An API mapping connecting the domain to an API stage.
5. A DNS record directing traffic to the API Gateway domain.

Let's examine each component.

#### AWS Certificate Manager (ACM)

API Gateway uses SSL/TLS certificates to secure communication through HTTPS.

You can use AWS Certificate Manager (ACM) to request or import a certificate.

Example:

```text
api.mystore.com
```

The certificate enables clients to establish secure HTTPS connections.

<img width="801" height="483" alt="Screenshot from 2026-12-09 08-36-07" src="https://github.com/user-attachments/assets/66b19def-abb3-400d-a371-5c6b975b0c38" />

Important:
- The certificate must cover the custom domain name.
- For Regional API Gateway custom domains, the certificate must be in the same AWS Region as the API Gateway domain.
- For Edge-Optimized REST API custom domains, the ACM certificate must be in us-east-1 (N. Virginia).

Exam trap: An Edge-Optimized API can be deployed in another Region, but its ACM certificate must be created in us-east-1.

### 4.2.5 API Mappings (Base Path Mappings)

Creating a custom domain is not enough. You must connect the custom domain to an API and a stage.

This is done through API mappings.

An API mapping associates:
- A custom domain name.
- An API.
- A stage.
- Optionally, a path (mapping key).

#### Example

Imagine your company has two APIs:
- Orders API.
- Customers API.

You want to expose both through one custom domain.

<img width="1487" height="875" alt="Screenshot from 2026-12-09 08-37-55" src="https://github.com/user-attachments/assets/db4bbc9a-a629-47e4-a734-95bf342736aa" />

You can configure:

Custom domain | Mapping path | API | Stage
-- | -- | -- | --
api.mystore.com | orders | Orders API | prod
api.mystore.com | customers | Customers API | prod

The resulting URLs:

```text
https://api.mystore.com/orders
https://api.mystore.com/customers
```
API Gateway routes requests to the corresponding API and stage.

#### API versioning with mappings

You can also use mappings to expose different API versions.

Example:

Mapping path | API stage
-- | --
v1 | Orders API – v1
v2 | Orders API – v2

Result:

```text
https://api.mystore.com/v1/orders
https://api.mystore.com/v2/orders
```

### 4.2.6 DNS Configuration with Amazon Route 53

After creating your custom domain and API mapping, you need to configure DNS so clients can resolve your domain to API Gateway.

Amazon Route 53 is AWS's DNS service.

For example:

```text
api.mystore.com
       |
       v
Amazon Route 53
       |
       v
API Gateway custom domain
       |
       v
API mapping
       |
       v
Orders API - prod
```

#### DNS records

For a custom domain, you generally configure:
- An Alias record in Route 53 pointing to the API Gateway custom domain target.
- Alternatively, a CNAME record where appropriate.

An Alias record is an AWS-specific DNS feature that can point a domain or subdomain to supported AWS resources.

Important distinction:

Service | Responsibility
-- | --
ACM | SSL/TLS certificates
API Gateway | Custom domains and API mappings
Route 53 | DNS resolution
CloudFront | Global edge distribution for Edge-Optimized endpoints

You can use an external DNS provider instead of Route 53, provided it supports the required DNS configuration.

## 4.3 Update existing IaC templates

### 4.3.1 Overview

this topic focus is on understanding template structure, the relationship between SAM and CloudFormation, and the deployment mechanics that validate your updates (change sets, capabilities, rollback behavior).

### 4.3.2 What is Infrastructure as Code (IaC)?

### 4.3.3 AWS CloudFormation

### 4.3.4 AWS Serverless Application Model (AWS SAM)

### 4.3.5 Parameters and Conditions for Multiple Environments

## 4.4 Manage application environments using AWS services

### 4.4.1 Overview

### 4.4.2 Application Environment Management

### 4.4.3 AWS Systems Manager Parameter Store

### 4.4.4 AWS Secrets Manager

### 4.4.5 AWS AppConfig

### 4.4.6 AWS CodeDeploy – Managing Deployment Environments

### 4.4.7 AWS Elastic Beanstalk Environments

## 4.5 Deployment strategies

## 4.6 Commit code to a repository to invoke build, test, and deploy actions

## 4.7 Orchestrated workflows to deploy code to different environments

## 4.8 Application rollbacks using existing deployment strategies

## 4.9 Labels and branches for version and release management

## 4.10 Existing runtime configurations to create dynamic deployments

## 4.11 Configure deployment strategies for application releases

