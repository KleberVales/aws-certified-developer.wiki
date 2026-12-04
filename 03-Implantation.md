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

# 3. Automate deployment tests

## 3.1 Application testing events
## 3.2 Deploy API resources across multiple environments
## 3.3 Create application environments that use approved versions for integration testing
## 3.4 Infrastructure as Code (IaC)
## 3.5 Manage environments across individual AWS services
## 3.6 Amazon Q Developer to generate automated tests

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


## 1.2 Organize files and a directory structure for application deployment

## 1.3 Code repositories in deployment environments

## 1.4 Application requirements for resources

## 1.5 Application configurations for specific environments

