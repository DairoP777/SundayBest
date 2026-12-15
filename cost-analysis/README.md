# SundayBest — AWS Cost Analysis

## Overview

This cost analysis evaluates two AWS infrastructure approaches
for the SundayBest application:

- Traditional server-based architecture
- Serverless event-driven architecture

The purpose of this case study is to evaluate cloud infrastructure
costs, identify optimization opportunities, and determine the most
cost-efficient architecture for the modeled workload.

All cost estimates were generated using the AWS Pricing Calculator
in the US East (N. Virginia) region.

## Cost Analysis Results

| Metric | Traditional | Serverless |
|---|---:|---:|
| Monthly cost | $308.01 | $38.73 |
| Annual cost | $3,696.12 | $464.76 |
| Upfront cost | $0.00 | $0.00 |

### Potential Cost Savings

- Monthly savings: $269.28
- Annual savings: $3,231.36
- Estimated cost reduction: 87.43%

The serverless architecture provides significant estimated cost
savings under the selected workload and infrastructure assumptions.

## Traditional AWS Architecture

The traditional architecture uses provisioned infrastructure
to support application operations.

AWS services included:

- Amazon EC2
- Amazon RDS MySQL
- Amazon ElastiCache
- Amazon VPC
- Application Load Balancer
- Amazon S3
- Amazon CloudWatch

### Pricing Estimate

![Traditional AWS Architecture](screenshots/traditional-aws-cost-summary.png)

[View detailed PDF estimate](estimates/sundaybest-traditional-aws-estimate.pdf)

[View service cost breakdown](screenshots/traditional-aws-cost-breakdown.png)

## Serverless AWS Architecture

The serverless architecture uses managed and event-driven AWS
services to reduce infrastructure management and provisioned
capacity costs.

AWS services included:

- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- Amazon S3
- Amazon CloudFront
- Amazon EventBridge
- Amazon CloudWatch

### Pricing Estimate

![Serverless AWS Architecture](screenshots/serverless-summary.png)

[View detailed PDF estimate](estimates/sundaybest-serverless-estimate.pdf)

[View service cost breakdown](screenshots/serverless-breakdown.png)

## Detailed Documentation

| Document | Description |
|---|---|
| [Workload Assumptions](workload-assumptions.md) | Infrastructure configurations, workload assumptions, and estimation methodology |
| [Cost Comparison](cost-comparison.md) | Detailed pricing breakdown, architecture trade-offs, savings calculations, and optimization opportunities |
| [PDF Estimates](estimates/) | AWS Pricing Calculator PDF reports |
| [CSV Exports](exports/) | Exported AWS pricing data |
| [Screenshots](screenshots/) | Visual evidence of AWS Pricing Calculator results |

## Key Findings

- Provisioned infrastructure introduces recurring costs even
  during periods of low application activity.
- Serverless services can reduce infrastructure management
  responsibilities and align costs more closely with usage.
- Amazon RDS, Amazon VPC, and Amazon EC2 are the largest cost
  contributors in the traditional architecture.
- Amazon CloudFront and Amazon CloudWatch are the largest cost
  contributors in the serverless architecture.
- Architecture decisions should consider performance, reliability,
  security, scalability, and cost.

## Skills Demonstrated

- AWS infrastructure cost estimation
- Cloud architecture evaluation
- Serverless architecture design
- AWS service selection
- Cloud cost optimization
- FinOps fundamentals
- Technical documentation
- Git and GitHub repository management

## Limitations

These estimates represent modeled infrastructure configurations
rather than actual production billing data.

The architectures differ in storage allocations, database
technologies, and service capabilities. Further workload and
performance validation is required for a fully equivalent comparison.

Applicable AWS free-tier allowances may reduce actual costs.

## Conclusion

Based on the modeled configurations, the serverless architecture
is the preferred approach for SundayBest from a cost-efficiency
perspective.

The estimated infrastructure cost reduction of 87.43% demonstrates
the potential financial benefits of adopting managed and
usage-based cloud services for this scenario.

## Tools Used

- AWS Pricing Calculator
- Git
- GitHub
- macOS Terminal
- Markdown

---

Part of the SundayBest AWS Cloud Architecture Case Study.
