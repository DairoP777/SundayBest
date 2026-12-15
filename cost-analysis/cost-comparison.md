# SundayBest — AWS Architecture Cost Comparison

## 1. Objective

The objective of this analysis is to compare the estimated
infrastructure costs of a traditional server-based AWS architecture
and a serverless AWS architecture for SundayBest.

The analysis evaluates cost efficiency, scalability, operational
overhead, and infrastructure management requirements.

## 2. Traditional Architecture Cost Breakdown

| AWS Service | Monthly Cost |
|---|---:|
| Amazon VPC | $81.20 |
| Amazon ElastiCache | $37.38 |
| Amazon RDS MySQL | $98.77 |
| Amazon EC2 | $67.14 |
| Amazon S3 | $0.46 |
| Amazon CloudWatch | $6.05 |
| Elastic Load Balancing | $17.01 |
| **Total** | **$308.01** |

- Monthly cost: $308.01
- Annual cost: $3,696.12
- Upfront cost: $0.00

## 3. Serverless Architecture Cost Breakdown

| AWS Service | Monthly Cost |
|---|---:|
| AWS Lambda | $2.70 |
| Amazon API Gateway | $1.00 |
| Amazon DynamoDB | $5.18 |
| Amazon S3 | $1.27 |
| Amazon CloudFront | $19.00 |
| Amazon EventBridge | $1.00 |
| Amazon CloudWatch | $8.57 |
| **Total** | **$38.73** |

- Monthly cost: $38.73
- Annual cost: $464.76
- Upfront cost: $0.00

## 4. Financial Comparison

| Metric | Traditional | Serverless |
|---|---:|---:|
| Monthly cost | $308.01 | $38.73 |
| Annual cost | $3,696.12 | $464.76 |
| Upfront cost | $0.00 | $0.00 |

### Estimated Savings

Monthly savings:

$308.01 - $38.73 = $269.28

Annual savings:

$3,696.12 - $464.76 = $3,231.36

Percentage cost reduction:

(($308.01 - $38.73) / $308.01) x 100 = 87.43%

The modeled serverless architecture reduces estimated infrastructure
costs by approximately 87.43% under the selected configurations.

## 5. Architecture Trade-offs

| Category | Traditional | Serverless |
|---|---|---|
| Compute | Provisioned EC2 instances | Event-driven Lambda functions |
| Database | Relational MySQL | NoSQL DynamoDB |
| Scaling | Requires scaling configuration | Managed automatic scaling |
| Maintenance | Greater infrastructure responsibility | Reduced infrastructure responsibility |
| Pricing | Primarily provisioned capacity | Primarily usage-based |
| Networking | Dedicated VPC infrastructure | Managed service connectivity |
| Idle compute costs | Provisioned resources remain billable | No execution charges for idle on-demand Lambda functions |
| Operational complexity | Higher infrastructure management | Lower infrastructure management, but distributed application complexity |

## 6. Cost Optimization Findings

The largest cost contributors in the traditional architecture
are Amazon RDS, Amazon VPC, and Amazon EC2.

The serverless architecture reduces the need for continuously
running compute instances, provisioned database instances,
dedicated caching infrastructure, and application load balancers.

Amazon CloudFront is the largest estimated cost contributor
in the serverless architecture, followed by Amazon CloudWatch.

Additional cost optimization opportunities include:

- Optimizing Lambda memory allocation and execution duration.
- Monitoring DynamoDB read and write consumption.
- Applying appropriate S3 lifecycle policies.
- Configuring CloudWatch log retention policies.
- Improving CloudFront cache efficiency.
- Reviewing applicable AWS free-tier allowances.
- Establishing AWS Budgets and billing alerts.

## 7. Supporting Evidence

### Traditional Architecture

- [AWS Pricing Calculator PDF](estimates/sundaybest-traditional-aws-estimate.pdf)
- [Cost summary](screenshots/traditional-aws-cost-summary.png)
- [Service cost breakdown](screenshots/traditional-aws-cost-breakdown.png)

![Traditional Architecture Cost Summary](screenshots/traditional-aws-cost-summary.png)

![Traditional Architecture Cost Breakdown](screenshots/traditional-aws-cost-breakdown.png)

### Serverless Architecture

- [AWS Pricing Calculator PDF](estimates/sundaybest-serverless-estimate.pdf)
- [Cost summary](screenshots/serverless-summary.png)
- [Service cost breakdown](screenshots/serverless-breakdown.png)

![Serverless Architecture Cost Summary](screenshots/serverless-summary.png)

![Serverless Architecture Cost Breakdown](screenshots/serverless-breakdown.png)

## 8. Limitations

These estimates are based on modeled configurations rather than
measured production workloads.

The architectures have different storage allocations, database
technologies, networking requirements, and service capabilities.

Free-tier allowances and additional production requirements may
affect actual infrastructure costs.

The calculated savings represent the difference between the
selected configurations and should not be interpreted as a
guaranteed reduction for every workload.

## 9. Conclusion

Based on the AWS Pricing Calculator estimates, the serverless
architecture offers a more cost-efficient infrastructure model
for the selected SundayBest scenario.

The estimated monthly infrastructure cost decreases from
$308.01 to $38.73, representing approximately 87.43% in potential
cost savings and $3,231.36 in estimated annual savings.

Serverless services also reduce infrastructure management
responsibilities and provide managed scaling capabilities.

For these reasons, the serverless architecture is the preferred
design for the modeled SundayBest workload, subject to further
performance, functional, and workload validation.
