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

## Related services

- Amazon EventBridge
- Amazon SQS e Amazon SNS
- AWS Step Functions
- Amazon Kinesis
- Amazon API Gateway e AWS AppSync

# 2. Develop code for AWS Lambda

## 2.1 Accessing private resources in VPCs using Lambda code
## 2.2 Configuring Lambda functions by defining variables and environment parameters
## 2.3 Processing the lifecycle of events and errors using code
## 2.4 Write and run test code using AWS tools and services
## 2.5 Integrate Lambda functions with AWS services
## 2.6 Tuning Lambda functions for optimal performance
## 2.7 Use Lambda functions to process and transform data in near real-time

## Related services

- AWS Lambda
- Amazon VPC
- AWS AppConfig e AWS Systems Manager
- AWS Secrets Manager e AWS KMS
- Amazon Kinesis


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


### 1. Núcleo direto do Domínio 3 (prioridade máxima)

* **Amazon DynamoDB** *(3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7 e 3.9)* — É o coração do domínio:
* **3.1:** Chaves de partição de alta cardinalidade (*hot partitions*, *write sharding*).
* **3.2:** *Eventually consistent* vs. *strongly consistent reads* (e impacto em RCUs).
* **3.3:** `Query` vs. `Scan` (e quando evitar `Scan`).
* **3.4:** Chaves simples/compostas, **LSIs** e **GSIs** (e projeção de atributos).
* **3.5:** Serialização/desserialização de itens (tipos suportados, documentos JSON, SDK *DocumentClient* / *Enhanced Client* em Java).
* **3.6 e 3.7:** Capacidade provisionada vs. *on-demand*, *auto scaling*, backups/PITR e **TTL** (*Time to Live*) para ciclo de vida.


* **Amazon ElastiCache** *(3.8 e 3.9)* — Cache em memória (Redis/Valkey e Memcached) para reduzir latência e aliviar bancos principais (*lazy loading*, *write-through* e estratégias de TTL).
* **Amazon S3** *(3.6, 3.7 e 3.9)* — Armazenamento de objetos, versionamento, classes de armazenamento e **regras de ciclo de vida** (*Lifecycle policies* para transição/expiração).
* **Amazon RDS e Amazon Aurora** *(3.2, 3.6 e 3.9)* — Bancos relacionais gerenciados, *Read Replicas* (leitura eventualmente consistente), *Multi-AZ* (alta disponibilidade) e padrões de acesso SQL/transacionais.

### 2. Serviços de apoio ou escolha por padrão de acesso (3.5, 3.7, 3.8 e 3.9)

* **Amazon OpenSearch Service** *(3.9)* — Clássico exemplo de armazenamento especializado para *full-text search*, agregações e indexação de logs.
* **Amazon Athena** *(3.9)* — Consultas SQL analíticas (*ad hoc*) diretamente sobre dados no S3 sem subir um banco tradicional.
* **Amazon CloudFront** *(3.8)* — Aparece no contexto de *edge caching* para conteúdo estático/respostas de API (além do cache de banco com ElastiCache).
* **Amazon API Gateway** *(3.8)* — Conta com cache de resposta de API integrado (útil em perguntas de redução de carga no backend).
* **Amazon EBS e Amazon EFS** *(3.9)* — Diferenciação básica de armazenamento de bloco (EBS para EC2) vs. arquivo compartilhado (EFS) quando o padrão de acesso não é objeto nem banco.
* **AWS KMS e AWS Secrets Manager** *(3.6)* — Criptografia em repouso dos data stores e gestão/rotação segura de credenciais de acesso ao banco.
* **Amazon CloudWatch** *(3.6)* — Monitoramento de métricas de banco/cache (ex.: *throttling* de RCUs/WCUs no DynamoDB, *cache hit/miss* no ElastiCache, conexões no RDS).
* **AWS Lambda, Amazon Kinesis e Amazon SQS** *(3.5 e 3.7)* — Consomem/produzem eventos de **DynamoDB Streams** ou gravam/transformam dados serializados entre camadas de armazenamento.