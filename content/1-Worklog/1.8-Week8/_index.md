---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### 1. Weekly Objectives

- Learn about Amazon S3 and its role in storing Frontend data and content.
- Study how to create and manage S3 Buckets, Objects, and storage structures.
- Explore how to store Frontend files and game assets, including images, audio, and build files.
- Understand Amazon S3 security mechanisms, including Block Public Access and Bucket Policies.
- Research Origin Access Control (OAC) and how it allows CloudFront to access a private S3 Bucket.
- Identify the role of Amazon S3 in the Frontend deployment architecture of the P.M.B project.

### 2. Tasks Completed During the Week

| Day | Tasks Performed | Start Date | End Date | Learning Resources |
|---|---|---|---|---|
| Monday | - Learn about Amazon S3 and its Object Storage model.<br>- Study the concepts of Buckets, Objects, Keys, and data organization in S3.<br>- Analyze the storage requirements for built Frontend files and P.M.B game assets. | 30/11/2026 | 30/11/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/) |
| Tuesday | - Learn how to create an S3 Bucket and configure its basic settings.<br>- Study how to upload, download, and manage objects in a Bucket.<br>- Explore how to organize HTML, CSS, JavaScript files, and game asset directories when deploying the Frontend. | 01/12/2026 | 01/12/2026 | [Creating a general purpose bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html); [Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) |
| Wednesday | - Study Amazon S3 security mechanisms.<br>- Learn about Block Public Access and Bucket Policies for controlling data access.<br>- Analyze the differences between a publicly accessible S3 Bucket and a private Bucket used for Frontend storage. | 02/12/2026 | 02/12/2026 | [Blocking public access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html); [Bucket policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) |
| Thursday | - Explore methods of distributing content stored in Amazon S3 to end users.<br>- Study Origin Access Control (OAC) and its role in allowing CloudFront to access a private S3 Bucket.<br>- Analyze how S3 and CloudFront can work together to distribute Frontend content securely. | 03/12/2026 | 03/12/2026 | [Restricting access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html); [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Friday | - Summarize the knowledge gained about Amazon S3 and Frontend storage options.<br>- Identify the role of S3 in storing built application files and P.M.B game assets.<br>- Review security requirements and prepare for the next stage of researching and configuring Amazon CloudFront. | 04/12/2026 | 04/12/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/); [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### 3. Weekly Results

- Understood the Object Storage model and the role of Amazon S3 in data storage.
- Learned about Buckets, Objects, and how to organize Frontend files in S3.
- Understood how built application files and game assets can be stored for Frontend deployment.
- Learned the roles of Block Public Access and Bucket Policies in protecting stored data.
- Understood the benefits of using a private S3 Bucket instead of exposing stored content publicly.
- Explored the role of Origin Access Control in controlling CloudFront access to S3.
- Identified Amazon S3 as the Frontend storage component in the P.M.B MVP architecture.
- Established a foundation for further research and implementation of Amazon CloudFront for Frontend content distribution.

### 4. References

1. Amazon S3 Documentation: https://docs.aws.amazon.com/s3/
2. Creating a general purpose bucket: https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html
3. Uploading objects: https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html
4. Blocking public access: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
5. Bucket policies: https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html
6. Restricting access to an Amazon S3 origin: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html
7. Origin Access Control: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html