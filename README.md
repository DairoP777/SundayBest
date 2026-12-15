# SundayBest — AWS Cloud Architecture Case Study

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices)
![Architecture](https://img.shields.io/badge/Architecture-Serverless-blue)
![FinOps](https://img.shields.io/badge/FinOps-Cost%20Optimization-green)
![Documentation](https://img.shields.io/badge/Documentation-Markdown-lightgrey)

## Project Overview

SundayBest is an AWS cloud architecture case study focused on
infrastructure design, scalability, serverless computing,
and cloud cost optimization.

This project explores two different approaches to hosting
an application on AWS: a traditional server-based architecture
and a modern serverless architecture.

The goal is to evaluate the benefits and trade-offs of each
approach while identifying a cost-efficient infrastructure
solution.

## Project Objectives

- Design traditional and serverless AWS architectures.
- Evaluate AWS services and their responsibilities.
- Estimate monthly and annual infrastructure costs.
- Identify cloud cost optimization opportunities.
- Evaluate scalability and operational overhead.
- Document architecture decisions and technical findings.

## Traditional AWS Architecture

The traditional architecture relies on provisioned compute,
database, caching, and networking infrastructure.

| AWS Service | Responsibility |
|---|---|
| Amazon EC2 | Application hosting and backend compute |
| Amazon RDS MySQL | Relational database |
| Amazon ElastiCache | In-memory caching |
| Amazon VPC | Network infrastructure |
| Application Load Balancer | Traffic distribution |
| Amazon S3 | Object storage |
| Amazon CloudWatch | Monitoring and logging |

## Serverless AWS Architecture

The serverless architecture uses managed and event-driven
services to reduce infrastructure management responsibilities
and align infrastructure costs more closely with usage.

| AWS Service | Responsibility |
|---|---|
| AWS Lambda | Serverless backend compute |
| Amazon API Gateway | HTTP API management |
| Amazon DynamoDB | NoSQL database |
| Amazon S3 | Object storage |
| Amazon CloudFront | Content delivery |
| Amazon EventBridge | Event-driven communication |
| Amazon CloudWatch | Monitoring and logging |

## AWS Cost Analysis

Both architectures were modeled using the AWS Pricing Calculator
in the US East (N. Virginia) region.

| Cost Metric | Traditional | Serverless |
|---|---:|---:|
| Monthly cost | $308.01 | $38.73 |
| Annual cost | $3,696.12 | $464.76 |
| Upfront cost | $0.00 | $0.00 |

### Key Results

- **87.43% estimated infrastructure cost reduction**
- **$269.28 in potential monthly savings**
- **$3,231.36 in potential annual savings**

### Traditional Architecture Estimate

![Traditional AWS Estimate](cost-analysis/screenshots/traditional-aws-cost-summary.png)

### Serverless Architecture Estimate

![Serverless AWS Estimate](cost-analysis/screenshots/serverless-summary.png)

[Explore the complete AWS cost analysis](cost-analysis/README.md)

## Architecture Decision

Based on the selected infrastructure configurations,
the serverless architecture is the preferred approach
from a cost-efficiency perspective.

The serverless model offers:

- Reduced infrastructure management responsibilities.
- Managed scaling capabilities.
- Usage-based compute pricing.
- Event-driven application integration.
- Reduced dependency on continuously running servers.

However, architecture decisions must also consider application
requirements, database access patterns, security, reliability,
performance, and long-term scalability.

## Repository Structure

    SundayBest/
    ├── README.md
    ├── .gitignore
    └── cost-analysis/
        ├── README.md
        ├── workload-assumptions.md
        ├── cost-comparison.md
        ├── estimates/
        ├── exports/
        └── screenshots/

## Project Documentation

| Resource | Description |
|---|---|
| [Cost Analysis](cost-analysis/README.md) | Complete cost analysis overview |
| [Workload Assumptions](cost-analysis/workload-assumptions.md) | Infrastructure configurations and methodology |
| [Cost Comparison](cost-analysis/cost-comparison.md) | Detailed financial comparison and architecture trade-offs |
| [AWS Pricing Estimates](cost-analysis/estimates/) | PDF pricing reports |
| [CSV Exports](cost-analysis/exports/) | Exported AWS pricing data |
| [Supporting Screenshots](cost-analysis/screenshots/) | Visual evidence of pricing estimates |

## Technical Skills Demonstrated

- AWS cloud architecture planning
- AWS compute, storage, and database service selection
- Cloud networking fundamentals
- Serverless architecture design
- Event-driven architecture fundamentals
- Cloud infrastructure cost estimation
- FinOps and cost optimization fundamentals
- Technical documentation
- Git and GitHub version control

## Tools and Technologies

- Amazon Web Services (AWS)
- AWS Pricing Calculator
- Git
- GitHub
- macOS Terminal
- Markdown

## Project Status

- [x] Traditional AWS architecture planning
- [x] Serverless AWS architecture planning
- [x] AWS infrastructure cost estimation
- [x] Cost comparison and optimization analysis
- [x] Technical documentation
- [ ] Architecture diagrams
- [ ] Infrastructure deployment
- [ ] Infrastructure as Code
- [ ] Application testing and monitoring

## Limitations

This project represents an architecture design and cost modeling
case study, not a deployed production environment.

The estimated cost savings are based on selected configurations.
Differences in storage allocations, database technologies,
service capabilities, and applicable free-tier allowances
may affect the results.

Further workload and performance validation is required before
making production architecture decisions.

## Author

**Dairo Porras**

Aspiring Cloud Engineer focused on AWS, cloud infrastructure,
serverless technologies, and cloud cost optimization.

---

This project is part of my hands-on cloud engineering
learning journey.# SundayBest
AWS cloud architecture design, serverless infrastructure, and cost optimization case study.
