---
title: "Week 12 Worklog"
date: 2026-12-15
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### 1. Weekly Objectives

- Study and evaluate cost optimization approaches for the AWS services used in the P.M.B project.
- Review the system architecture and the role of each AWS service in the MVP.
- Identify factors that may affect operating costs, including EC2, S3, CloudFront, and CloudWatch.
- Consolidate documentation covering the system architecture, deployment, security, testing, and monitoring.
- Prepare the final project documentation and evaluate the system's current limitations.

### 2. Planned Tasks During the Week

| Day | Planned Tasks | Start Date | End Date | Learning Resources |
|---|---|---|---|---|
| Monday | Study AWS Cost Explorer and AWS Budgets. Review the factors affecting the costs of EC2, EBS, S3, and CloudFront. Examine the AWS budget and resource usage of the project. | 28/12/2026 | 28/12/2026 | AWS Cost Explorer Documentation; AWS Budgets Documentation |
| Tuesday | Review the P.M.B AWS architecture, including Amazon CloudFront, Amazon S3, Amazon EC2, IAM, and AWS Systems Manager. Examine the traffic flow from CloudFront to S3 and the `/api/*` and `/socket.io/*` paths routed to the Backend on EC2. | 29/12/2026 | 29/12/2026 | AWS Architecture Documentation; Amazon CloudFront Documentation; Amazon S3 Documentation |
| Wednesday | Evaluate operational cost and security considerations. Study potential costs associated with CloudWatch Logs, Metrics, and Alarms. Review a monitoring approach for the EC2 Backend without unnecessarily expanding the MVP scope. | 30/12/2026 | 30/12/2026 | Amazon CloudWatch Documentation; AWS Pricing Documentation; AWS Well-Architected Framework |
| Thursday | Consolidate and finalize project documentation, including the AWS architecture diagram, deployment procedures, security configuration, testing results, monitoring approach, and cost considerations. Review the remaining system limitations before concluding the project. | 31/12/2026 | 31/12/2026 | AWS Documentation; Internal P.M.B Project Documentation (Confidential) |

### 3. Expected Results

- Understand the main factors affecting the operating costs of the P.M.B system on AWS.
- Summarize an approach to monitoring the budget and controlling costs through AWS Budgets and AWS Cost Explorer.
- Review the MVP architecture using Amazon CloudFront, Amazon S3, Amazon EC2, IAM, and AWS Systems Manager, together with MongoDB Atlas.
- Identify the role of Amazon CloudWatch in the Backend monitoring approach and consider its associated costs before implementation.
- Finalize project documentation covering architecture, deployment, security, testing, and system limitations.

### 4. References

1. Internal P.M.B Project Documentation (Confidential).
2. AWS Documentation: https://docs.aws.amazon.com/
3. AWS Cost Explorer: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
4. AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
5. Amazon CloudWatch: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
6. AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
7. AWS Pricing: https://aws.amazon.com/pricing/

---

