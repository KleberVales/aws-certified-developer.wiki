# 1. Assist in root cause analysis

## 1.1 Debug code to identify defects
## 1.2 Application metrics, logs, and traces
## 1.3 Query logs to find relevant data
## 1.4 Implement custom metrics
## 1.5 Review application health using dashboards and insights
## 1.6 Troubleshoot deployment failures using service output logs
## 1.7 Debug service integration issues in applications

- **Amazon CloudWatch:**	Logs, metrics, dashboards, alarms, and Logs Insights.
- **AWS X-Ray:**	Distributed tracing, service maps, latency, and errors.
- **AWS CloudTrail:**	API activity, user actions, and AWS resource changes.
- **AWS Lambda:**	Debugging function errors, execution logs, and timeouts.
- **Amazon ECS:**	Container logs, task failures, and service health.
- **Amazon API Gateway:**	API execution logs, access logs, and integration errors.
- **AWS CodeDeploy:**	Deployment failure logs and troubleshooting.
- **AWS CloudFormation:**	Stack events and resource creation failures.
- **Amazon EventBridge:**	Event delivery and rule troubleshooting.

# 2. Instrument code for observability

## 2.1 Differences between logging, monitoring, and observability
## 2.2 Logging strategy
## 2.3 Code that emits custom metrics
## 2.4 Annotations for tracking services
## 2.5 Notification alerts for specific actions
## 2.6 Tracking using AWS tools and services
## 2.7 Structured logging for application events and user actions
## 2.8 Readiness probes and application health checks

- **Amazon CloudWatch:**	Logs, custom metrics, dashboards, alarms, and monitoring.
- **AWS X-Ray:**	Distributed tracing and service instrumentation.
- **AWS Distro for OpenTelemetry (ADOT):**	Collect traces, metrics, and logs using OpenTelemetry.
- **Amazon CloudWatch Application Signals**	Application performance monitoring and service health.
- **Amazon SNS**	Send notifications when CloudWatch alarms trigger.
- **AWS Health Checks**	Application readiness and liveness concepts, particularly with ECS and EKS.
- **Amazon ECS / EKS**	Container health checks and readiness probes.

# 3. Optimize applications using AWS services and resources

## 3.1 Define concurrency
## 3.2 Define application performance
## 3.3 Determine the minimum memory and computing power of an application
## 3.4 Use subscription filtering policies to optimize the messaging system
## 3.5 Cache content based on request headers
## 3.6 Application-level caching to improve performance
## 3.7 Optimize application resource usage
## 3.8 Analyze application performance issues
## 3.9 Use application logs to identify performance bottlenecks


### Access

- AWS Command Line Interface (AWS CLI)
- AWS Systems Manager

### security, identity, and compliance:

- Amazon Cognito
- AWS Identity and Access Management (IAM)
- AWS Key Management Service (AWS KMS)
- AWS Secrets Manager
- AWS Security Token Service (AWS STS)
- AWS WAF

### Computing

- AWS EC2
- AWS Fargate
- AWS ECS
- AWS Elastic Beanstalk
- AWS App Runner
- AWS Lambda
- Amazon Elastic Container Registry (Amazon ECR)
- Amazon Elastic Container Service (Amazon ECS)
- Amazon Elastic Kubernetes Service (Amazon EKS)

### Database

- Amazon Aurora
- Amazon DynamoDB
- Amazon ElastiCache
- Amazon RDS

### storage

- Amazon Elastic Block Store (Amazon EBS)
- Amazon Elastic File System (Amazon EFS)
- Amazon S3
- Amazon Athena

### Ifrastructure as a code

- AWS SAM
- AWS CloudFormation

### Event driven

- Amazon SQS
- Amazon SNS
- Amazon EventBridge
- Amazon Kinesis

### Monitore

- Amazon CloudWatch
- AWS X-Ray
- Amazon OpenSearch Service

### CI/CD

- AWS CodeCommit
- AWS CodePipeline
- AWS CodeDeploy
- AWS CodeBuild

### Configuration

- AWS AppConfig
- AWS Secrets

### Networks and content delivery

- AWS APIs and SDKs
- Amazon API Gateway
- Amazon CloudFront
- Elastic Load Balancing
- Amazon Route 53
- Amazon VPC

