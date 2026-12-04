# 1. Implement authentication and/or authorization for AWS applications and services

## 1.1 Use an identity provider to implement federated access
## 1.2 Protect applications using bearer tokens
## 1.3 Configure programmatic access to AWS
## 1.4 Make authenticated calls to AWS services
## 1.5 Assume an IAM profile
## 1.6 Define permissions for IAM principal entities
## 1.7 Implement application-level authorization for granular access control
## 1.8 Managing authentication between services in microservices architectures

# 2. Implement encryption using AWS services

## 2.1 Defining encryption at rest and in transit
## 2.2 Certificate management
## 2.3 Differences between client-side encryption and server-side encryption
## 2.4 Encryption keys for encrypting or decrypting data
## 2.5 SSH certificates and keys for development purposes
## 2.6 Encryption across account boundaries
## 2.7 Enable and Disable Key Rotation

# 3. Manage sensitive data in application code

## 3.1 Data classification
## 3.2 Encrypting environment variables containing sensitive data
## 3.3 Secret management services to protect sensitive data
## 3.4 Clean sensitive data
## 3.5 Application-level data cleansing and masking
## 3.6 Data access patterns for multi-tenant applications

---

.\
.\
.\
.\
.

---

# 1. Implement authentication and/or authorization for AWS applications and services

## 1.1 Use an identity provider to implement federated access

### 1.1.1 What is Federated Access?

**Federated access (acesso federado)** is a mechanism that allows users to authenticate through an external Identity Provider (IdP) and access AWS resources without having to create and manage a separate IAM user for each person.

In other words, AWS trusts another identity system to authenticate users.

For example:

Imagine a company that already uses Microsoft Entra ID (formerly Azure Active Directory) to manage employee accounts.

Instead of creating an IAM user for every employee, AWS can trust Microsoft Entra ID to authenticate them.

The process works like this:

1. The employee logs in using their corporate credentials.
2. The Identity Provider authenticates the employee.
3. The Identity Provider provides an identity assertion or token.
4. AWS validates the identity through the configured federation mechanism.
5. AWS grants temporary credentials associated with an IAM role.
6. The employee accesses only the AWS resources permitted by that role.

<img width="966" height="544" alt="Screenshot from 2026-11-29 17-59-11" src="https://github.com/user-attachments/assets/3731653c-dc51-408c-bc13-19b365abd53d" />

**The main idea:** Authentication is delegated to an Identity Provider, while AWS IAM controls what the authenticated identity can access.

#### Authentication vs. Authorization

These two concepts are fundamental to understanding federated access.

| Concept        | Meaning              | Example                                         |
| -------------- | -------------------- | ----------------------------------------------- |
| Authentication | Who are you?         | Verify employee identity using corporate login. |
| Authorization  | What can you access? | Allow access to S3 but deny access to EC2.      |

An IdP primarily handles authentication. AWS IAM policies and roles determine permissions in AWS.

### 1.1.2 Identity Provider (IdP)

An **Identity Provider (IdP)** is a system responsible for managing identities and authenticating users.

It verifies credentials and provides proof of identity to another system.

Examples of Identity Providers:

<img width="982" height="422" alt="Screenshot from 2026-11-29 18-00-50" src="https://github.com/user-attachments/assets/0bc92049-8eea-496f-8498-5e8c43282ce7" />

#### Important federation protocols

AWS uses two important protocols to establish trust with external identity providers.

| Protocol | Full name                          | Main purpose                                    |
| -------- | ---------------------------------- | ----------------------------------------------- |
| SAML 2.0 | Security Assertion Markup Language | Enterprise authentication and SSO.              |
| OIDC     | OpenID Connect                     | Authentication for web and mobile applications. |

**SAML 2.0**

- Commonly used in corporate environments.
- Allows employees to authenticate using an existing corporate identity.
- Exchanges authentication information through SAML assertions, usually XML documents.
- Often used with Microsoft Entra ID and other enterprise identity systems.

**OIDC (OpenID Connect)**

- Built on top of OAuth 2.0.
- Uses JSON Web Tokens (JWTs) for identity information.
- Commonly used in modern applications, mobile apps and web applications.
- Supports authentication through providers such as Google and other OIDC-compatible systems.

**Important distinction**

- OAuth 2.0: primarily an authorization framework (delegated access).
- OIDC: an authentication layer built on OAuth 2.0.
- SAML 2.0: an XML-based standard for exchanging authentication and authorization-related information.

For the AWS exam, remember that both SAML and OIDC can be used for federated access.

### 1.1.3 AWS services used for federated access

There are three important AWS solutions to understand.

#### IAM Identity Center

<img width="589" height="97" alt="Screenshot from 2026-11-29 18-03-14" src="https://github.com/user-attachments/assets/f7c7240b-2437-46be-a997-80c50037b956" />

IAM Identity Center provides centralized access management for employees and other workforce users.

It is especially useful when an organization manages multiple AWS accounts.

Example:

A company has three AWS accounts:

- Development
- Testing
- Production

Instead of creating separate IAM users in each account, the company uses IAM Identity Center.

Employees authenticate using their corporate IdP and receive access according to their assigned permissions.

**Main characteristics:**

- Centralized user access.
- Single Sign-On (SSO).
- Integration with external SAML identity providers.
- Access management across multiple AWS accounts.
- Permission sets to define access levels.

Example:

| Employee  | AWS account | Permission    |
| --------- | ----------- | ------------- |
| Developer | Development | Administrator |
| Developer | Production  | ReadOnly      |
| Tester    | Testing     | PowerUser     |

**When to use it:** When you need to manage human access across multiple AWS accounts.

#### Amazon Cognito

<img width="589" height="97" alt="Screenshot from 2026-11-29 18-04-11" src="https://github.com/user-attachments/assets/2ae8097a-3804-461e-afed-7b73d0087e07" />

Amazon Cognito is designed to manage authentication for users of web and mobile applications.

For example, imagine you are developing an e-commerce application.

Users need to:

- Register accounts.
- Log in with email and password.
- Authenticate using Google.
- Recover passwords.
- Access protected application resources.

Amazon Cognito provides these authentication capabilities.

Cognito has two important components:

**A. User Pools**

Authentication

A User Pool is a user directory that handles registration, login and authentication.

It can authenticate users using:

- Username and password.
- Email or SMS OTP.
- Passkeys.
- Google, Apple and other external identity providers.
- SAML and OIDC providers.

It issues JWT tokens after successful authentication.

**B. Identity Pools**

AWS credentials and authorization

Identity Pools provide temporary AWS credentials to authenticated users (and optionally guest users).

These credentials are associated with IAM roles, which define the AWS resources the user can access.

Examples:

- Upload files to Amazon S3.
- Access specific DynamoDB resources.
- Call API Gateway endpoints using IAM authentication.

### 1.1.4 AWS IAM federation with external identity providers**

You can also configure federation directly between AWS IAM and an external IdP.

For this, AWS supports:

- SAML 2.0 federation.
- OIDC federation.

The process involves creating an IAM Identity Provider and an IAM Role.

An IAM Role contains two important policies:

| Policy             | Purpose                           |
| ------------------ | --------------------------------- |
| Trust policy       | Defines who can assume the role.  |
| Permissions policy | Defines what the role can access. |

Example:

A company wants developers authenticated through an OIDC provider to access an S3 bucket.

The configuration involves:

1. Registering the OIDC provider in IAM.
2. Creating an IAM role.
3. Configuring its trust policy to trust that provider.
4. Attaching an S3 permissions policy.
5. Allowing the authenticated identity to assume the role.

The role provides temporary credentials instead of requiring permanent AWS access keys.

#### AWS Security Token Service (STS)

<img width="589" height="97" alt="Screenshot from 2026-11-29 18-12-54" src="https://github.com/user-attachments/assets/9ade683d-02ae-4f67-b4a5-c31c9346b4c0" />

**AWS Security Token Service (STS)**

STS is responsible for issuing temporary security credentials.

These credentials typically contain:

- Access key ID.
- Secret access key.
- Session token.
- Expiration time.

Two important STS operations for federation:

| Operation                   | Used with                      |
| --------------------------- | ------------------------------ |
| `AssumeRoleWithSAML`        | SAML 2.0                       |
| `AssumeRoleWithWebIdentity` | OIDC / web identity federation |

Both allow an external identity to obtain temporary AWS credentials by assuming an IAM role.

**Exam tip:** If the question mentions an external OIDC provider and temporary AWS credentials, remember `AssumeRoleWithWebIdentity`.

If it mentions SAML federation, remember `AssumeRoleWithSAML`.

## 1.2 Protect applications using bearer tokens

### 1.2.1 What is a Bearer Token?

A **Bearer Token** is a security credential that grants access to a protected resource to whoever possesses the token.

The word *bearer* means the person or system carrying the token.

In simple terms:

**Whoever possesses a valid bearer token can use it to access the resources authorized by that token.**

For example, imagine a customer logging into an e-commerce application.

1. The customer submits their username and password.
2. Amazon Cognito authenticates the customer.
3. Cognito generates tokens.
4. The application receives an access token.
5. The frontend sends the token with subsequent API requests.
6. The backend validates the token before allowing access.

A typical HTTP request looks like this:

```
GET /api/customers HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

The important part is:

```
Authorization: Bearer <access_token>
```

The `Authorization` header communicates the authentication credential to the API.

#### Why use Bearer Tokens?

Bearer tokens are commonly used because they:

- Avoid sending usernames and passwords with every request.
- Support stateless authentication.
- Work across distributed applications and microservices.
- Allow applications to validate access tokens without contacting the identity provider on every request.
- Can carry claims and scopes used for authorization.

**Important:** A bearer token is sensitive. Anyone who obtains a valid token may be able to use it until it expires or is otherwise invalidated.

### 1.2.2 OAuth 2.0 and Bearer Tokens

To understand bearer tokens, you need to understand OAuth 2.0.

**OAuth 2.0 is an authorization framework that allows an application to obtain limited access to protected resources.**

For example:

Imagine an application that needs permission to access a user's Google Calendar.

Instead of asking for the user's Google password, the application redirects the user to Google.

The user grants permission, and Google issues an access token.

The application then uses that token to access the authorized resources.

<img width="949" height="542" alt="Screenshot from 2026-11-30 07-27-47" src="https://github.com/user-attachments/assets/db7f7c9b-6d3a-454a-a6b3-553302fa39ad" />

#### **Main OAuth 2.0 components**

| Component            | Responsibility                                    |
| -------------------- | ------------------------------------------------- |
| Resource Owner       | The user who owns the protected resources.        |
| Client               | The application requesting access.                |
| Authorization Server | Authenticates users and issues tokens.            |
| Resource Server      | Hosts protected APIs and validates access tokens. |

Example using Amazon Cognito:

| OAuth component      | AWS example                    |
| -------------------- | ------------------------------ |
| Resource Owner       | Customer                       |
| Client               | Web or mobile application      |
| Authorization Server | Amazon Cognito User Pool       |
| Resource Server      | API Gateway or Spring Boot API |

#### **OAuth 2.0 vs. OpenID Connect**

These concepts are related but have different purposes.

| OAuth 2.0                        | OpenID Connect            |
| -------------------------------- | ------------------------- |
| Authorization framework          | Authentication protocol   |
| Grants access to resources       | Establishes user identity |
| Issues access tokens             | Adds ID tokens            |
| Uses scopes for delegated access | Uses identity claims      |

For AWS applications, Amazon Cognito supports both OAuth 2.0 and OpenID Connect.

**Exam tip:** OAuth 2.0 is primarily about authorization, while OIDC adds an authentication layer.

### 1.2.3 Types of tokens in Amazon Cognito

When a user successfully authenticates with a Cognito User Pool, Cognito can issue three types of tokens.

<img width="949" height="718" alt="Screenshot from 2026-11-30 07-32-20" src="https://github.com/user-attachments/assets/973f14e9-d6a0-4b73-afbc-2403a5fd70b5" />

#### **Comparison**

| Token         | Purpose       | Sent to protected API? |
| ------------- | ------------- | ---------------------- |
| Access Token  | Authorization | Yes                    |
| ID Token      | User identity | Usually no             |
| Refresh Token | Renew tokens  | No                     |

**Important exam distinction:**

Use an access token to authorize API operations. Do not confuse the ID token with the access token.

Cognito access tokens can contain OAuth scopes and user group information.

### 1.2.4 Understanding JWT (JSON Web Token)

Amazon Cognito commonly uses JWTs to represent authenticated sessions.

A JWT is a compact token format containing three parts:

- Header
- Payload
- Signature

The three parts are separated by dots (`.`).

<img width="949" height="393" alt="Screenshot from 2026-11-30 07-35-34" src="https://github.com/user-attachments/assets/f07112ff-33bc-4c73-9feb-a338a9202584" />

#### Header

The header contains metadata about the token.

Example:

```
{
  "alg": "RS256",
  "kid": "abc123",
  "typ": "JWT"
}
```

- `alg`: Algorithm used to sign the token.
- `kid`: Identifier of the public key used to verify the signature.
- `typ`: Token type.

#### Payload

The payload contains claims (information about the token and its subject).

Example:

```
{
  "sub": "12345678-1234-1234",
  "iss": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_example",
  "token_use": "access",
  "client_id": "exampleclient123",
  "scope": "openid profile",
  "exp": 1893456000
}
```

Important claims:

| Claim            | Meaning                                                   |
| ---------------- | --------------------------------------------------------- |
| `sub`            | Unique subject identifier                                 |
| `iss`            | Token issuer                                              |
| `exp`            | Expiration timestamp                                      |
| `iat`            | Token issued-at timestamp                                 |
| `nbf`            | Token must not be accepted before this time, when present |
| `aud`            | Intended audience, when present                           |
| `client_id`      | Cognito application client identifier                     |
| `scope`          | Granted OAuth scopes                                      |
| `token_use`      | Indicates whether the token is an access or ID token      |
| `cognito:groups` | Cognito user groups, when configured                      |

**Important:** JWT payloads are Base64URL-encoded, not encrypted by default. Anyone possessing the token can decode and read its claims.

Never put passwords, secrets or sensitive information in JWT claims.

#### Signature

The signature protects the token against unauthorized modification.

For example, if someone changes the payload to claim administrator privileges, the original signature will no longer be valid.

Cognito signs its JWTs using asymmetric cryptography.

The API can verify the signature using the public key published by the Cognito User Pool through its JWKS endpoint.

This means the API does not need the private signing key.

<img width="945" height="532" alt="Screenshot from 2026-11-30 07-37-38" src="https://github.com/user-attachments/assets/2d26d082-23fd-415a-8118-9ea28f13613c" />

### 1.2.5 API Gateway and JWT Authorizers

AWS API Gateway can validate JWTs automatically, reducing the amount of authentication code you need to write.

There are two relevant configurations:

#### A. Cognito User Pool Authorizer — REST API

You can configure an API Gateway REST API to use a Cognito User Pool authorizer.

The process:

1. Create a Cognito User Pool.
2. Configure the API Gateway authorizer.
3. Associate the authorizer with protected API methods.
4. Configure OAuth scopes when needed.
5. Deploy the API.

When a client calls the API, API Gateway validates the supplied Cognito token.

If the token is missing or invalid, the request is rejected.

#### B. JWT Authorizer — HTTP API

API Gateway HTTP APIs support JWT authorizers.

You configure:

- Issuer URL.
- Audience.
- Identity source.
- Required authorization scopes.

Example:

```
Issuer:
https://cognito-idp.us-east-1.amazonaws.com/us-east-1_example

Audience:
exampleclient123

Identity source:
$request.header.Authorization
```

The client sends:

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

API Gateway validates the JWT and checks the required scopes.

**REST API vs. HTTP API**

| Feature                      | REST API                | HTTP API              |
| ---------------------------- | ----------------------- | --------------------- |
| Cognito User Pool authorizer | Yes                     | Use JWT authorizer    |
| JWT authorizer               | Different configuration | Native JWT authorizer |
| Lambda authorizer            | Yes                     | Yes                   |
| OAuth scopes                 | Supported               | Supported             |

For the exam, remember that HTTP APIs support native JWT authorizers, while REST APIs support Cognito User Pool authorizers.

## 1.3 Configure programmatic access to AWS

### 1.3.1 What is Programmatic Access?

**Programmatic access** allows applications, scripts, command-line tools, and automated services to interact with AWS resources through APIs, without requiring a human to manually log in through the AWS Management Console.

For example, imagine you have a Java Spring Boot application that needs to upload files to Amazon S3.

Instead of opening the AWS Console and uploading files manually, your application can use the AWS SDK for Java to communicate directly with S3.

Other examples include:

- A Python script that creates EC2 instances.
- A Java application that reads and writes DynamoDB records.
- A CI/CD pipeline that deploys applications to AWS.
- An AWS CLI command that retrieves information about an S3 bucket.
- A Lambda function that accesses an SQS queue.

The fundamental idea:

**Programmatic access requires an application or user to obtain AWS credentials and use them to authenticate requests to AWS services.**

<img width="954" height="501" alt="Screenshot from 2026-11-30 07-50-56" src="https://github.com/user-attachments/assets/7fd4992e-f9d2-4e65-b430-b561ac7e7010" />

### 1.3.2 Authentication for Programmatic Access

To interact with AWS programmatically, you need credentials that establish your identity.

There are two major categories of AWS credentials.

#### Long-term credentials

Long-term credentials are credentials that remain valid until they are rotated, deactivated, or deleted.

The most common example is an IAM user's access key.

An access key consists of:

| Component         | Purpose                                  |
| ----------------- | ---------------------------------------- |
| Access Key ID     | Identifies the access key.               |
| Secret Access Key | Used to cryptographically sign requests. |

Example:

```
AWS_ACCESS_KEY_ID=AKIAEXAMPLE123456789
AWS_SECRET_ACCESS_KEY=exampleSecretAccessKey
```

These credentials can be used by:

- AWS CLI.
- AWS SDKs.
- Applications.
- Automation scripts.

**Important:** An access key is not a username and password for the AWS Console. It is a credential pair used for programmatic authentication.

Long-term access keys should be avoided whenever temporary credentials are available.

#### Temporary credentials

Temporary credentials are issued for a limited period and automatically expire.

They generally consist of three components:

| Component         | Purpose                                    |
| ----------------- | ------------------------------------------ |
| Access Key ID     | Identifies the temporary credential.       |
| Secret Access Key | Used to sign requests.                     |
| Session Token     | Identifies the temporary security session. |

Example:

```
AWS_ACCESS_KEY_ID=ASIAEXAMPLE123456789
AWS_SECRET_ACCESS_KEY=temporarySecretKey
AWS_SESSION_TOKEN=temporarySessionToken
```

Temporary credentials are commonly obtained through AWS Security Token Service (STS).

Examples of use:

- Assuming an IAM role.
- Federated access.
- Cross-account access.
- Applications running on EC2.
- Lambda execution roles.

**Long-term vs. temporary credentials**

| Feature             | Long-term               | Temporary             |
| ------------------- | ----------------------- | --------------------- |
| Expiration          | No automatic expiration | Automatic expiration  |
| Rotation            | Must be managed         | Automatically expires |
| Session token       | No                      | Yes                   |
| Typical source      | IAM user access key     | AWS STS               |
| Security preference | Avoid when possible     | Prefer                |

**Exam tip:** If a question asks for the most secure way to provide AWS access to an application running on an AWS service, think about IAM roles and temporary credentials rather than hardcoded IAM user access keys.

### 1.3.3 AWS CLI — Configuring Programmatic Access

The **AWS Command Line Interface (AWS CLI)** is a tool that allows you to interact with AWS services through terminal commands.

It is commonly used for:

- Managing AWS resources.
- Automating infrastructure operations.
- Testing AWS permissions.
- Configuring credentials.
- Executing deployment scripts.

#### Configure credentials using AWS CLI

The traditional configuration command is:

```
aws configure
```

It prompts for four values:

```
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example:

```
AWS Access Key ID: AKIAEXAMPLE123456789
AWS Secret Access Key: exampleSecretAccessKey
Default region name: us-east-1
Default output format: json
```

This creates or updates two configuration files:

**AWS configuration directory**

```
~/.aws/
├── credentials
└── config
```

**credentials**

Stores credentials:

```
[default]
aws_access_key_id = AKIAEXAMPLE
aws_secret_access_key = exampleSecret
```

**config**

Stores general configuration:

```
[default]
region = us-east-1
output = json
```

Important differences:

- `credentials`: authentication credentials.
- `config`: general configuration, such as region, output format and role settings.

These files can be shared by AWS CLI and AWS SDKs.

#### Configure multiple profiles

You can configure multiple AWS accounts or identities using named profiles.

For example:

```
# ~/.aws/credentials

[default]
aws_access_key_id = DEFAULT_ACCESS_KEY
aws_secret_access_key = DEFAULT_SECRET_KEY

[development]
aws_access_key_id = DEV_ACCESS_KEY
aws_secret_access_key = DEV_SECRET_KEY

[production]
aws_access_key_id = PROD_ACCESS_KEY
aws_secret_access_key = PROD_SECRET_KEY
```

The configuration file:

```
# ~/.aws/config

[default]
region = us-east-1

[profile development]
region = us-east-1

[profile production]
region = sa-east-1
```

To use a specific profile:

```
aws s3 ls --profile development
```

Or:

```
aws s3 ls --profile production
```

You can also define the profile through an environment variable:

```
export AWS_PROFILE=development
```

Now AWS CLI and supported SDK configuration will use that profile when applicable.

#### Verify your credentials

Use:

```
aws sts get-caller-identity
```

Example response:

```
{
  "UserId": "AIDAXXXXXXXXXXXXXXXX",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/developer"
}
```

This command identifies the AWS principal associated with the current credentials.

It is especially useful when troubleshooting authentication problems.

**Exam tip:** `aws sts get-caller-identity` helps identify which AWS identity is being used. It does not require an explicit permission grant for this operation.

#### **IAM Identity Center — Recommended for human developers**

Instead of manually creating IAM access keys, developers can authenticate through AWS IAM Identity Center.

For example:

```
aws configure sso
```

You configure:

- SSO session.
- Start URL or issuer information.
- AWS Region.
- AWS account.
- Permission set.
- CLI profile name.

Then authenticate:

```
aws sso login --profile development
```

And execute commands:

```
aws s3 ls --profile development
```

The CLI obtains temporary credentials through the configured SSO session.

Recommended

For human developers accessing AWS accounts, prefer IAM Identity Center and temporary credentials over permanent IAM user access keys.

### 1.3.4 Environment Variables

Applications can obtain AWS credentials from environment variables.

This is a common approach for local development, containers and automated environments.

The standard environment variables are:

| Variable                | Description             |
| ----------------------- | ----------------------- |
| `AWS_ACCESS_KEY_ID`     | Access key identifier   |
| `AWS_SECRET_ACCESS_KEY` | Secret access key       |
| `AWS_SESSION_TOKEN`     | Temporary session token |
| `AWS_REGION`            | Default AWS Region      |
| `AWS_PROFILE`           | Profile to use          |

Example:

```
export AWS_ACCESS_KEY_ID="AKIAEXAMPLE"
export AWS_SECRET_ACCESS_KEY="exampleSecret"
export AWS_REGION="us-east-1"
```

For temporary credentials, also configure:

```
export AWS_SESSION_TOKEN="temporarySessionToken"
```

**Important:** Never commit real credentials to GitHub or embed them in source code.

Environment variables are a credential delivery mechanism, not automatically a secure secret-management solution. Protect them from exposure through logs, process inspection, deployment configuration and debugging tools.

### 1.3.5 Default Credentials Provider Chain

This is one of the most important concepts for AWS SDK development.

The **Default Credentials Provider Chain** allows AWS SDKs to automatically discover credentials from supported sources.

You don't need to manually provide credentials every time you create an AWS service client.

For AWS SDK for Java 2.x, the default chain checks these sources in order:

<img width="938" height="528" alt="Screenshot from 2026-11-30 08-10-57" src="https://github.com/user-attachments/assets/c558504c-97aa-4422-8d21-64e2efb8309f" />

The SDK stops searching when it finds a provider that successfully supplies the required credentials.

If no provider succeeds, the SDK throws a credentials-related exception.

#### Why is this important?

Imagine you deploy a Java application to an EC2 instance.

You attach an IAM role to the instance.

The AWS SDK automatically retrieves temporary credentials from the EC2 metadata service.

You do not need to:

- Create an IAM user.
- Generate access keys.
- Store credentials in `application.properties`.
- Hardcode credentials in Java.
- Manually refresh credentials.

The SDK handles credential discovery and refresh through its provider.

This is one of the main reasons AWS recommends IAM roles for workloads.

### 1.3.6 IAM Roles for Applications Running on AWS

When an application runs inside AWS, the recommended approach is to associate an IAM role with the compute service.

The application receives temporary credentials automatically.

Different AWS services provide credentials through different mechanisms.

| AWS service   | Credential mechanism     |
| ------------- | ------------------------ |
| Amazon EC2    | Instance Profile         |
| AWS Lambda    | Execution Role           |
| Amazon ECS    | Task Role                |
| Amazon EKS    | IRSA or EKS Pod Identity |
| AWS CodeBuild | Service Role             |

#### EC2 — Instance Profile

An EC2 instance can be associated with an IAM role through an instance profile.

For example, a Java application running on EC2 needs to read files from S3.

You create an IAM role with permission to read a specific bucket and attach it to the EC2 instance.

The SDK obtains temporary credentials through IMDS.

<img width="958" height="528" alt="Screenshot from 2026-11-30 08-13-35" src="https://github.com/user-attachments/assets/d03eb799-0827-4865-88f3-0e9f855c0bbc" />

## 1.4 Make authenticated calls to AWS services

### 1.4.1 What are Authenticated Calls to AWS Services?

When an application communicates with an AWS service, it must prove its identity and demonstrate that it has permission to perform the requested operation.

This process involves two important concepts:

- **Authentication:** AWS verifies who is making the request.
- **Authorization:** AWS determines whether that identity has permission to perform the requested operation.

For example, imagine a Java Spring Boot application that needs to upload a file to Amazon S3.

The application sends a request to S3, but AWS needs to verify:

1. Which AWS identity is making the request?
2. Is the request authentic?
3. Does the identity have permission to upload files to this bucket?

If authentication and authorization succeed, S3 processes the request.

<img width="934" height="507" alt="Screenshot from 2026-11-30 08-22-12" src="https://github.com/user-attachments/assets/3ba61ed9-58b5-4446-a696-302573986590" />

### 1.4.2 How AWS Authenticates API Requests

### 1.4.3 AWS SDKs Automatically Sign Requests

### 1.4.4 Making Authenticated Calls Using AWS CLI

### 1.4.5 Presigned URLs — Authenticated Access Without Sharing Credentials

### 1.4.6 Making Authenticated Calls from Java Applications


## 1.5 Assume an IAM profile

### 1.5.1 Overview

In AWS, applications and users can obtain temporary permissions by assuming an **IAM role**. This is commonly done through the AWS Security Token Service (AWS STS).

The term *IAM profile* can be confusing:

- **IAM role:** An identity with permissions that can be assumed by an authorized user, application, or AWS service.
- **Instance profile:** A container for an IAM role that allows an EC2 instance to use that role.
- **AssumeRole:** The AWS STS operation used to obtain temporary security credentials for an IAM role.

For this skill, focus primarily on **assuming IAM roles using AWS STS**, and understand how instance profiles provide roles to EC2 applications.

**The central idea**

<img width="951" height="163" alt="Screenshot from 2026-11-30 08-33-28" src="https://github.com/user-attachments/assets/b3269dff-7e65-4d0d-a7cb-2296e25f2487" />

### **1.5.2 What is an IAM role?**

An IAM role is an AWS identity that defines a set of permissions but does not have permanent credentials such as an IAM user's access keys.

A role has two important policy components:

1. **Trust policy:** Defines who or what is allowed to assume the role.
2. **Permissions policy:** Defines what the role can do after it has been assumed.

For example, suppose a Java application needs to upload files to an S3 bucket.

The application can assume a role named `S3UploadRole`, which grants permission to upload objects to a specific bucket.

### **1.5.3 How AssumeRole works**

The process has two authorization checks:

- The calling identity must be allowed to call `sts:AssumeRole` for the target role, when that permission is required by the trust relationship.
- The target role's trust policy must trust the calling identity.

For cross-account access, both sides must be configured correctly.

<img width="971" height="607" alt="Screenshot from 2026-11-30 08-34-25" src="https://github.com/user-attachments/assets/7fe5101b-d3f8-4315-a261-70bbfed88564" />

The temporary credentials expire automatically. The application must obtain new credentials to continue accessing AWS after expiration.

### 1.5.3 Assuming a role using the AWS CLI

### 1.5.4 Instance profiles: connecting an IAM role to EC2

### 1.5.5 Role chaining

Role chaining occurs when an identity that has already assumed one role assumes another role.

Example:

<img width="945" height="344" alt="Screenshot from 2026-11-30 08-37-15" src="https://github.com/user-attachments/assets/3cd4c94c-8d40-418f-8a06-5e99104e0a7e" />

This can be useful when an application or user needs to move through multiple permission boundaries.

## 1.6 Define permissions for IAM principal entities

### 1.6.1 Overview

In AWS, IAM permissions determine which actions an identity can perform on AWS resources.

An IAM principal is an entity that can make requests to AWS. Examples include:

- IAM users
- IAM roles
- Federated users
- AWS services acting through service roles
- Root user

### 1.6.2 What is an IAM principal?

A principal is an identity that can make a request to AWS.

For example, imagine a Java application running on an EC2 instance that needs to upload files to Amazon S3.

The application uses an IAM role associated with the EC2 instance.

<img width="949" height="495" alt="Screenshot from 2026-11-30 09-09-32" src="https://github.com/user-attachments/assets/45acc6fa-5009-44d1-9085-53e31928350c" />

The IAM role is the principal making the request. Its policies determine whether the application can upload objects to S3.

Important distinction:
- Authentication identifies the principal.
- Authorization determines whether that principal can perform the requested action.

### 1.6.3 IAM policy structure

### 1.6.4 Types of IAM policies

### 1.6.5 IAM policy evaluation logic

### 1.6.6 Permissions boundaries

### 1.6.7 Service Control Policies

### 1.6.8 Attribute-Based Access Control (ABAC)

### 1.6.9 Least privilege principle

### 1.6.10 Cross-account permissions

## 1.7 Implement application-level authorization for granular access control

### 1.7.1 Overview

Application-level authorization determines what an authenticated user is allowed to do inside an application.

In AWS, IAM controls access to AWS resources and services. However, IAM alone is usually insufficient to control what individual application users can do.

For example, imagine a Java Spring Boot application that manages customers and orders.

The application has three types of users:
- Administrator
- Manager
- Customer

All three users may authenticate successfully, but they should not have the same permissions.

| User | Permissions |
|------|-------------|
|Administrator | Manage all users, customers, and orders |
| Manager | View customers and manage orders |
| Customer | View only their own orders |

This is application-level authorization.

Main objective: Implement fine-grained access control based on user identity, roles, attributes, ownership, and business rules.

#### Authentication vs. authorization

These concepts are different and frequently appear together in exam questions.

<img width="940" height="349" alt="Screenshot from 2026-11-30 09-47-01" src="https://github.com/user-attachments/assets/48772c2d-fafc-4f99-861f-5c77ce7283dc" />

A user can be successfully authenticated and still receive an HTTP 403 Forbidden response because they lack permission.

### 1.7.2 Why IAM is not enough

### 1.7.3 Role-Based Access Control (RBAC)

### 1.7.4 Attribute-Based Access Control (ABAC)

### 1.7.5 Fine-grained authorization using resource ownership

### 1.7.6 OAuth 2.0 scopes and application permissions

### 1.7.7 Amazon Cognito groups for role-based authorization

### 1.7.8 Amazon Verified Permissions

### 1.7.9 Lambda authorizers for custom authorization

### 1.7.10 HTTP authorization responses: 401 vs. 403

## 1.8 Managing authentication between services in microservices architectures

### 1.8.1 Overview

In a microservices architecture, applications are divided into independent services that communicate with each other through APIs, HTTP requests, messaging systems, or event-driven mechanisms.

Each service may need to authenticate another service before accepting a request.

For example, imagine an e-commerce application built with Java and Spring Boot:
- api-gateway
- service-user
- service-customer
- service-product
- service-order
- service-payment

When service-order needs to communicate with service-payment, how does service-payment know that the request comes from an authorized service?

This is the central problem addressed by this skill.

Service-to-service authentication establishes the identity of the calling service. Authorization determines whether that service is allowed to perform the requested operation.

### 1.8.2 Why do microservices need authentication?

Consider this architecture:

<img width="952" height="343" alt="Screenshot from 2026-11-30 09-57-32" src="https://github.com/user-attachments/assets/7e4502d5-a94a-4402-84ce-bbc0f7ddcbc0" />

Suppose the Order Service calls the Payment Service:

```http
POST /api/payments
Content-Type: application/json

{
  "orderId": 123,
  "amount": 250.00
}
```

Without authentication, the Payment Service cannot reliably determine whether the request came from:
- The legitimate Order Service.
- An unauthorized internal application.
- An external attacker.

Even if services run inside a private VPC, they should not automatically trust every request.

This is related to the Zero Trust security principle:

> Never automatically trust a request just because it originates from inside the network.

### 1.8.3 Service-to-service authentication vs. user authentication

### 1.8.4 IAM roles for service-to-service communication

### 1.8.5 AWS Signature Version 4 (SigV4)

### 1.8.6 OAuth 2.0 Client Credentials Flow

### 1.8.7 Amazon Cognito for machine-to-machine authentication

### 1.8.8 Mutual TLS (mTLS)

### 1.8.9 Authentication in Amazon ECS and Amazon EKS

### 1.8.10 Amazon VPC Lattice for service-to-service communication

### 1.8.11 API Gateway for securing microservice APIs

# 2. Implement encryption using AWS services

## 2.1 Defining encryption at rest and in transit

### 2.1.1 What is encryption?

Encryption is the process of transforming readable data (plaintext) into an unreadable format (ciphertext) using an algorithm and a cryptographic key.

Only someone with the appropriate key can decrypt the ciphertext and recover the original data.

<img width="953" height="441" alt="Screenshot from 2026-12-03 06-20-35" src="https://github.com/user-attachments/assets/08eefa3b-6a8e-441d-b24e-489575b31ed4" />

Encryption protects data confidentiality. However, encryption alone does not guarantee data integrity, availability, or authorization.

### 2.1.2 Encryption at Rest

Encryption at rest protects data while it is stored on a persistent storage system.

The objective is to prevent unauthorized access to stored data, especially if someone gains access to the underlying storage media or files.

Examples include:
- Files stored in Amazon S3.
- Data stored in Amazon RDS databases.
- EBS volumes attached to EC2 instances.
- Backups and snapshots.
- Data stored in Amazon DynamoDB.

**How it works**

When an application writes data to an encrypted storage service:

1. The application sends plaintext data to the service.
2. The service encrypts the data before storing it.
3. The storage system retains ciphertext.
4. When an authorized application reads the data, the service decrypts it before returning it.

<img width="949" height="533" alt="Screenshot from 2026-12-03 06-23-20" src="https://github.com/user-attachments/assets/261c3a81-8857-469b-a1ca-2c00367ffdb9" />

### 2.1.3 Encryption in Transit

Encryption in transit protects data while it is being transmitted between two systems.  
The objective is to prevent unauthorized parties from reading or modifying data during transmission.

Examples include:
- A browser communicating with an application.
- An application communicating with an API.
- A Java microservice communicating with another microservice.
- An application communicating with an RDS database.
- An application uploading a file to S3.

The objective is to prevent unauthorized parties from reading or modifying data during transmission.

**How it works**

Encryption in transit commonly uses TLS (Transport Layer Security).

For example, when a browser connects to an HTTPS website:

1. The browser establishes a TLS connection with the server.
2. The server presents its digital certificate.
3. The browser validates the certificate.
4. The client and server establish shared session keys.
5. Application data is transmitted through the encrypted connection.

<img width="951" height="542" alt="Screenshot from 2026-12-03 06-26-02" src="https://github.com/user-attachments/assets/d4a30e0c-a564-4bfa-81c3-d37e202f587d" />

**Common AWS services and mechanisms**

| AWS service               | Encryption in transit                                                               |
| ------------------------- | ----------------------------------------------------------------------------------- |
| Amazon API Gateway        | HTTPS/TLS endpoints                                                                 |
| Application Load Balancer | TLS termination using certificates from ACM                                         |
| Amazon S3                 | HTTPS using TLS                                                                     |
| Amazon RDS                | TLS connections between clients and databases                                       |
| Amazon CloudFront         | HTTPS between viewers and CloudFront, and optionally between CloudFront and origins |
| AWS service APIs          | HTTPS/TLS for API communication                                                     |


## 2.2 Certificate management

### 2.2.1 What is a digital certificate?

A digital certificate is an electronic document that establishes the identity of an entity, such as a website, server, application, or organization.

It binds an identity (such as a domain name) to a public key.

Certificates are commonly used with TLS to authenticate servers and establish secure connections.

A certificate typically contains:

| Field                          | Description                                                   |
| ------------------------------ | ------------------------------------------------------------- |
| Subject                        | Identity of the certificate owner                             |
| Public key                     | Public cryptographic key associated with the identity         |
| Issuer                         | Certificate Authority that issued the certificate             |
| Validity period                | Start and expiration dates                                    |
| Serial number                  | Unique certificate identifier                                 |
| Signature                      | CA's digital signature                                        |
| Subject Alternative Name (SAN) | Additional DNS names or identities covered by the certificate |

**Example**

Suppose you access:

```text
https://api.example.com
```

The server presents a TLS certificate containing api.example.com as a valid DNS identity.

Your browser checks whether:

1. The certificate is valid and has not expired.
2. The requested hostname matches a name in the certificate.
3. The certificate was issued by a trusted CA.
4. The certificate chain and signatures are valid.

If validation succeeds, the browser can trust that it is communicating with the server identified by that certificate, subject to the security of the connection and endpoint.

### 2.2.2 What is a Certificate Authority (CA)?

A Certificate Authority (CA) is an entity responsible for issuing and signing digital certificates.

The CA verifies that the certificate requester is entitled to use the identity being certified, according to its validation policies.

There are two important types of CA:

**Public Certificate Authority**

A public CA issues certificates that are trusted by browsers and operating systems through their built-in trust stores.

Examples include publicly trusted certificate providers.

Use cases:
- Public websites.
- Public APIs.
- Customer-facing applications.
- HTTPS endpoints accessible from the internet.

**Private Certificate Authority**

A private CA issues certificates for an organization's internal systems.

Use cases:
- Internal microservices.
- Private APIs.
- Internal servers.
- Devices and workloads within an enterprise.
- Mutual TLS (mTLS) authentication between services.

A private CA is generally trusted only by clients configured with the corresponding private CA trust chain.

Important: A certificate issued by a private CA is not automatically trusted by public browsers.

### 2.2.3 Certificate chain of trust

A certificate chain establishes trust from a certificate presented by a server back to a trusted root CA.

A typical hierarchy contains:

**Root CA**

Trust anchor

**Intermediate CA**

Certificate issued by the root CA

**End-entity certificate**

Used by a server, such as api.example.com
- Root CA: The top-level authority. Its certificate is generally self-signed and must be trusted by the client.
- Intermediate CA: An authority certified by another CA, commonly the root.
- End-entity certificate: The certificate installed or associated with the server or application.

Why use intermediate CAs? They reduce the need to use the root CA directly for routine certificate issuance and help isolate operational risk.

### 2.2.4 AWS Certificate Manager (ACM)

AWS Certificate Manager (ACM) is an AWS service that simplifies the provisioning, management, and deployment of SSL/TLS certificates.

Instead of manually purchasing, installing, and renewing certificates for supported AWS services, you can use ACM to manage much of the certificate lifecycle.

What can ACM do?
- Request public certificates.
- Request private certificates through AWS Private CA.
- Import certificates issued by external Certificate Authorities.
- Manage certificate renewal for eligible certificates.
- Integrate certificates with AWS services.
- Monitor certificate-related events.

**AWS services integrated with ACM**

| AWS service                             | Certificate usage                          |
| --------------------------------------- | ------------------------------------------ |
| Elastic Load Balancing                  | HTTPS listeners                            |
| Amazon CloudFront                       | HTTPS connections with viewers and origins |
| Amazon API Gateway                      | Custom domain names with HTTPS             |
| AWS services supporting ACM integration | TLS certificate deployment                 |

For example, an Application Load Balancer can use an ACM certificate to terminate HTTPS connections from clients.

**Types of certificates in ACM**

ACM provides three main certificate categories:

| Type     | Description                                     | Typical use                        |
| -------- | ----------------------------------------------- | ---------------------------------- |
| Public   | Issued by a publicly trusted CA                 | Public websites and APIs           |
| Private  | Issued by a CA in your AWS Private CA hierarchy | Internal applications and services |
| Imported | Issued externally and imported into ACM         | Existing third-party certificates  |

## 2.3 Differences between client-side encryption and server-side encryption

### 2.3.1 Understanding the difference

Encryption transforms readable data (plaintext) into unreadable data (ciphertext) using an encryption algorithm and a cryptographic key.

There are two main approaches:
- **Client-Side Encryption (CSE):** Encryption happens before data is sent to AWS.
- **Server-Side Encryption (SSE):** Encryption happens after data reaches the AWS service.

<img width="839" height="996" alt="Screenshot from 2026-12-03 06-49-25" src="https://github.com/user-attachments/assets/3439d4c2-226e-4450-8a90-b1cea0947d18" />

### 2.3.2 Client-Side Encryption (CSE)

Client-side encryption means the application encrypts the data locally before transmitting it to an AWS service.

The AWS service receives and stores already-encrypted data.

**How it works**
1. The application obtains or generates an encryption key.
2. The application encrypts the original data.
3. The encrypted data is transmitted to AWS.
4. AWS stores the ciphertext without needing to decrypt it.
5. When retrieving the data, the application downloads and decrypts it.

**Example: Uploading a file to Amazon S3**

Imagine an application that stores sensitive customer information.

Instead of uploading the original file, the application encrypts it first.

```java
// Simplified conceptual example

byte[] plaintext = file.getBytes();

// Encrypt locally
byte[] ciphertext = encryptionService.encrypt(plaintext);

// Upload encrypted content to S3
s3Client.putObject(
    request,
    RequestBody.fromBytes(ciphertext)
);
``` 

When downloading:

```java
// Download encrypted content
byte[] ciphertext = s3Client.getObjectAsBytes(request).asByteArray();

// Decrypt locally
byte[] plaintext = encryptionService.decrypt(ciphertext);
```

This is conceptual Java code; the encryption service must implement secure cryptography and key management.

**Main characteristics**

| Characteristic           | Client-Side Encryption              |
| ------------------------ | ----------------------------------- |
| Where encryption happens | Client application                  |
| Where decryption happens | Client application                  |
| AWS receives             | Ciphertext                          |
| Key management           | Client or external key manager      |
| AWS can read plaintext?  | Not from the encrypted object alone |
| Application complexity   | Higher                              |

**Advantages**

- Greater control over encryption.
- AWS does not need access to plaintext.
- Encryption keys can remain outside AWS.
- Useful for highly sensitive information.

**Disadvantages**
- More complex implementation.
- Application must manage encryption and decryption.
- Key loss can make data permanently inaccessible.
- Searching and processing encrypted data can be difficult.

### 2.3.3 Server-Side Encryption (SSE)

Server-side encryption means the application sends data to an AWS service, and the service encrypts it before storing it.

AWS manages the encryption and decryption operations.

**How it works**

1. The application sends data to AWS.
2. AWS receives the data.
3. AWS encrypts the data using an encryption key.
4. AWS stores the encrypted data.
5. When an authorized application requests the data, AWS decrypts it automatically.

**Example: Amazon S3**

Amazon S3 supports different server-side encryption options.

<img width="865" height="879" alt="Screenshot from 2026-12-03 06-54-15" src="https://github.com/user-attachments/assets/76481fc9-20f0-42a7-9204-f2d76400cca9" />

### 2.3.4 Understanding AWS KMS and Envelope Encryption

This is another concept that frequently appears in the Developer Associate exam.

AWS KMS is a managed service that allows applications to create and manage **cryptographic keys**.

One important technique is Envelope Encryption.

**What is Envelope Encryption?**

Envelope encryption means encrypting your actual data with a data key, and then encrypting that data key with another key.

There are two keys:

- Data Encryption Key (DEK): Encrypts the actual data.
- Key Encryption Key (KEK): Encrypts the DEK. In AWS, a KMS key can perform this operation.

<img width="947" height="463" alt="Screenshot from 2026-12-03 06-56-38" src="https://github.com/user-attachments/assets/febec123-861c-4459-b3c7-04acd20ec604" />

## 2.4 Encryption keys for encrypting or decrypting data

This skill focuses on using AWS Key Management Service (AWS KMS) to encrypt and decrypt data, manage cryptographic keys, and integrate encryption into applications.

### 2.4.1 Understanding AWS Key Management Service (KMS)

<img width="971" height="138" alt="Screenshot from 2026-12-03 07-05-20" src="https://github.com/user-attachments/assets/3851137b-5585-4b11-a1b3-88f950e2a904" />

KMS provides centralized key management for AWS applications and services.

Instead of implementing your own cryptographic infrastructure, you can use KMS to:
- Create encryption keys.
- Encrypt and decrypt data.
- Generate data encryption keys.
- Control who can use encryption keys.
- Audit cryptographic operations.
- Integrate encryption with other AWS services.

**Why is KMS important?**

Imagine you are developing a Java Spring Boot application that stores customer information in Amazon S3 and Amazon DynamoDB.

You need to protect sensitive information.

Your application can use KMS to manage encryption keys without implementing its own key-management infrastructure.

### 2.4.2 Understanding KMS Keys

A KMS key is a logical representation of a cryptographic key managed by AWS KMS.

There are different key types depending on who creates and manages them.

**AWS owned keys**

These keys are owned and managed by AWS.

Characteristics:
- You don't manage the keys.
- You cannot view or manage their key policies.
- AWS services use them transparently.
- No additional KMS key charges.

Example: Some AWS services use AWS-owned keys for transparent encryption.

**AWS managed keys**

These keys are created and managed by AWS on your behalf.

Characteristics:
- Automatically created when an AWS service first needs them.
- You cannot modify their key policies.
- You can view them in your account's KMS console.
- AWS manages key rotation.
- No monthly key storage charge, but applicable API request charges may apply.

Example:

<img width="956" height="246" alt="Screenshot from 2026-12-03 07-07-49" src="https://github.com/user-attachments/assets/2317c5da-0316-48da-a58d-eb5b8e10120d" />

**Customer managed keys (CMKs)**

These are keys that you create and manage in AWS KMS.

They provide greater control over encryption and key permissions.

Characteristics:
- You can define key policies.
- You can enable or disable keys.
- You can configure rotation.
- You can control access through IAM and key policies.
- You can monitor usage through CloudTrail.
- They can be symmetric or asymmetric.

### 2.4.3 Symmetric vs Asymmetric Encryption

KMS supports two major cryptographic key categories.

**Symmetric encryption**

Symmetric encryption uses the same cryptographic key to encrypt and decrypt data.

<img width="952" height="273" alt="Screenshot from 2026-12-03 07-09-46" src="https://github.com/user-attachments/assets/01d9144d-3fed-41ac-a2ed-b28c2e570c3a" />

Characteristics:
- Uses one key for both operations.
- Efficient for encrypting data.
- Most common KMS key type.
- Uses AES-256 for symmetric encryption.

Example: Encrypting customer information stored in DynamoDB or S3.

**Asymmetric encryption**

Asymmetric encryption uses a pair of mathematically related keys:
- Public key.
- Private key.

For encryption and decryption:
- Encrypt using the public key.
- Decrypt using the private key.

<img width="949" height="211" alt="Screenshot from 2026-12-03 07-10-45" src="https://github.com/user-attachments/assets/952d550f-1edf-4809-bebc-eb27b9dbcf47" />

Asymmetric cryptography can also be used for digital signatures:
- Private key signs data.
- Public key verifies the signature.

KMS supports RSA and elliptic-curve key pairs for different cryptographic operations.

## 2.5 SSH certificates and keys for development purposes

This skill covers how to generate and use SSH keys and certificates to establish secure connections to development environments, especially Amazon EC2 instances.

### 2.5.1 Understanding SSH

<img width="936" height="155" alt="Screenshot from 2026-12-03 07-23-13" src="https://github.com/user-attachments/assets/036758e1-59b9-4a92-9e44-d9c362881335" />

SSH is commonly used by developers and system administrators to access Linux servers remotely.

For example, imagine you have an Amazon EC2 instance running Ubuntu.

You want to access its terminal from your local computer.

Instead of connecting through an insecure protocol, you use SSH.

```bash
ssh ubuntu@203.0.113.10
```

This command attempts to establish a secure connection to the remote server.

**What does SSH provide?**
- Authentication: verifies the identity of the client and server.
- Encryption: protects communication from interception.
- Integrity: protects data against unauthorized modification.
- Remote access: allows command execution on remote machines.

**SSH in AWS**

A common AWS scenario is connecting to an EC2 Linux instance.

<img width="951" height="353" alt="Screenshot from 2026-12-03 07-24-44" src="https://github.com/user-attachments/assets/ad63d60e-b3ba-46e7-b745-e26633d74f61" />

### 2.5.2 Understanding Public and Private Keys

SSH commonly uses asymmetric cryptography for authentication.

An SSH key pair consists of:
- Public key: can be shared with the remote server.
- Private key: must remain secret on your local computer.

The two keys are mathematically related.

**How authentication works**

Imagine you want to connect to an EC2 instance.

1. You generate a public/private key pair.
2. You configure the public key on the EC2 instance.
3. You keep the private key on your computer.
4. During authentication, the SSH client proves possession of the private key.
5. The server verifies the proof using the corresponding public key.
6. If authentication succeeds and other access controls allow it, the connection is established.

<img width="951" height="353" alt="Screenshot from 2026-12-03 07-26-20" src="https://github.com/user-attachments/assets/b5284830-1380-40e6-b01e-e533ef5aaaa7" />

Important distinction: The private key is not sent to the server. SSH uses a cryptographic challenge/signature process to prove that the client possesses it.

Also, SSH uses asymmetric cryptography for authentication and key exchange, then typically uses symmetric encryption to protect the actual communication session.

### 2.5.3 Generating SSH Key Pairs

You can generate SSH keys using the ssh-keygen utility.

This tool is available on Linux, macOS, and Windows systems with OpenSSH installed.

**Generate an ED25519 key pair**

Recommended command for modern SSH environments:

```bash
ssh-keygen -t ed25519 -C "developer@example.com"
``` 

Explanation:

Parameter | Meaning
-- | --
ssh-keygen | Generates SSH keys
-t | Specifies the key type
ed25519 | Selects the Ed25519 algorithm
-C | Adds a comment to identify the key

The command asks where to save the key.

Example:

```text
Enter file in which to save the key:
~/.ssh/id_ed25519
```

It also asks for a passphrase.

A passphrase adds protection to the private key stored on disk.

**Generated files**

After generation, two files are created:

```text
~/.ssh/
    id_ed25519
    id_ed25519.pub
```

File | Description
-- | --
id_ed25519 | Private key
id_ed25519.pub | Public key

You can share the .pub file with servers and authorized administrators, but never upload or expose the private key.

### 2.5.4 Connecting to Amazon EC2 Using SSH

Amazon EC2 supports SSH authentication through key pairs.

When you create an EC2 key pair through AWS:

1. AWS generates a public/private key pair.
2. AWS stores the public key.
3. AWS provides the private key file for you to download.
4. During instance launch, EC2 places the public key on the Linux instance.
5. You use the private key to authenticate.

The public key is normally placed in:

```text
/home/ubuntu/.ssh/authorized_keys
```

For Amazon Linux, the default location is generally:

```text
/home/ec2-user/.ssh/authorized_keys
```

**Creating a key pair through AWS CLI**

```bash
aws ec2 create-key-pair \
    --key-name developer-key \
    --key-type ed25519 \
    --query 'KeyMaterial' \
    --output text > developer-key.pem
```

This command:
- Creates an EC2 key pair.
- Stores its public key in EC2.
- Returns the private key material.
- Saves the private key locally.

### 2.5.5 Importing Your Own SSH Public Key into AWS

You don't have to generate SSH keys through Amazon EC2.

You can generate your own key pair locally and import its public key into AWS.

For example:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/aws-developer
```

This generates:

```text
~/.ssh/aws-developer
~/.ssh/aws-developer.pub
```

Import the public key:

```bash
aws ec2 import-key-pair \
    --key-name aws-developer \
    --public-key-material fileb://~/.ssh/aws-developer.pub
```

### 2.5.6 SSH Certificates

So far, we have studied traditional SSH public-key authentication.

However, there is another approach: SSH certificates.

An SSH certificate is a public key that has been digitally signed by a trusted SSH Certificate Authority (CA).

It contains information such as:
- Public key.
- Identity.
- Authorized user or host.
- Validity period.
- Certificate authority signature.

## 2.6 Encryption across account boundaries

This skill tests how to share and use encrypted data between different AWS accounts.

### 2.6.1 Understanding the cross-account landscape

Imagine a company has two AWS accounts:

<img width="947" height="376" alt="Screenshot from 2026-12-03 07-54-16" src="https://github.com/user-attachments/assets/2222a74e-7cdd-4e89-9caf-41081a4a5597" />

This scenario is called cross-account access.

Account A manages the KMS key, but allows an authorized identity from Account B to use certain cryptographic operations.

Practical example:
- Account A centralizes the organization's encryption keys.
- Account B runs a Java application.
- The application needs to decrypt data protected by Account A's key.
- Account A grants permission to Account B.
- Account B also needs to grant permission to the role that runs the application.

The central point: it is not enough to allow access only to the account that owns the key.

### 2.6.2 How does cross-account access work in KMS?

For an identity in Account B to use a KMS key in Account A, two authorizations are typically required:

1. Key policy in Account A: allows Account B or a specific identity in Account B to use the key.
2. IAM policy in Account B: allows the identity running the application to invoke KMS operations.

<img width="946" height="373" alt="Screenshot from 2026-12-03 07-56-00" src="https://github.com/user-attachments/assets/325a4760-2fde-47ec-a7db-05ca2240f25f" />

If one of these authorizations is missing, access may be denied.

Note: Policy conditions, explicit denial permissions, SCPs, grants, and other applicable restrictions must also be considered.

### 2.6.3 Setting up access between accounts

Let's build a concrete example.

Item | Valor
-- | --
Conta A — proprietária | 111111111111
Conta B — aplicação | 222222222222
Região | us-east-1
Chave KMS | alias/company-key
Role da aplicação | DeveloperApplicationRole

The key belongs to Account A. The application running on Account B needs to decrypt data using it.

**Step 1 — Configure the Key Policy in Account A**

Account A must add a statement to the KMS key policy allowing Account B to use the key.

Simplified example:

```json
{
  "Sid": "AllowAccountBToUseTheKey",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::222222222222:root"
  },
  "Action": [
    "kms:Decrypt",
    "kms:Encrypt",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

- What does each element mean?

Elemento | Significado
-- | --
Sid | Identificador da declaração
Effect | Permite a operação (Allow)
Principal | Conta autorizada
Action | Operações permitidas
Resource | A chave à qual a política está associada

Why use arn:aws:iam::222222222222:root?

In this context, this ARN represents AWS account B as the primary account. It allows administrators of Account B to delegate the permissions authorized in the Key policy to their own roles and users through IAM policies.

This does not mean that only the root user of Account B can use the key.

The Key policy is configured in the account that owns the key, that is, Account A.

**Step 2 — Configure the IAM policy on Account B**

Now we need to allow the application role to perform operations on the Account A key.

Attach this policy to the DeveloperApplicationRole:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:Encrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:111111111111:key/KEY_ID"
    }
  ]
}
```

Why do we need both policies?

- Account A's Key policy establishes that Account B can use the key.
- Account B's IAM policy establishes which identities within Account B can do so.

## 2.7 Enable and Disable Key Rotation

### 2.7.1 What is key rotation

Key rotation is the periodic generation of new cryptographic material for a KMS key. AWS KMS retains all historical versions of key material until you delete the key, so data encrypted with old key material can still be decrypted normally. Key rotation does not change the key ID, ARN, alias, or policy, and applications require no code changes.

**Which keys can have rotation enabled/disabled**

Only customer managed symmetric encryption keys with key material generated by AWS KMS support manual enable/disable of rotation. The following do not support automatic rotation:

- Asymmetric KMS keys
- HMAC KMS keys
- KMS keys with imported key material
- KMS keys in custom key stores

**AWS managed keys cannot be controlled by you**

AWS managed keys are automatically rotated by AWS every year (changed from every three years to every year after May 2022). You cannot enable or disable their rotation.

### 2.7.2 How to Enable and Disable (Two Operations)

Operation | API/CLI | Required Permission | Effect
-- | -- | -- | --
Enable rotation | EnableKeyRotation / aws kms enable-key-rotation | kms:EnableKeyRotation | After enabling, AWS KMS rotates automatically by default every 365 days; you can customize the period (90–2560 days)
Disable rotation | DisableKeyRotation / aws kms disable-key-rotation | kms:DisableKeyRotation | The key continues using the current key material; rotation stops

**Example CLI:**

```bash
# Enable rotation, custom period 180 days
aws kms enable-key-rotation \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --rotation-period-in-days 180

# Disable rotation
aws kms disable-key-rotation \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab
```

### 2.7.3 Critical Details for the Exam

**After disabling rotation, previously encrypted data remains unaffected**
After disabling rotation, the KMS key continues using the key material from when rotation was disabled. Data encrypted with older key material can still be decrypted because AWS KMS retains all historical versions. There is no need to re-encrypt data.

**Disabling rotation does not affect on-demand rotation**
Even if automatic rotation is disabled, you can still manually trigger RotateKeyOnDemand for on-demand rotation, and disabling automatic rotation does not cancel an in-progress on-demand rotation.

**Behavior when a key is disabled or pending deletion**
If a KMS key is in the disabled state, KMS will not rotate its key material, and you cannot modify the rotation status. If the key is pending deletion, the rotation status is automatically set to false.

# 3. Manage sensitive data in application code

## 3.1 Data classification

### 3.1.1 What is Data Classification?

Data classification is the process of identifying, categorizing, and classifying information according to its level of sensitivity and impact in case of exposure, alteration, or loss.

The goal is to determine how each type of data should be:
- Stored.
- Encrypted.
- Accessed.
- Shared.
- Monitored.
- Retained or deleted.

Imagine an e-commerce application that stores:

Information | Classification
-- | --
Customer Name | PII
CPF | PII
Email | PII
Home Address | PII
Order Number | Operational Information
Payment Card Details | Sensitive Financial Data
Password | Sensitive Credential
Purchase History | Personal and Potentially Sensitive Information

Note that not all data has the same level of sensitivity.

A password, for example, requires specific storage controls, such as secure hashing, while a delivery address requires privacy and access controls.

### 3.1.2 Main data categories

For this skill, two concepts are especially important:

- PII — Personally Identifiable Information.
- PHI — Protected Health Information.

It is also useful to know financial data, credentials, and confidential business information.

**PII — Personally Identifiable Information**

PII stands for Personally Identifiable Information.

It is information that directly identifies a person or that can allow their identification when combined with other information.

Examples:

<img width="926" height="582" alt="Screenshot from 2026-12-03 10-20-04" src="https://github.com/user-attachments/assets/3b007465-c53a-45e1-8a49-f3b1d885e5d8" />

- Direct and Indirect PII

It's important to understand that a person can be identified in two ways.

Direct identification: information identifies a person by itself.

Example:

```text
Nome: João da Silva
CPF: 123.456.789-00
```

Indirect identification: a single piece of information may not identify a person, but the combination of several pieces of information can allow for their identification.

Example:

```text
Data de nascimento: 10/05/1990
Cidade: São Paulo
Profissão: Engenheiro
```

When combined with other information, these characteristics can help identify a person.

**PHI — Protected Health Information**

PHI stands for Protected Health Information.

It is individually identifiable health information protected under U.S. HIPAA (Health Insurance Portability and Accountability Act) legislation.

Examples:
- Medical diagnoses.
- Medical history.
- Test results.
- Medical prescriptions.
- Treatment information.
- Data from health insurance plans associated with an individual.
- Information about medical consultations and procedures.

<img width="946" height="423" alt="Screenshot from 2026-12-03 10-22-39" src="https://github.com/user-attachments/assets/2d08f646-dd91-4b34-804f-8ede30a1aee7" />

PII versus PHI

Characteristic | PII | PHI
-- | -- | --
Meaning | Personally identifiable information | Protected health information
Identifies a person | Yes, directly or indirectly | Yes, in the context of HIPAA
Medical data | Not necessarily | Yes
Example | CPF (Brazilian tax ID), phone number, address | Diagnosis, exams, treatments
Reference regulation | Varies by country and context | HIPAA, in the United States

Important distinction: PHI may contain PII, but not all PII is PHI.

For example:
- CPF (Brazilian Individual Taxpayer Registry): PII, but not PHI.
- Medical diagnosis associated with an identifiable patient: PHI and also contains personally identifiable information.

### 3.1.3 Data Classification Levels

Each organization can define its own classification model. A common model uses four levels:

<img width="952" height="565" alt="Screenshot from 2026-12-03 10-25-13" src="https://github.com/user-attachments/assets/c48be0b1-e29e-4f1b-b6cb-4128abfb7088" />

### 3.1.4 How does AWS help identify sensitive data?

The most important service to associate with this skill is Amazon Macie.

**Amazon Macie**

A data security and privacy service that discovers and identifies sensitive information stored in Amazon S3.

Macie uses techniques such as:

- Machine learning.
- Pattern matching.
- Managed data identifiers.
- Custom data identifiers.

It can identify data such as:

- CPF (Brazilian taxpayer ID) and identification numbers from specific countries.
- Passport numbers.
- Addresses and phone numbers.
- Credit card numbers.
- Bank account numbers.
- Health information.
- AWS secret access keys and private keys.



## 3.2 Encrypting environment variables containing sensitive data

### 3.2.1 What are environment variables?

Environment variables are key-value pairs used by an application to receive settings without needing to modify its source code.

For example, a Java application might use:

```properties
DB_HOST=database.example.com
DB_PORT=5432
DB_NAME=customers
DB_USERNAME=app_user
DB_PASSWORD=MySecretPassword
```

In Java code, these values ​​can be accessed with:

```java
String databaseHost = System.getenv("DB_HOST");
String databasePassword = System.getenv("DB_PASSWORD");
```

Environment variables are useful for separating configuration from code, but they can contain sensitive information, such as:

- Database passwords.
- API keys.
- Authentication tokens.
- Credentials for external services.
- Secrets used by applications.

If this information is exposed, an attacker could gain access to protected systems or data.

Therefore, AWS offers mechanisms to protect environment variables using cryptography.

### 3.2.2 Environment Variable Encryption in AWS Lambda

The primary application of this skill in DVA-C02 is AWS Lambda.

Lambda allows you to configure environment variables for a function without modifying its code.

Example:

```text
Function: customer-service

Environment variables:

DB_HOST = customers-db.example.com
DB_USERNAME = app_user
DB_PASSWORD = MySecretPassword
``` 

AWS Lambda already offers encryption of environment variables at rest using AWS KMS.

This happens automatically, even if you don't configure your own key.

By default, Lambda uses a key managed by AWS, called an AWS managed key.

### 3.2.3 Server-side encryption vs. Client-side encryption

This is one of the most important concepts of this skill.

Lambda offers two mechanisms that can be combined:

- Server-side encryption.
- Client-side encryption.

#### Server-side encryption (SSE)

The encryption is performed by the AWS service, in this case Lambda, using AWS KMS.

<img width="952" height="368" alt="Screenshot from 2026-12-04 08-42-26" src="https://github.com/user-attachments/assets/dae561ed-450d-4dfc-b22c-18c255f09437" />

Features:

- Lambda automatically encrypts variables.
- Encryption at rest is always enabled.
- By default, it uses an AWS managed key.
- It is possible to configure a customer managed key.
- The application does not need to implement decryption to use its variables normally.

#### Customer Managed Key (KMS)

A company can choose its own KMS (customer managed key) to protect environmental variables.

Why do this?

- Control the key's lifecycle.
- Manage its rotation.
- Audit usage through CloudTrail.
- Control which users and roles can access the key.
- Meet organizational security and compliance requirements.

Comparison:

AWS Managed Key | Customer Managed Key
-- | --
Managed by AWS | Managed by the customer
Automatic encryption | Automatic encryption
Less control over key policies | Control over Key policy
No charge for using this key | Standard KMS charge
No additional configuration | Requires appropriate permissions

#### Client-side encryption

Client-side encryption occurs before values ​​are sent to Lambda.

In the context of Lambda, the Console offers encryption helpers for encryption in transit.

In this mechanism:

1. You configure a customer managed key.
2. You select the encryption in transit option.
3. You choose which variables you want to encrypt.
4. The value is encrypted on the client before being sent.
5. The variable is stored as ciphertext.
6. Your Lambda function performs decryption during execution.

<img width="961" height="642" alt="Screenshot from 2026-12-04 09-02-59" src="https://github.com/user-attachments/assets/003f1781-ae95-4704-b6fa-ed132a34fa9e" />

### Setting up encryption in Lambda

- Configuration via AWS Console
   - Access AWS Lambda.
   - Select your function.
   - Open Configuration → Environment variables.
   - Select Edit.
   - Expand Encryption configuration.
   - Configure the desired encryption:
       - Encryption at rest: Choose a customer managed key, if necessary.
       - Encryption in transit: Enable encryption helpers and select the variables you want to protect.
   - Copy the suggested IAM policy to the execution role when enabling encryption in transit.
   - Add the decryption code to the role.
   - Save the settings.

<img width="932" height="533" alt="Screenshot from 2026-12-04 09-06-21" src="https://github.com/user-attachments/assets/e2d68b30-773b-4f59-8d7a-e8ed8197adb3" />


## 3.3 Secret management services to protect sensitive data

### What is a secret?

A secret is sensitive information that an application needs to access a system, service, or resource.

Common examples include:

Secret | Example
-- | --
Database credentials | Database username and password
API keys | Third-party service API key
Access tokens | OAuth access token
Private keys | Private key used for authentication
Service credentials | Username and password for another application

**Why should secrets not be hardcoded?**

Consider this Java example:

```java
public class DatabaseConfig {

    private static final String DB_USERNAME = "admin";
    private static final String DB_PASSWORD = "MyPassword123";

}
``` 

This creates several security risks:
- Secrets can be exposed in source code.
- Git history may preserve credentials even after they are removed from the current version.
- Developers may unintentionally share secrets through repositories.
- Changing credentials requires modifying and redeploying application code.
- Different environments may require different credentials.

Recommended approach: store secrets in a dedicated secret management service and retrieve them securely when the application needs them.

### AWS services for secret management

The most important services to understand are:

<img width="940" height="462" alt="Screenshot from 2026-12-04 09-10-19" src="https://github.com/user-attachments/assets/218f1b4f-cb87-4ee1-9905-9b7ba0fe09f1" />

### AWS Secrets Manager

AWS Secrets Manager is the primary service to recognize when an exam question asks how to securely manage application credentials.

It provides a centralized place to:
- Store sensitive values.
- Retrieve secrets programmatically.
- Encrypt secret values.
- Rotate credentials automatically.
- Maintain multiple versions of a secret.
- Control access using IAM policies and resource-based policies.
- Audit secret access through AWS CloudTrail.

Typical secrets include database credentials, API keys, OAuth tokens, and application credentials.

**How Secrets Manager works**

Imagine a Spring Boot application running on Amazon EC2 that needs to connect to an Amazon RDS database.

Instead of storing the database password in application.properties, the application retrieves it from Secrets Manager.

<img width="949" height="536" alt="Screenshot from 2026-12-04 09-11-26" src="https://github.com/user-attachments/assets/7b39369a-5ba4-491c-842d-8e187e8fab94" />

The important distinction is that the application does not need to manage the encryption and decryption process itself. Secrets Manager handles that when the application retrieves the secret. Secret values are encrypted at rest using AWS KMS and transmitted securely over TLS.

**Secret structure**

A secret can contain a string or binary value. A common approach is to store database credentials as JSON:

```json
{
  "username": "admin",
  "password": "my-secure-password",
  "engine": "mysql",
  "host": "my-database.abc123.us-east-1.rds.amazonaws.com",
  "port": 3306,
  "dbname": "sales"
}
``` 

The application retrieves the secret and parses the JSON to obtain the credentials.

Important: Secrets Manager encrypts the secret value, but its name, description, tags, and other metadata are not encrypted. Do not put confidential information in those fields.

**Retrieving a secret using the AWS CLI**

The main operation is get-secret-value.

```bash
aws secretsmanager get-secret-value \
    --secret-id production/database-credentials \
    --region us-east-1
```

Example response:

```json
{
  "ARN": "arn:aws:secretsmanager:us-east-1:123456789012:secret:production/database-credentials",
  "Name": "production/database-credentials",
  "VersionId": "example-version-id",
  "SecretString": "{\"username\":\"admin\",\"password\":\"my-secure-password\"}",
  "VersionStages": [
    "AWSCURRENT"
  ]
}
``` 

Notice the SecretString field: it contains the secret value returned to the authorized caller.

Other useful commands:

```bash
# Create a secret
aws secretsmanager create-secret \
    --name production/database-credentials \
    --secret-string '{"username":"admin","password":"my-password"}'

# Update a secret
aws secretsmanager put-secret-value \
    --secret-id production/database-credentials \
    --secret-string '{"username":"admin","password":"new-password"}'

# Describe a secret (metadata)
aws secretsmanager describe-secret \
    --secret-id production/database-credentials
```

The DescribeSecret operation provides metadata; use GetSecretValue to retrieve the actual secret contents.

#### Retrieving a secret using Java (AWS SDK v2)

For a Java backend application, you can use the AWS SDK for Java 2.x.

Maven dependency:

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>secretsmanager</artifactId>
</dependency>
``` 

Java example:

```java
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.secretsmanager.SecretsManagerClient;
import software.amazon.awssdk.services.secretsmanager.model.GetSecretValueRequest;

public class SecretService {

    public String getDatabaseCredentials() {

        try (SecretsManagerClient client =
                 SecretsManagerClient.builder()
                     .region(Region.US_EAST_1)
                     .build()) {

            GetSecretValueRequest request =
                GetSecretValueRequest.builder()
                    .secretId("production/database-credentials")
                    .build();

            return client.getSecretValue(request).secretString();
        }
    }
}
```

The AWS SDK obtains credentials through the configured AWS credentials provider chain. In production, prefer an IAM role attached to the compute resource rather than embedding AWS access keys in the application.

Required permission:

```json
{
  "Effect": "Allow",
  "Action": [
    "secretsmanager:GetSecretValue"
  ],
  "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:production/database-credentials-*"
}
```

The AWS SDK obtains credentials through the configured AWS credentials provider chain. In production, prefer an IAM role attached to the compute resource rather than embedding AWS access keys in the application.

Required permission:

```json
{
  "Effect": "Allow",
  "Action": [
    "secretsmanager:GetSecretValue"
  ],
  "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:production/database-credentials-*"
}
```

If the secret uses a customer-managed KMS key, the caller also needs permission to use that key for decryption (kms:Decrypt), subject to the KMS key policy.

**Automatic secret rotation**

One of the most important Secrets Manager features for the exam is automatic rotation.

Rotation means periodically replacing a secret, such as a database password, with a new value.

Why is this important?
- Reduces the lifetime of exposed credentials.
- Limits the impact of compromised passwords.
- Avoids manually changing credentials.
- Helps maintain secure database access.

Secrets Manager can use AWS Lambda to perform rotation. For supported AWS-managed resources, managed rotation options are also available.

<img width="988" height="374" alt="Screenshot from 2026-12-04 09-27-17" src="https://github.com/user-attachments/assets/95c5247a-ca4a-4415-84e1-b5392cef558a" />

This is the standard four-step Lambda rotation process.

**Secret version stages**

Secrets Manager maintains versions of a secret using staging labels.

Label | Meaning
-- | --
AWSCURRENT | Current version used by applications by default
AWSPREVIOUS | Previous version, useful for rollback
AWSPENDING | New version being prepared during rotation

Example:

<img width="959" height="470" alt="Screenshot from 2026-12-04 09-28-48" src="https://github.com/user-attachments/assets/12cb714a-946d-4c9a-8d16-399ae3257f77" />

Applications normally retrieve AWSCURRENT unless they explicitly request another version.

Exam tip: If a question asks which label identifies the secret version currently used by applications, the answer is AWSCURRENT.

### AWS Systems Manager Parameter Store

Parameter Store is another AWS service that can store sensitive information, but its primary purpose is broader: storing and managing application configuration data.

Examples:
- Database connection URLs.
- Application configuration values.
- Environment-specific settings.
- API endpoints.
- Feature configuration.
- Sensitive configuration values such as passwords and tokens.

**Parameter types**

Parameter Store has three main parameter types:

Type | Description | Example
-- | -- | --
String | Plain-text configuration value | APP_ENV=production
StringList | Comma-separated string values | dev,test,prod
SecureString | Value encrypted using AWS KMS | Database password

For sensitive information, use SecureString. Never store secrets in String or StringList parameters.

**SecureString and AWS KMS**

When you create a SecureString parameter, Parameter Store uses AWS KMS to encrypt its value.

You can use:
- AWS managed key: alias/aws/ssm.
- Customer managed key: a KMS key that you control.

Example:

```bash
aws ssm put-parameter \
    --name "/production/database/password" \
    --value "my-secure-password" \
    --type SecureString
```

To retrieve the encrypted parameter and request decryption:

```bash
aws ssm get-parameter \
    --name "/production/database/password" \
    --with-decryption
```

Without --with-decryption, the returned value remains encrypted.

With --with-decryption, Parameter Store calls AWS KMS to decrypt the value before returning it.

**Parameter hierarchy**

Parameter Store supports hierarchical names, allowing you to organize configuration by application and environment.

Example:

```text
/myapp/dev/database/username
/myapp/dev/database/password

/myapp/staging/database/username
/myapp/staging/database/password

/myapp/prod/database/username
/myapp/prod/database/password
```

This makes it easier to organize and retrieve configuration values by environment.

**Parameter Store tiers**

Parameter Store offers Standard and Advanced tiers.

Feature | Standard | Advanced
-- | -- | --
Maximum value size | 4 KB | 8 KB
Maximum parameters per account and Region | 10,000 | 100,000
Parameter policies | No | Yes
Cross-account sharing | No | Yes
Cost | Free | Billed

These limits and features are useful when a question describes larger configuration values, parameter policies, or sharing across AWS accounts.

## 3.4 Clean sensitive data

### 3.4.1 What does it mean to clean sensitive data?

Cleaning sensitive data means identifying and removing sensitive information that should not be present in a particular place or should no longer be retained.

Consider a Java application that processes customer registrations:

```json
{
  "customerId": 1001,
  "name": "John Smith",
  "email": "john@example.com",
  "cpf": "12345678900",
  "creditCard": "4111111111111111"
}
```

The application needs some of this information to process a transaction. However, it does not need to keep every field in every location.

For example:
- The database may need the customer's email.
- An application log may only need the customer ID and operation status.
- A temporary processing file may need to be deleted after processing.
- An exported report may need personal identifiers removed before sharing.

**Why clean sensitive data?**

Risk | Explanation
-- | --
Data exposure | Sensitive information may become accessible to unauthorized people.
Excessive retention | Keeping unnecessary information increases the impact of a breach.
Log leakage | Application logs may unintentionally contain passwords, tokens, or personal information.
Compliance issues | Organizations may have legal or contractual data retention and deletion requirements.
Unnecessary storage | Temporary and obsolete data can remain stored indefinitely.

**Data minimization**

A fundamental security principle is data minimization:

> Collect, process, and retain only the sensitive information that is necessary for a legitimate business purpose.

For example, an application should not log a complete credit card number just to identify a failed payment.

Instead of:

```java
logger.info("Payment failed for card: {}", creditCard);
```
Prefer:
```java
logger.info("Payment failed for customer: {}", customerId);
```

The second example provides useful operational information without exposing the card number.

This is an application design practice, not a specific AWS service.

### 3.4.2 Identify sensitive information in text: Amazon Comprehend

<img width="900" height="131" alt="Screenshot from 2026-12-04 09-41-00" src="https://github.com/user-attachments/assets/6b25ae22-64d0-410d-ab68-28853c39d526" />

Amazon Comprehend can analyze text to identify sensitive entities such as:

- Names.
- Addresses.
- Phone numbers.
- Email addresses.
- Credit and debit card numbers.
- Bank account information.
- Other supported personal identifiers.

It provides two important capabilities:
1. **PII detection:** identifies sensitive information and returns its location and entity type.
2. **PII redaction:** produces a version of the text with detected PII replaced by masking characters.

**Example: Detecting PII**

Input text:

```text
Customer John Smith lives at 123 Main Street.
His phone number is 555-123-4567.
```

Amazon Comprehend can return information identifying the entities:

```json
{
  "Entities": [
    {
      "Type": "NAME",
      "BeginOffset": 9,
      "EndOffset": 19
    },
    {
      "Type": "ADDRESS",
      "BeginOffset": 30,
      "EndOffset": 45
    },
    {
      "Type": "PHONE",
      "BeginOffset": 68,
      "EndOffset": 80
    }
  ]
}
``` 

The offsets identify where each detected entity appears in the original text.

**Example: Redacting PII**

Original text:

```text
Customer John Smith lives at 123 Main Street.
His phone number is 555-123-4567.
```

Redacted text:

```text
Customer **** **** lives at ******** ********.
His phone number is ************.
``` 

### 3.4.3 Clean sensitive information from application logs

Logs are a common source of accidental data exposure.

For example, an application might log an entire HTTP request:

```text
POST /api/login
username=john@example.com
password=MySecretPassword123
``` 

Even if the database is secure, the password may now be exposed in the logging system.

**Amazon CloudWatch Logs data protection**

<img width="900" height="131" alt="Screenshot from 2026-12-04 09-46-51" src="https://github.com/user-attachments/assets/61f9e8de-7d73-41a3-8413-12236bd8aad4" />

CloudWatch Logs data protection policies can:
- Detect sensitive data in incoming log events.
- Use managed data identifiers for common sensitive data types.
- Use custom data identifiers for organization-specific patterns.
- Audit log events containing sensitive information.
- Mask detected information when users view or access log data through supported CloudWatch Logs interfaces.

Examples of detectable information include:
- Credit card numbers.
- Social Security numbers.
- AWS secret access keys.
- Private keys.
- Certain health-related identifiers.

**How it works**

<img width="955" height="481" alt="Screenshot from 2026-12-04 09-47-48" src="https://github.com/user-attachments/assets/571d2331-ad1f-43b7-9b5a-2adadfb74d69" />

### 3.4.4 Recommended data-cleaning workflow

A secure application should consider sensitive data throughout its lifecycle.

<img width="943" height="585" alt="Screenshot from 2026-12-04 09-50-45" src="https://github.com/user-attachments/assets/d9f5959c-dac2-44e0-8091-db24084c4d86" />


## 3.5 Application-level data cleansing and masking

### Introduction

Application-level data cleansing and masking refers to techniques used by applications to protect sensitive information by removing, modifying, anonymizing, or hiding data before it is stored, processed, logged, or displayed.

### Data Cleansing (Data Sanitization)

Data cleansing involves identifying and removing sensitive or unnecessary information from application data.

It can happen before data is:
- Persisted in a database.
- Written to application logs.
- Returned through an API.
- Sent to external services.
- Included in error messages.

**Examples**

Example 1 – Removing sensitive information from logs

An application receives a request containing:

```json
{
  "username": "john",
  "password": "MySecret123",
  "email": "john@example.com"
}
``` 

An unsafe implementation logs the entire request:

```java
logger.info("Request received: {}", request);
```

This exposes the password in application logs.

A safer implementation:

```java
logger.info("Request received for user: {}", request.getUsername());
```

The application logs only the information required for troubleshooting.

**Example 2 – Removing unnecessary personal information**

An application receives customer information but only needs the customer's ID and email for a particular operation.

Instead of storing the entire object, it processes only the required fields.

This follows the principle of data minimization.

- Important techniques

Technique | Description
-- | --
Input validation | Reject invalid or unexpected input.
Input sanitization | Remove or neutralize unwanted content.
Data minimization | Collect and retain only necessary information.
Log sanitization | Prevent sensitive values from entering logs.
Output sanitization | Prevent unsafe or sensitive content from being returned.

Exam tip: Validation and sanitization are different.
- Validation determines whether input meets expected rules.
- Sanitization modifies or removes unwanted content.

For example, validation may reject an invalid email address, while sanitization may remove a password from a log message.

### Data Masking

Data masking hides sensitive information by replacing some or all of its original characters.

Unlike encryption, masking is generally designed to prevent the viewer from seeing the original value.

**Common masking techniques**

A. Partial masking

Only part of the original value is visible.

Example:

```text
Original: 1234 5678 9012 3456
Masked:   **** **** **** 3456
```

Use cases:
- Credit card information.
- Phone numbers.
- Account numbers.

B. Full masking

The entire sensitive value is replaced.

```text
Original: john@example.com
Masked:   ******************
```

C. Character substitution

Some characters are replaced with a predefined character.

```text
Original: 98765432100
Masked:   *******2100
```

D. Tokenization

A sensitive value is replaced with a token that references the original data stored securely elsewhere.

```text
Original: 1234 5678 9012 3456
Token:    TOK_ABC123
```

The application uses the token instead of exposing the original value.

Tokenization is different from ordinary masking because the original value can potentially be retrieved through a secure tokenization system.

### Masking vs. Encryption vs. Hashing

This distinction is particularly important for security-related exam questions.

Technique | Reversible? | Purpose
-- | -- | --
Masking | Usually no, from the masked output alone | Hide sensitive information.
Encryption | Yes, with the appropriate key | Protect confidentiality.
Hashing | Designed to be one-way | Verify data integrity or compare values.
Tokenization | Through a secure token mapping | Replace sensitive values with tokens.

Example:

Suppose an application stores a customer's credit card number.
- Masking: **** **** **** 1234
- Encryption: Original value encrypted using a cryptographic key.
- Hashing: A hash digest representing the original value.
- Tokenization: TOK_ABC123, mapped to the original value in a secure system.

**Important exam distinction:**

Masking does not provide the same security guarantees as encryption. If the original data must be securely stored and retrieved, use encryption rather than relying on masking.

### Application-Level Data Masking in Java

As a Java/Spring developer, you can implement masking directly in the application layer.

#### Masking sensitive information before returning API responses

Suppose a customer entity contains:

```java
public class Customer {

    private Long id;
    private String name;
    private String email;
    private String cpf;
    private String creditCard;
}
```

The application should not expose all sensitive information through its REST API.

A masking method:

```java
public class DataMasking {

    public static String maskCpf(String cpf) {
        if (cpf == null || cpf.length() != 11) {
            return null;
        }

        return "***.***.***-" + cpf.substring(9);
    }

    public static String maskEmail(String email) {
        if (email == null || !email.contains("@")) {
            return null;
        }

        String[] parts = email.split("@", 2);

        return parts[0].charAt(0) + "***@" + parts[1];
    }
}
```

Example:

```java
String cpf = DataMasking.maskCpf("12345678900");
// ***.***.***-00

String email = DataMasking.maskEmail("john@example.com");
// j***@example.com
```

The application can use these methods when building a response DTO.

Important: Masking should preferably happen in the presentation or application layer, before sensitive data reaches an external consumer.

## 3.6 Data access patterns for multi-tenant applications

### 3.6.1 Introduction

Multi-tenancy is a software architecture in which a single application serves multiple customers, organizations, or groups of users, called tenants.

Each tenant shares the same application infrastructure, but its data must remain isolated from other tenants.

For example, consider a SaaS (Software as a Service) application used by three companies:
- Company A
- Company B
- Company C

All companies use the same application, but each company must access only its own data.

<img width="958" height="322" alt="Screenshot from 2026-12-04 11-01-51" src="https://github.com/user-attachments/assets/403d801a-110c-4b98-8405-7b180c99457e" />

The main security challenge is ensuring that one tenant cannot access another tenant's data, even though they share application resources.

This topic involves:
- Tenant identification.
- Data isolation.
- Access control.
- Database partitioning.
- Secure data access patterns.
- AWS services supporting multi-tenant architectures.

### 3.6.2 What Is a Tenant?

A tenant represents an individual customer or organization using a shared application.

For example, in a business management SaaS:

Tenant ID | Organization | Users
-- | -- | --
tenant-001 | Company A | Alice, John
tenant-002 | Company B | Peter, Mary
tenant-003 | Company C | Robert, Anna

Every user belongs to a tenant.

The application must identify the tenant associated with each authenticated user and restrict access accordingly.

**Tenant identification**

A typical application workflow:

1. The user authenticates.
2. The application identifies the user's tenant.
3. The application establishes the tenant context.
4. Database queries are restricted to that tenant.
5. The application returns only authorized data.

For example, a JWT (JSON Web Token) may contain:

```json
{
  "sub": "user-123",
  "tenant_id": "tenant-001",
  "role": "ADMIN"
}
```

The application can use the tenant_id claim to determine which tenant's data the user can access.

Important: Never trust a tenant ID supplied directly by the client without validating it against the authenticated user's permissions.

A malicious user could otherwise change tenant_id in an HTTP request and attempt to access another organization's data.

### 3.6.3 Multi-Tenant Data Isolation Models

There are three common database isolation models.

**Model 1 – Separate Database per Tenant**

Each tenant has its own database.

<img width="951" height="194" alt="Screenshot from 2026-12-04 11-04-23" src="https://github.com/user-attachments/assets/c7dc4687-81ce-4f95-89ff-0fa7e4197004" />

Each tenant has an independent database.

Advantages:
- Strong data isolation.
- Independent database configurations.
- Easier tenant-specific backups and recovery.
- Individual performance and resource management.

Disadvantages:
- Higher infrastructure costs.
- More complex database management.
- More difficult scaling when tenant numbers increase.

Example: Amazon RDS with separate databases or database instances for different tenants.

**Model 2 – Separate Schema per Tenant**

All tenants share the same database instance, but each tenant has its own database schema.

A schema is a logical container for database objects such as tables, views, and indexes.

<img width="948" height="295" alt="Screenshot from 2026-12-04 11-06-10" src="https://github.com/user-attachments/assets/50dbf688-175f-4458-bef2-fcdf9f3309c7" />

For example, in PostgreSQL:

```sql
CREATE SCHEMA tenant_a;
CREATE SCHEMA tenant_b;
CREATE SCHEMA tenant_c;
```

Each schema contains its own tables.

Advantages:
- Better isolation than sharing the same tables.
- Lower infrastructure costs than separate databases.
- Easier organization of tenant-specific database objects.

Disadvantages:
- Schema management becomes complex with many tenants.
- Database migrations must account for multiple schemas.
- A misconfigured query or database permission can expose data.

**Model 3 – Shared Database and Shared Tables**

All tenants share the same database and tables.

Each record contains a tenant_id column identifying its owner.

tenant_id | customer
-- | --
tenant-001 | Alice
tenant-001 | John
tenant-002 | Peter
tenant-002 | Mary
tenant-003 | Robert

Every query must filter data using the tenant identifier.

Example:

```sql
SELECT *
FROM customers
WHERE tenant_id = 'tenant-001';
```

Advantages:
- Lower infrastructure costs.
- Efficient resource utilization.
- Easier to scale for a large number of tenants.
- Simpler centralized database management.

Disadvantages:
- Greater risk of accidental data leakage.
- Queries must consistently enforce tenant isolation.
- Noisy-neighbor problems may occur when one tenant consumes excessive resources.

Noisy neighbor: A tenant consumes disproportionate shared resources, negatively affecting other tenants.

### 3.6.4 AWS Data Access Patterns for Multi-Tenant Applications

AWS provides several services that can support multi-tenant data isolation.

The most important for this topic are Amazon DynamoDB, Amazon S3, Amazon RDS, IAM, and Amazon Cognito.

**Amazon DynamoDB – Tenant-Based Partitioning**

DynamoDB is a fully managed NoSQL database that supports key-value and document data models.

In a multi-tenant application, one common approach is to include the tenant identifier in the partition key.

Example:

PK (Partition Key) | SK (Sort Key) | Data
-- | -- | --
TENANT#001 | CUSTOMER#101 | Alice
TENANT#001 | CUSTOMER#102 | John
TENANT#002 | CUSTOMER#201 | Peter
TENANT#002 | CUSTOMER#202 | Mary

Here:
- PK identifies the tenant.
- SK identifies an individual record.
- Records belonging to the same tenant share a partition key.

Example DynamoDB item:

```json
{
  "PK": "TENANT#001",
  "SK": "CUSTOMER#101",
  "name": "Alice",
  "email": "alice@example.com"
}
``` 

To retrieve customers belonging to Tenant 001:

```java
QueryRequest request = QueryRequest.builder()
    .tableName("Customers")
    .keyConditionExpression("PK = :tenant")
    .expressionAttributeValues(Map.of(
        ":tenant", AttributeValue.builder()
            .s("TENANT#001")
            .build()
    ))
    .build();
```

The application retrieves records associated with the specified tenant.

Benefits:
- Efficient tenant-specific queries.
- Shared infrastructure.
- Logical separation of tenant data.
- Reduced operational overhead.

Important security consideration: The tenant identifier must come from a trusted authentication context, not an unrestricted client request.

Also, a shared partition key can become a hot partition if one tenant generates disproportionate traffic. Consider partition-key design and workload distribution.

**Amazon S3 – Tenant-Based Object Organization**

Amazon S3 can organize data belonging to different tenants using object key prefixes.

For example:

```text
s3://company-data/
    tenant-001/
        documents/
        invoices/
        reports/

    tenant-002/
        documents/
        invoices/
        reports/

    tenant-003/
        documents/
        invoices/
        reports/
```

Each tenant has a logical folder represented by an S3 key prefix.

Example object keys:

```text
tenant-001/invoices/invoice-001.pdf
tenant-002/invoices/invoice-002.pdf
```

The application can use the authenticated tenant identifier to determine which objects a user can access.

Important: S3 prefixes are not security boundaries by themselves.

You must enforce access using IAM policies, bucket policies, or other appropriate authorization mechanisms.

For example, an IAM policy can restrict access to a particular tenant prefix:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::company-data/tenant-001/*"
    }
  ]
}
``` 


