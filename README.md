# ☁️ AWS vs Azure — Service Equivalents

A comprehensive reference mapping AWS services to their Microsoft Azure equivalents, organized by category.

---

## 🖥️ Compute

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| EC2 (Elastic Compute Cloud) | Virtual Machines | IaaS virtual servers |
| EC2 Auto Scaling | Virtual Machine Scale Sets | Auto-scaling VM groups |
| AWS Lambda | Azure Functions | Serverless compute |
| Elastic Beanstalk | Azure App Service | PaaS for web apps |
| AWS Batch | Azure Batch | Batch job processing |
| AWS Fargate | Azure Container Instances (ACI) | Serverless containers |
| Amazon Lightsail | Azure App Service (Basic) | Simple cloud servers |
| AWS Outposts | Azure Stack Hub | On-premises cloud |
| VMware Cloud on AWS | Azure VMware Solution | Managed VMware |

---

## 🐳 Containers & Orchestration

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon EKS | Azure Kubernetes Service (AKS) | Managed Kubernetes |
| Amazon ECS | Azure Container Apps | Container orchestration |
| Amazon ECR | Azure Container Registry (ACR) | Container image registry |
| AWS App Mesh | Azure Service Mesh Interface | Service mesh |
| AWS Copilot | Azure Developer CLI | Container app deployment |

---

## 🗄️ Storage

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon S3 | Azure Blob Storage | Object storage |
| Amazon EBS | Azure Managed Disks | Block storage for VMs |
| Amazon EFS | Azure Files | Managed file storage (NFS/SMB) |
| Amazon S3 Glacier | Azure Archive Storage | Cold/archive storage |
| AWS Storage Gateway | Azure StorSimple | Hybrid cloud storage |
| AWS Snowball | Azure Data Box | Physical data transfer |
| AWS Snowmobile | Azure Data Box Heavy | Massive data migration |

---

## 🗃️ Databases

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon RDS | Azure SQL Database / Azure Database for PostgreSQL/MySQL | Managed relational DB |
| Amazon Aurora | Azure SQL Hyperscale | High-performance managed SQL |
| Amazon DynamoDB | Azure Cosmos DB | NoSQL / globally distributed DB |
| Amazon ElastiCache | Azure Cache for Redis | In-memory caching |
| Amazon Redshift | Azure Synapse Analytics | Data warehousing |
| Amazon Neptune | Azure Cosmos DB (Gremlin API) | Graph database |
| Amazon DocumentDB | Azure Cosmos DB (Mongo API) | Document database |
| Amazon Keyspaces | Azure Managed Instance for Apache Cassandra | Managed Cassandra |
| Amazon Timestream | Azure Time Series Insights | Time-series database |
| AWS Database Migration Service | Azure Database Migration Service | DB migration tool |

---

## 🌐 Networking & Content Delivery

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon VPC | Azure Virtual Network (VNet) | Isolated virtual network |
| AWS Direct Connect | Azure ExpressRoute | Dedicated private connection |
| Amazon Route 53 | Azure DNS | DNS management |
| AWS Elastic Load Balancing | Azure Load Balancer / Application Gateway | Load balancing |
| Amazon CloudFront | Azure CDN / Azure Front Door | Content delivery network |
| AWS Transit Gateway | Azure Virtual WAN | Multi-VPC/VNet hub |
| AWS VPN Gateway | Azure VPN Gateway | Site-to-site VPN |
| AWS PrivateLink | Azure Private Link | Private service endpoints |
| Amazon API Gateway | Azure API Management | Managed API gateway |
| AWS Global Accelerator | Azure Front Door | Global traffic routing |

---

## 🔐 Identity & Security

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| AWS IAM | Azure Active Directory (Azure AD) / RBAC | Identity & access management |
| AWS Single Sign-On (SSO) | Azure AD SSO | Single sign-on |
| Amazon Cognito | Azure AD B2C | Customer identity management |
| AWS Secrets Manager | Azure Key Vault | Secrets management |
| AWS KMS | Azure Key Vault (Keys) | Key management |
| AWS Certificate Manager | Azure App Service Certificates | TLS/SSL certificates |
| AWS Shield | Azure DDoS Protection | DDoS protection |
| AWS WAF | Azure Web Application Firewall | Web app firewall |
| Amazon GuardDuty | Microsoft Defender for Cloud | Threat detection |
| AWS Security Hub | Microsoft Sentinel | Security information & event management |
| Amazon Inspector | Microsoft Defender for Servers | Vulnerability assessment |
| AWS Macie | Microsoft Purview | Data sensitivity / discovery |

---

## 📊 Monitoring & Management

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon CloudWatch | Azure Monitor | Monitoring & logging |
| AWS CloudTrail | Azure Activity Log / Microsoft Defender | Audit logs |
| AWS Config | Azure Policy / Azure Resource Graph | Config management & compliance |
| AWS Systems Manager | Azure Automation / Azure Arc | Ops management |
| AWS Trusted Advisor | Azure Advisor | Best practice recommendations |
| AWS Cost Explorer | Azure Cost Management | Cost tracking |
| AWS Budgets | Azure Budgets | Cost budgeting & alerts |
| AWS Health Dashboard | Azure Service Health | Service status / incidents |
| AWS Organizations | Azure Management Groups | Multi-account management |

---

## 🤖 AI & Machine Learning

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon SageMaker | Azure Machine Learning | Full ML platform |
| Amazon Rekognition | Azure Computer Vision | Image & video analysis |
| Amazon Comprehend | Azure Text Analytics | Natural language processing |
| Amazon Polly | Azure Text to Speech | Text-to-speech |
| Amazon Transcribe | Azure Speech to Text | Speech recognition |
| Amazon Translate | Azure Translator | Language translation |
| Amazon Lex | Azure Bot Service | Chatbot builder |
| Amazon Forecast | Azure Cognitive Services (Time Series) | Time-series forecasting |
| Amazon Personalize | Azure Personalizer | Recommendations engine |
| Amazon Textract | Azure Form Recognizer | Document data extraction |
| Amazon Bedrock | Azure OpenAI Service | Foundation models / LLM APIs |
| AWS DeepLens | Azure Percept | Edge ML device |

---

## 📨 Messaging & Integration

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon SQS | Azure Service Bus (Queues) / Azure Queue Storage | Message queuing |
| Amazon SNS | Azure Service Bus (Topics) / Event Grid | Pub/sub messaging |
| Amazon EventBridge | Azure Event Grid | Event routing |
| Amazon Kinesis | Azure Event Hubs | Real-time data streaming |
| AWS Step Functions | Azure Logic Apps / Durable Functions | Workflow orchestration |
| Amazon MQ | Azure Service Bus (Premium) | Managed message broker |
| AWS AppSync | Azure API Management + SignalR | GraphQL & real-time APIs |

---

## ⚙️ Developer Tools & DevOps

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| AWS CodeCommit | Azure Repos | Git source control |
| AWS CodeBuild | Azure Pipelines (Build) | CI build service |
| AWS CodeDeploy | Azure Pipelines (Release) | Deployment automation |
| AWS CodePipeline | Azure DevOps Pipelines | Full CI/CD pipeline |
| AWS CodeArtifact | Azure Artifacts | Package management |
| AWS Cloud9 | Visual Studio Code (cloud) | Cloud IDE |
| AWS CloudFormation | Azure Resource Manager (ARM) / Bicep | Infrastructure as code |
| AWS CDK | Azure Bicep / Pulumi | Higher-level IaC |
| AWS SAM | Azure Functions Core Tools | Serverless app model |
| AWS X-Ray | Azure Application Insights | Distributed tracing |

---

## 📈 Analytics & Big Data

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| Amazon EMR | Azure HDInsight / Azure Databricks | Managed Hadoop/Spark |
| AWS Glue | Azure Data Factory | ETL / data integration |
| Amazon Athena | Azure Synapse Analytics (Serverless SQL) | Serverless SQL query |
| Amazon QuickSight | Microsoft Power BI | Business intelligence |
| AWS Lake Formation | Azure Purview + ADLS | Data lake governance |
| Amazon Kinesis Data Firehose | Azure Event Hubs Capture | Data ingestion/delivery |
| AWS Data Exchange | Azure Data Share | Data marketplace |

---

## 🌍 Hybrid & Edge

| AWS Service | Azure Equivalent | Description |
|---|---|---|
| AWS Outposts | Azure Stack Hub / HCI | On-prem cloud extension |
| AWS Wavelength | Azure Edge Zones | 5G edge computing |
| AWS Local Zones | Azure Edge Zones | Low-latency local compute |
| AWS IoT Core | Azure IoT Hub | IoT device management |
| AWS IoT Greengrass | Azure IoT Edge | Edge IoT compute |
| AWS RoboMaker | Azure Digital Twins | Robotics simulation |

---

> **Note:** Not all services are 1:1 equivalents — some AWS services map to multiple Azure services and vice versa. Always evaluate individual feature sets for your specific use case.
