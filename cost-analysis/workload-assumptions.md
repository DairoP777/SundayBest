# SundayBest — Workload Assumptions

## 1. Project Overview

SundayBest is a cloud architecture case study comparing a traditional
server-based AWS architecture with a serverless AWS architecture.

The objective is to evaluate infrastructure costs, scalability,
operational complexity, and cost optimization opportunities.

## 2. General Assumptions

- AWS Region: US East (N. Virginia) — us-east-1
- Pricing model: On-Demand and usage-based pricing
- Estimation period: 12 months
- Currency: USD
- No upfront infrastructure payments
- Estimates generated using the AWS Pricing Calculator
- Taxes are not included

## 3. Traditional Architecture

The traditional architecture relies on provisioned infrastructure
to support application operations.

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Application hosting and backend compute |
| Amazon RDS MySQL | Relational database |
| Amazon ElastiCache | In-memory caching |
| Amazon VPC | Networking and connectivity |
| Application Load Balancer | Traffic distribution |
| Amazon S3 | Object storage |
| Amazon CloudWatch | Monitoring and logging |

### Infrastructure Assumptions

- Provisioned application servers
- Provisioned relational database
- Dedicated caching infrastructure
- One Application Load Balancer
- Four in-use public IPv4 addresses
- 20 GB of RDS storage per instance
- 10 GB of S3 Standard storage

## 4. Serverless Architecture

The serverless architecture uses managed, event-driven AWS services
to reduce infrastructure management and provisioned capacity costs.

| AWS Service | Purpose |
|---|---|
| AWS Lambda | Serverless backend compute |
| Amazon API Gateway | HTTP API management |
| Amazon DynamoDB | Managed NoSQL database |
| Amazon S3 | Object storage |
| Amazon CloudFront | Content delivery |
| Amazon EventBridge | Event-driven communication |
| Amazon CloudWatch | Monitoring and logging |

### Workload Assumptions

- Usage-based backend execution
- HTTP API requests
- DynamoDB Standard table class
- Average DynamoDB item size of 1 KB
- 50 GB of S3 Standard storage
- 200 GB of CloudFront internet data transfer per month entered in the calculator
- EventBridge payload size of 1 KB
- Centralized monitoring and logging

## 5. Pricing Considerations and Limitations

- Actual AWS costs depend on application usage.
- Traffic and resource consumption may fluctuate.
- Free-tier allowances may reduce actual costs.
- CloudFront free-tier allowances require manual consideration
  in the pricing calculator.
- The architectures use different storage and service configurations.
- The estimates represent modeled scenarios rather than measured
  production workloads.
- Additional workload validation is required to establish a fully
  equivalent cost comparison.

## 6. Estimation Methodology

Both architectures were modeled using the AWS Pricing Calculator.
Individual service estimates were combined to calculate monthly
and annual infrastructure costs.

PDF estimates, CSV exports, and screenshots are included in this
repository to provide supporting evidence and pricing transparency.
