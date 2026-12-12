# AWS – Amazon Web Services

## 1. AWS Kya Hai?

**AWS (Amazon Web Services)** Amazon ka Cloud Computing Platform hai jo developers aur companies ko internet ke zariye computing resources provide karta hai.

AWS ki madad se hum apni applications, websites, databases aur backend services ko apne local computer ke bajaye cloud servers par host kar sakte hain.

Normally agar hum apni application host karna chahein to humein physical server purchase karna hota hai. Lekin AWS mein hum zaroorat ke mutabiq virtual servers aur doosri services use kar sakte hain.

### AWS Se Kya Kar Sakte Hain?

- Websites aur web applications host karna.
- Backend APIs deploy karna.
- Databases manage karna.
- Images, videos aur documents store karna.
- Applications ko scale karna.
- Serverless applications build karna.
- Application backups manage karna.
- AI aur Machine Learning services use karna.
- Monitoring aur logging karna.
- Global users ko fast content deliver karna.

### Example

Suppose humne React aur Node.js se ek application banayi hai.

Is application ko AWS par kuch is tarah deploy kar sakte hain:

```text
React / Next.js Frontend
          |
          v
      CloudFront
          |
          v
       S3 Bucket

Node.js / Hono Backend
          |
          v
      EC2 Server
          |
          v
      PostgreSQL
          |
          v
        RDS
```

---

# 2. Cloud Computing Kya Hai?

Cloud Computing ka matlab hai internet ke zariye computing resources use karna.

In resources mein shamil hain:

- Servers
- Storage
- Databases
- Networking
- Security
- Computing Power
- Monitoring

### Traditional Hosting vs Cloud Computing

| Traditional Hosting | Cloud Computing |
|---|---|
| Physical server purchase karna | Cloud server rent karna |
| Hardware khud manage karna | Provider infrastructure manage karta hai |
| Scaling difficult ho sakti hai | Easily scale kar sakte hain |
| Initial cost zyada ho sakti hai | Usage-based pricing available hai |
| Hardware maintenance khud | AWS infrastructure maintain karta hai |

---

# 3. AWS Global Infrastructure

AWS ka infrastructure duniya ke different regions mein available hai.

Is infrastructure ke important components hain:

## 3.1 Regions

Region ek geographical area hota hai jahan AWS apne data centers operate karta hai.

Examples:

- US East (N. Virginia)
- US West (Oregon)
- Europe (Ireland)
- Asia Pacific (Mumbai)
- Asia Pacific (Singapore)

Region select karte waqt consider karein:

- Users ki geographical location.
- Service availability.
- Data residency requirements.
- Pricing.
- Latency.

## 3.2 Availability Zones (AZs)

Har AWS Region mein multiple Availability Zones hoti hain.

Availability Zone ek isolated infrastructure location hoti hai.

Agar ek Availability Zone mein problem aa jaye to doosri Availability Zone application ko available rakhne mein help kar sakti hai.

```text
AWS Region
    |
    |--- Availability Zone A
    |        |
    |        |--- Server
    |        |--- Database
    |
    |--- Availability Zone B
    |        |
    |        |--- Server
    |        |--- Database
    |
    |--- Availability Zone C
             |
             |--- Server
```

## 3.3 Edge Locations

Edge Locations users ko content quickly deliver karne mein help karti hain.

AWS CloudFront in locations ka use karke images, videos aur static files ko users ke qareeb serve kar sakta hai.

---

# 4. Important AWS Services

AWS mein bohat sari services hain. Full-stack developers ke liye kuch important services ye hain:

| Service | Purpose |
|---|---|
| EC2 | Virtual Servers |
| S3 | File Storage |
| RDS | Managed Relational Database |
| DynamoDB | NoSQL Database |
| Lambda | Serverless Computing |
| IAM | Identity and Access Management |
| VPC | Private Networking |
| CloudFront | CDN |
| Route 53 | DNS Management |
| API Gateway | API Management |
| ECS | Container Management |
| EKS | Kubernetes Management |
| CloudWatch | Monitoring |
| SQS | Message Queue |
| SNS | Notifications |
| Secrets Manager | Secret Management |
| Certificate Manager | SSL/TLS Certificates |
| Elastic Load Balancing | Traffic Distribution |
| Auto Scaling | Automatic Scaling |

---

# 5. AWS EC2 – Elastic Compute Cloud

## EC2 Kya Hai?

EC2 AWS ki virtual server service hai.

Iski madad se hum cloud mein Linux ya Windows server create kar sakte hain.

EC2 par hum apna backend, frontend, database ya doosri applications run kar sakte hain.

### EC2 Use Cases

- Node.js backend hosting.
- Hono.js API deployment.
- Next.js application hosting.
- Docker containers run karna.
- Background workers run karna.
- Custom server configurations.

### EC2 Instance Create Karne Ka Process

1. AWS Console open karein.
2. EC2 service select karein.
3. Launch Instance par click karein.
4. Instance ka naam enter karein.
5. Operating System select karein.
6. Instance type select karein.
7. Key Pair create karein.
8. Security Group configure karein.
9. Storage configure karein.
10. Launch Instance par click karein.

### Important EC2 Concepts

**AMI (Amazon Machine Image)**

AMI ek template hota hai jisme operating system aur required configurations hoti hain.

Examples:

- Ubuntu
- Amazon Linux
- Windows Server

**Instance Type**

Instance type server ki CPU, RAM aur networking capacity define karta hai.

**Key Pair**

EC2 server ke saath secure SSH connection establish karne ke liye key pair use hota hai.

**Security Group**

Security Group virtual firewall ki tarah kaam karta hai.

Example:

```text
Port 22  -> SSH
Port 80  -> HTTP
Port 443 -> HTTPS
Port 3000 -> Node.js Application
```

Production mein SSH access ko trusted IP addresses tak restrict karna chahiye.

### EC2 Server Se Connect Karna

```bash
chmod 400 my-key.pem
```

```bash
ssh -i my-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

### Server Update Karna

Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
```

### Node.js Install Karna

```bash
sudo apt install nodejs npm -y
```

Version check:

```bash
node -v
npm -v
```

### Application Deploy Karna

```bash
git clone YOUR_REPOSITORY_URL

cd your-project

npm install

npm run build

npm start
```

Production mein application ko process manager, reverse proxy aur HTTPS ke saath configure karna chahiye.

---

# 6. AWS S3 – Simple Storage Service

## S3 Kya Hai?

Amazon S3 ek object storage service hai.

Iska use files ko cloud mein store karne ke liye hota hai.

Examples:

- Images
- Videos
- PDFs
- Documents
- Backups
- Application uploads
- Static website files

### S3 Bucket Kya Hai?

Bucket ek container hota hai jisme objects store kiye jate hain.

```text
AWS S3
   |
   |--- users/
   |      |
   |      |--- profile-1.png
   |      |--- profile-2.png
   |
   |--- documents/
   |      |
   |      |--- invoice.pdf
   |
   |--- products/
          |
          |--- product-1.jpg
```

### S3 Bucket Create Karna

1. AWS Console open karein.
2. S3 service select karein.
3. Create Bucket par click karein.
4. Unique bucket name enter karein.
5. Region select karein.
6. Public Access Block settings configure karein.
7. Create Bucket par click karein.

Private files ke liye bucket ko public access se protected rakhna behtar hai.

### Node.js Mein S3 Use Karna

AWS SDK install karein:

```bash
npm install @aws-sdk/client-s3
```

Environment variables:

```env
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key

AWS_S3_BUCKET=my-app-bucket
```

S3 Client:

```typescript
import { S3Client } from "@aws-sdk/client-s3";

export const s3 = new S3Client({
  region: process.env.AWS_REGION,
});
```

File Upload:

```typescript
import {
  PutObjectCommand,
} from "@aws-sdk/client-s3";

import { s3 } from "./s3";

async function uploadFile(
  file: Buffer,
  fileName: string
) {
  const command = new PutObjectCommand({
    Bucket: process.env.AWS_S3_BUCKET,
    Key: `uploads/${fileName}`,
    Body: file,
    ContentType: "image/png",
  });

  await s3.send(command);

  return fileName;
}
```

File Delete:

```typescript
import {
  DeleteObjectCommand,
} from "@aws-sdk/client-s3";

await s3.send(
  new DeleteObjectCommand({
    Bucket: process.env.AWS_S3_BUCKET,
    Key: "uploads/image.png",
  })
);
```

### Important S3 Features

- Versioning
- Lifecycle Rules
- Encryption
- Replication
- Storage Classes
- Access Policies
- Multipart Uploads
- Static Website Hosting

---

# 7. AWS RDS – Relational Database Service

## RDS Kya Hai?

Amazon RDS ek managed relational database service hai.

Iski madad se hum relational databases ko AWS par host kar sakte hain.

Supported database engines mein shamil hain:

- PostgreSQL
- MySQL
- MariaDB
- Oracle
- Microsoft SQL Server

### RDS Ka Faida

Agar hum manually EC2 par PostgreSQL install karte hain to database maintenance ki zimmedari bhi hamari hoti hai.

RDS mein AWS infrastructure management ke kai tasks handle karta hai.

### RDS Create Karna

1. AWS Console open karein.
2. RDS service select karein.
3. Create Database par click karein.
4. Database engine select karein.
5. Database version select karein.
6. Instance configuration select karein.
7. Database credentials set karein.
8. VPC aur Security Group configure karein.
9. Database create karein.

### PostgreSQL Connection

Environment variable:

```env
DATABASE_URL="postgresql://username:password@host:5432/database"
```

Node.js example:

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: {
    rejectUnauthorized: true,
  },
});

export default pool;
```

TLS configuration ko apne RDS certificate aur deployment environment ke mutabiq configure karein.

### RDS Important Features

- Automated Backups
- Database Snapshots
- Multi-AZ Deployment
- Read Replicas
- Monitoring
- Encryption
- Automatic Software Maintenance

**Note:** RDS database ko public internet par expose karne ke bajaye private networking use karna behtar hai.

---

# 8. AWS DynamoDB – NoSQL Database

## DynamoDB Kya Hai?

DynamoDB AWS ki fully managed NoSQL database service hai.

Ye key-value aur document data models support karti hai.

Iska use high-performance applications mein hota hai.

### Example Data

```json
{
  "userId": "user_101",
  "name": "Hassan",
  "email": "hassan@example.com",
  "role": "developer"
}
```

### DynamoDB Concepts

**Table:** Data store karne ka container.

**Partition Key:** Record identify aur distribute karne ke liye primary key component.

**Sort Key:** Partition ke andar records ko organize karne ke liye optional key.

**GSI (Global Secondary Index):** Alternative attributes ke zariye queries perform karne ke liye index.

**TTL (Time To Live):** Expiring records ko automatically remove karne ke liye configuration.

### Node.js SDK

```bash
npm install @aws-sdk/client-dynamodb
```

Example:

```typescript
import {
  DynamoDBClient,
  PutItemCommand,
} from "@aws-sdk/client-dynamodb";

const client = new DynamoDBClient({
  region: "us-east-1",
});

await client.send(
  new PutItemCommand({
    TableName: "Users",
    Item: {
      userId: { S: "user_101" },
      name: { S: "Hassan" },
    },
  })
);
```

---

# 9. AWS Lambda – Serverless Computing

## Lambda Kya Hai?

AWS Lambda ek serverless compute service hai.

Is mein hum apna code functions ki form mein deploy karte hain.

AWS automatically required compute infrastructure manage karta hai.

Humein traditional server ko continuously manage karne ki zaroorat nahi hoti.

### Lambda Use Cases

- Image processing.
- Background jobs.
- Email notifications.
- Scheduled tasks.
- API endpoints.
- File upload processing.
- Event-driven applications.

### Lambda Function Example

```typescript
export const handler = async (event: any) => {
  return {
    statusCode: 200,
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      message: "Hello from AWS Lambda",
    }),
  };
};
```

### Lambda Kaise Work Karta Hai?

```text
User Request
     |
     v
API Gateway
     |
     v
AWS Lambda
     |
     v
Database
     |
     v
Response
```

### Important Concepts

- Function
- Runtime
- Handler
- Execution Role
- Environment Variables
- Layers
- Timeout
- Memory
- Concurrency
- Triggers

Lambda ke saath API Gateway, S3 aur DynamoDB integrate kiye ja sakte hain.

---

# 10. AWS IAM – Identity and Access Management

## IAM Kya Hai?

IAM AWS ki security service hai jo control karti hai ke kaun AWS resources access kar sakta hai aur kya actions perform kar sakta hai.

### IAM Components

**Users:** Kisi individual ya application identity ke liye.

**Groups:** Multiple IAM users ko organize karne ke liye.

**Roles:** Temporary permissions provide karne ke liye.

**Policies:** Permissions define karti hain.

### IAM Policy Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::my-app-bucket/*"
      ]
    }
  ]
}
```

Ye policy specified bucket se objects read karne ki permission deti hai.

### Best Security Practices

- Root account ko daily development ke liye use na karein.
- MFA enable karein.
- Least Privilege Principle follow karein.
- Access Keys ko GitHub par upload na karein.
- IAM Roles use karein.
- Unused credentials rotate ya revoke karein.

---

# 11. AWS VPC – Virtual Private Cloud

## VPC Kya Hai?

VPC AWS ke andar ek logically isolated virtual network hota hai.

Is mein hum apne servers, databases aur networking resources ko organize kar sakte hain.

### VPC Components

**Subnet:** VPC ka network segment.

**Public Subnet:** Internet Gateway ke through internet connectivity rakh sakta hai.

**Private Subnet:** Direct public internet access ke baghair private resources host karne ke liye.

**Internet Gateway:** VPC ko internet connectivity provide karta hai.

**NAT Gateway:** Private subnet ke resources ko outbound internet access provide kar sakta hai.

**Route Table:** Network traffic ke routes define karti hai.

**Network ACL:** Subnet-level traffic control provide karti hai.

### Architecture

```text
                 Internet
                    |
                    v
             Internet Gateway
                    |
                    v
                   VPC
                    |
          ---------------------
          |                   |
          v                   v
     Public Subnet       Private Subnet
          |                   |
          v                   v
       EC2 Server          RDS Database
          |
          v
     Application
```

---

# 12. AWS CloudFront – Content Delivery Network

## CloudFront Kya Hai?

CloudFront AWS ki CDN service hai.

CDN ka purpose users ko content geographically close locations se deliver karna hai.

### Example

Agar hamari application Pakistan mein hosted hai aur user USA se access kar raha hai to CloudFront cached content ko USA ke qareeb Edge Location se serve kar sakta hai.

### CloudFront Use Cases

- Images delivery.
- Videos delivery.
- Static websites.
- CSS and JavaScript files.
- API caching.
- Global content delivery.

### Architecture

```text
             User
               |
               v
          CloudFront
               |
       ----------------
       |              |
       v              v
    S3 Bucket      Origin Server
```

### Important Concepts

- Distribution
- Origin
- Cache Behavior
- Edge Location
- TTL
- Cache Invalidation
- Origin Access Control (OAC)
- SSL/TLS

---

# 13. AWS Route 53 – DNS Management

## Route 53 Kya Hai?

Route 53 AWS ki DNS service hai.

DNS domain name ko IP address ya doosre configured destinations ke saath resolve karne mein help karta hai.

Example:

```text
example.com
     |
     v
Route 53
     |
     v
Application Server
```

### Important Features

- Domain Registration
- DNS Records
- Health Checks
- Routing Policies
- Domain Management

### DNS Record Types

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Another domain name |
| MX | Email servers |
| TXT | Text verification |
| NS | Name servers |
| Alias | AWS resource mapping |

---

# 14. AWS API Gateway

## API Gateway Kya Hai?

API Gateway ek managed service hai jo APIs create, publish, secure aur manage karne ke liye use hoti hai.

Isay Lambda functions ke saath integrate kiya ja sakta hai.

### Example Architecture

```text
Frontend Application
        |
        v
    API Gateway
        |
        v
    AWS Lambda
        |
        v
    DynamoDB
```

### API Gateway Features

- HTTP APIs
- REST APIs
- WebSocket APIs
- Authentication
- Authorization
- Throttling
- Request Validation
- Monitoring

---

# 15. AWS ECS – Elastic Container Service

## ECS Kya Hai?

ECS AWS ki container orchestration service hai.

Iski madad se Docker containers deploy aur manage kiye ja sakte hain.

### ECS Components

**Cluster:** Container workloads ka logical group.

**Task Definition:** Container configuration define karti hai.

**Task:** Task Definition ka running instance.

**Service:** Tasks ki desired quantity maintain karti hai.

**Fargate:** Serverless compute option jahan underlying servers manage karne ki zaroorat nahi hoti.

### Example

```text
AWS ECS Cluster
       |
       v
   ECS Service
       |
       v
   Task Definition
       |
       v
   Docker Container
       |
       v
   Node.js API
```

### ECS Use Cases

- Dockerized Node.js APIs.
- Microservices.
- Background workers.
- Containerized applications.

---

# 16. AWS EKS – Elastic Kubernetes Service

## EKS Kya Hai?

EKS AWS ki managed Kubernetes service hai.

Iska use Kubernetes clusters create aur manage karne ke liye hota hai.

Agar hum microservices architecture build kar rahe hain aur Kubernetes use karna chahte hain to EKS ek option hai.

### Important Concepts

- Cluster
- Node Group
- Pod
- Deployment
- Service
- Namespace
- ConfigMap
- Secret
- Ingress

### Architecture

```text
        AWS EKS Cluster
               |
       -----------------
       |       |       |
       v       v       v
      Pod     Pod     Pod
       |       |       |
       v       v       v
    API 1   API 2   Worker
```

EKS use karne se pehle Kubernetes aur container networking ki basic understanding honi chahiye.

---

# 17. AWS Elastic Load Balancing (ELB)

## Load Balancer Kya Hai?

Load Balancer incoming traffic ko multiple servers ke darmiyan distribute karta hai.

Is se application ki availability aur scalability improve ho sakti hai.

### Example

```text
           Users
             |
             v
       Load Balancer
             |
      -----------------
      |       |       |
      v       v       v
    EC2-1   EC2-2   EC2-3
```

### Types

- Application Load Balancer (ALB)
- Network Load Balancer (NLB)
- Gateway Load Balancer (GWLB)

ALB HTTP/HTTPS applications ke liye commonly use hota hai.

---

# 18. AWS Auto Scaling

## Auto Scaling Kya Hai?

Auto Scaling application ki demand ke mutabiq compute capacity automatically increase ya decrease karne mein help karta hai.

### Example

Agar normal traffic mein 2 EC2 instances sufficient hain aur traffic increase hone par 5 instances ki zaroorat hai to configured scaling policies additional instances launch kar sakti hain.

```text
Normal Traffic
      |
      v
  2 Instances

High Traffic
      |
      v
  5 Instances

Low Traffic
      |
      v
  2 Instances
```

Is se availability improve ho sakti hai aur unnecessary compute costs reduce ho sakti hain.

---

# 19. AWS CloudWatch – Monitoring and Logging

## CloudWatch Kya Hai?

CloudWatch AWS resources aur applications ko monitor karne ke liye use hota hai.

### CloudWatch Features

- Metrics
- Logs
- Alarms
- Dashboards
- Events
- Application Monitoring

### Example Metrics

EC2 ke liye:

- CPU Utilization
- Network In
- Network Out
- Disk Metrics (additional configuration may be required)

### CloudWatch Alarm Example

Agar CPU utilization specified threshold se zyada ho jaye to alarm trigger ho sakta hai.

```text
EC2 Instance
     |
     v
CloudWatch
     |
     v
CPU Metric
     |
     v
Alarm
     |
     v
Notification
```

---

# 20. AWS SQS – Simple Queue Service

## SQS Kya Hai?

SQS ek managed message queuing service hai.

Iska use different application services ke darmiyan asynchronous communication ke liye hota hai.

### Example

Suppose user order place karta hai.

Order API ko email send karne ka wait nahi karna chahiye.

Is liye order event queue mein send kar sakte hain.

```text
User
 |
 v
Order API
 |
 v
SQS Queue
 |
 v
Background Worker
 |
 v
Email Service
```

### Important Concepts

- Standard Queue
- FIFO Queue
- Visibility Timeout
- Dead-Letter Queue
- Message Retention
- Long Polling

---

# 21. AWS SNS – Simple Notification Service

## SNS Kya Hai?

SNS ek publish/subscribe messaging service hai.

Iska use multiple subscribers ko notifications deliver karne ke liye hota hai.

### Example

```text
         Application
              |
              v
           SNS Topic
          /    |    \
         v     v     v
       Email  SMS  SQS
```

### SNS Use Cases

- Email notifications.
- SMS notifications.
- Application events.
- System alerts.
- Event-driven architecture.

### SQS vs SNS

| SQS | SNS |
|---|---|
| Message Queue | Pub/Sub Messaging |
| Consumer messages pull karta hai | Subscribers ko messages push hote hain |
| Message processing | Message distribution |
| Worker systems | Notification systems |

---

# 22. AWS Secrets Manager

## Secrets Manager Kya Hai?

AWS Secrets Manager sensitive credentials ko securely store aur retrieve karne ke liye use hota hai.

Examples:

- Database passwords
- API keys
- Third-party credentials
- Application secrets

### Example Secret

```json
{
  "username": "admin",
  "password": "strong-password",
  "host": "database.example.com"
}
```

Application ko credentials source code mein hardcode karne ke bajaye securely retrieve karne chahiye.

Secrets Manager rotation bhi support karta hai for supported configurations.

---

# 23. AWS Certificate Manager (ACM)

## ACM Kya Hai?

AWS Certificate Manager SSL/TLS certificates ko provision aur manage karne mein help karta hai.

Iska use HTTPS enable karne ke liye hota hai.

### Example

```text
https://example.com
```

ACM certificates ko supported AWS services, jaise CloudFront aur Elastic Load Balancing, ke saath integrate kiya ja sakta hai.

---

# 24. AWS CloudFormation – Infrastructure as Code

## CloudFormation Kya Hai?

CloudFormation Infrastructure as Code (IaC) service hai.

Iski madad se AWS infrastructure ko templates ke zariye define aur deploy kar sakte hain.

### Example YAML Template

```yaml
AWSTemplateFormatVersion: "2010-09-09"

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-example-app-bucket
```

Is template ke zariye S3 bucket create ki ja sakti hai, agar bucket name globally unique ho.

### Benefits

- Repeatable infrastructure.
- Version control.
- Automated deployment.
- Consistent environments.
- Infrastructure management.

---

# 25. AWS CDK – Cloud Development Kit

## AWS CDK Kya Hai?

AWS CDK developers ko familiar programming languages use karke AWS infrastructure define karne deta hai.

Supported languages mein TypeScript, JavaScript, Python, Java, C# aur Go shamil hain.

### TypeScript Example

```typescript
import * as cdk from "aws-cdk-lib";
import * as s3 from "aws-cdk-lib/aws-s3";

const app = new cdk.App();

const stack = new cdk.Stack(app, "MyStack");

new s3.Bucket(stack, "MyBucket", {
  versioned: true,
  encryption: s3.BucketEncryption.S3_MANAGED,
});
```

CDK infrastructure definitions ko CloudFormation templates mein synthesize karta hai.

---

# 26. AWS CLI – Command Line Interface

## AWS CLI Kya Hai?

AWS CLI ek command-line tool hai jo terminal se AWS resources manage karne ke liye use hota hai.

### Installation

Official installation guide:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

### Version Check

```bash
aws --version
```

### Configuration

```bash
aws configure
```

Ye credentials aur default region configure karne ka ek tareeqa hai.

Production workloads mein IAM Roles ya doosre supported temporary credential mechanisms ko preference dein.

### S3 Buckets List

```bash
aws s3 ls
```

### S3 File Upload

```bash
aws s3 cp image.png s3://my-bucket/
```

### EC2 Instances List

```bash
aws ec2 describe-instances
```

### Current AWS Identity

```bash
aws sts get-caller-identity
```

---

# 27. AWS SDK for JavaScript

## AWS SDK Kya Hai?

AWS SDK application code se AWS services access karne ke liye libraries provide karta hai.

Node.js aur TypeScript applications mein AWS SDK v3 commonly use hota hai.

### Install S3 SDK

```bash
npm install @aws-sdk/client-s3
```

### Install DynamoDB SDK

```bash
npm install @aws-sdk/client-dynamodb
```

### Install Secrets Manager SDK

```bash
npm install @aws-sdk/client-secrets-manager
```

### Example Project Structure

```text
src/
│
├── config/
│   └── aws.ts
│
├── services/
│   ├── s3.service.ts
│   ├── dynamodb.service.ts
│   └── secrets.service.ts
│
├── controllers/
│
├── routes/
│
└── server.ts
```

AWS-related logic ko separate services mein rakhna maintainability improve karta hai.

---

# 28. AWS IAM Roles for Applications

Application ko AWS services access karne ke liye credentials ki zaroorat hoti hai.

Lekin production mein access keys ko code mein hardcode nahi karna chahiye.

### Recommended Approach

- EC2 ke liye IAM Instance Profile.
- ECS ke liye Task Role.
- Lambda ke liye Execution Role.
- EKS workloads ke liye supported workload identity mechanisms.

### Example

Agar Node.js application EC2 par run ho rahi hai aur S3 access chahiye to EC2 instance ke saath suitable IAM Role attach karein.

AWS SDK automatically supported credential providers ke zariye role credentials retrieve kar sakta hai.

---

# 29. AWS Deployment Architecture for Full-Stack Application

Suppose hum React/Next.js frontend aur Node.js backend develop kar rahe hain.

Production architecture kuch is tarah ho sakti hai:

```text
                    Users
                      |
                      v
                  Route 53
                      |
                      v
                  CloudFront
                      |
              ------------------
              |                |
              v                v
          S3 Frontend       API Gateway
                               |
                               v
                         Application
                               |
                     ------------------
                     |                |
                     v                v
                    RDS              S3
                 PostgreSQL       Uploads
```

Agar backend EC2 par deploy karna ho:

```text
                    Users
                      |
                      v
                  Route 53
                      |
                      v
                  CloudFront
                      |
                      v
                Load Balancer
                      |
             -------------------
             |                 |
             v                 v
           EC2-1              EC2-2
             |                 |
             -------------------
                      |
                      v
                 PostgreSQL
                    RDS
                      |
                      v
                  S3 Bucket
```

---

# 30. AWS Security Best Practices

Cloud infrastructure secure rakhna bohat important hai.

### Important Practices

1. Root account par MFA enable karein.
2. IAM Least Privilege follow karein.
3. AWS credentials GitHub par upload na karein.
4. Secrets Manager ya Parameter Store use karein.
5. S3 buckets ko unnecessarily public na karein.
6. Database ko private subnet mein rakhein.
7. Security Groups mein unnecessary ports open na karein.
8. HTTPS use karein.
9. CloudWatch monitoring enable karein.
10. Regular backups configure karein.
11. CloudTrail se account activity monitor karein.
12. AWS Budgets aur billing alerts configure karein.

---

# 31. AWS Pricing and Cost Management

AWS ki bohat si services pay-as-you-go model par operate karti hain.

Lekin iska matlab ye nahi ke har service automatically free hai.

### Common Pricing Models

**On-Demand:** Jitna resource use karein uske mutabiq payment.

**Reserved Instances / Savings Plans:** Eligible compute usage ke liye commitment-based savings.

**Spot Instances:** Available spare compute capacity discounted rates par, interruption ke possibility ke saath.

**Free Tier:** Eligible services aur accounts ke liye limited free usage offers. Eligibility aur limits check karna zaroori hai.

### Cost Management Services

- AWS Billing
- AWS Budgets
- Cost Explorer
- Cost and Usage Reports

### Cost Saving Tips

- Unused EC2 instances stop ya terminate karein.
- Unused EBS volumes aur snapshots review karein.
- S3 Lifecycle Policies use karein.
- Database instance size optimize karein.
- CloudWatch log retention configure karein.
- Data transfer costs monitor karein.
- NAT Gateway usage monitor karein.
- Billing alerts configure karein.

**Important:** EC2 instance stop karne ke baad bhi EBS storage aur kuch associated resources ke charges aa sakte hain.

---

# 32. AWS vs Azure vs Google Cloud

| Feature | AWS | Azure | Google Cloud |
|---|---|---|---|
| Provider | Amazon | Microsoft | Google |
| Virtual Servers | EC2 | Virtual Machines | Compute Engine |
| Object Storage | S3 | Blob Storage | Cloud Storage |
| Managed SQL | RDS | Azure SQL | Cloud SQL |
| Serverless | Lambda | Azure Functions | Cloud Run Functions |
| Kubernetes | EKS | AKS | GKE |
| CDN | CloudFront | Azure CDN | Cloud CDN |
| IAM | AWS IAM | Microsoft Entra ID / Azure RBAC | Cloud IAM |

Teeno platforms powerful hain. Selection application requirements, existing ecosystem, pricing aur team expertise par depend karta hai.

---

# 33. AWS Learning Roadmap

AWS ko step-by-step learn karne ke liye ye roadmap follow karein:

## Beginner Level

1. Cloud Computing Fundamentals.
2. AWS Global Infrastructure.
3. AWS Console.
4. IAM.
5. EC2.
6. S3.
7. AWS CLI.

## Intermediate Level

1. VPC.
2. Security Groups.
3. RDS.
4. DynamoDB.
5. CloudFront.
6. Route 53.
7. Load Balancer.
8. Auto Scaling.
9. CloudWatch.

## Advanced Level

1. Lambda.
2. API Gateway.
3. ECS.
4. EKS.
5. SQS.
6. SNS.
7. Secrets Manager.
8. CloudFormation.
9. AWS CDK.
10. CI/CD Pipelines.
11. High Availability.
12. Disaster Recovery.
13. Cost Optimization.

---

# 34. AWS Practical Projects

AWS seekhne ke liye ye projects build karein:

### Project 1: Static Website Hosting

Technologies:

- HTML
- CSS
- JavaScript
- S3
- CloudFront
- Route 53

Goal: Static website AWS par deploy karna.

### Project 2: Node.js Backend Deployment

Technologies:

- Node.js
- Express.js / Hono.js
- EC2
- Nginx
- PM2
- Route 53

Goal: REST API ko AWS EC2 par deploy karna.

### Project 3: File Upload System

Technologies:

- React
- Node.js
- AWS S3
- IAM
- AWS SDK

Goal: Users ko images aur documents upload karne ki facility dena.

### Project 4: Full-Stack Application

Technologies:

- Next.js
- Node.js
- PostgreSQL
- EC2
- RDS
- S3
- CloudFront

Goal: Complete production-style application deploy karna.

### Project 5: Serverless API

Technologies:

- API Gateway
- AWS Lambda
- DynamoDB
- IAM

Goal: Serverless REST API build karna.

### Project 6: Docker Application Deployment

Technologies:

- Docker
- Amazon ECR
- ECS
- Fargate
- CloudWatch

Goal: Containerized application AWS par deploy karna.

---

# 35. Important AWS Documentation

Official AWS resources:

- AWS Official Website: https://aws.amazon.com/
- AWS Documentation: https://docs.aws.amazon.com/
- AWS Free Tier: https://aws.amazon.com/free/
- AWS Console: https://console.aws.amazon.com/
- AWS EC2: https://docs.aws.amazon.com/ec2/
- AWS S3: https://docs.aws.amazon.com/s3/
- AWS RDS: https://docs.aws.amazon.com/rds/
- AWS Lambda: https://docs.aws.amazon.com/lambda/
- AWS IAM: https://docs.aws.amazon.com/iam/
- AWS VPC: https://docs.aws.amazon.com/vpc/
- AWS CloudFront: https://docs.aws.amazon.com/cloudfront/
- AWS CLI: https://docs.aws.amazon.com/cli/
- AWS SDK for JavaScript: https://docs.aws.amazon.com/sdk-for-javascript/

---

# Conclusion

AWS ek powerful Cloud Computing Platform hai jo developers ko applications build, deploy, scale aur secure karne ke liye different services provide karta hai.

Full-stack developer ke liye sab se pehle IAM, EC2, S3, RDS, VPC, CloudFront, Route 53 aur CloudWatch seekhna useful hai. Iske baad Lambda, ECS, EKS aur Infrastructure as Code explore karein.

**Recommended Learning Order:**

```text
Cloud Computing
      |
      v
     IAM
      |
      v
     EC2
      |
      v
      S3
      |
      v
     RDS
      |
      v
     VPC
      |
      v
  CloudFront
      |
      v
  Route 53
      |
      v
  CloudWatch
      |
      v
 Lambda / ECS / EKS
      |
      v
Production Deployment
```