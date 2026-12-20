---
title: "Week 9 Worklog"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### 1. Weekly Objectives

- Learn about Amazon CloudFront and its role in distributing Frontend content.
- Study how to create a CloudFront Distribution and configure its Origins.
- Understand how CloudFront connects to Amazon S3 through Origin Access Control (OAC).
- Explore Cache Behaviors and how requests are routed to different Origins.
- Analyze how CloudFront distributes Frontend content from S3 and forwards API and Socket.IO requests to the Backend hosted on EC2.
- Understand security, HTTPS, and caching configurations suitable for the P.M.B system.

### 2. Tasks Completed During the Week

| Day | Tasks Performed | Start Date | End Date | Learning Resources |
|---|---|---|---|---|
| Monday | - Learn about Amazon CloudFront and the Content Delivery Network (CDN) model.<br>- Study the role of Edge Locations in distributing content to users.<br>- Analyze the benefits of combining CloudFront with Amazon S3 to distribute the P.M.B Frontend. | 07/12/2026 | 07/12/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| Tuesday | - Learn about CloudFront Distribution structures and the concept of Origins.<br>- Study how to configure Amazon S3 as an Origin for distributing Frontend files.<br>- Explore Origin Access Control (OAC) to restrict direct access to a private S3 Bucket. | 08/12/2026 | 08/12/2026 | [CloudFront Origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html); [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Wednesday | - Learn about Cache Behaviors and how CloudFront selects Origins based on URL Path Patterns.<br>- Study how the Default Behavior distributes Frontend content from S3.<br>- Analyze how separate Behaviors can be configured for API and Socket.IO paths to forward requests to the Backend on EC2. | 09/12/2026 | 09/12/2026 | [Cache Behavior Settings](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) |
| Thursday | - Learn how to configure HTTPS and security policies when distributing content through CloudFront.<br>- Study Cache Policies and Origin Request Policies.<br>- Analyze why caching should be disabled or restricted for API requests and Socket.IO connections to ensure dynamic data is handled appropriately. | 10/12/2026 | 10/12/2026 | [CloudFront Security](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html); [Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) |
| Friday | - Summarize the content distribution architecture of P.M.B using CloudFront.<br>- Review the relationships between CloudFront, S3, and the EC2 Backend.<br>- Check Frontend and static asset access paths through CloudFront.<br>- Review the configurations required for Frontend distribution and Backend request forwarding. | 11/12/2026 | 11/12/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html); Internal P.M.B Project Documentation (Confidential). |

### 3. Weekly Results

- Understood the role of Amazon CloudFront in distributing content through a CDN.
- Learned the basic components of a CloudFront Distribution, including Origins and Cache Behaviors.
- Understood how CloudFront accesses a private S3 Bucket through Origin Access Control (OAC).
- Analyzed how the Default Behavior distributes Frontend content and how separate Path Patterns route requests to the Backend.
- Understood how `/api/*` and `/socket.io/*` paths are organized in the P.M.B system.
- Learned the roles of Cache Policies and Origin Request Policies in controlling caching and request forwarding.
- Identified CloudFront as the common access point for distributing Frontend content and forwarding requests to the Backend in the P.M.B MVP architecture.
- Established a foundation for integration testing between the Frontend, CloudFront, and the EC2 Backend.

### 4. References

1. Amazon CloudFront Developer Guide: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
2. CloudFront Origins: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html
3. Origin Access Control: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
4. Cache Behavior Settings: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html
5. Controlling the Cache Key: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html
6. Internal P.M.B Project Documentation (Confidential).